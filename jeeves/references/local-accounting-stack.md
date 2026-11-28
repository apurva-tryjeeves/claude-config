# Run accounting-service locally (jeeves-erp-service optional)

How to run accounting-service on a laptop with the services a browser flow needs: jeeves-web, backend, authentication-service and, for SAP Concur card-feed flows only, jeeves-erp-service. Everything runs against local Docker databases; nothing reads or writes a shared dev environment, except backend reading its AWS secret at start-up.

Read this before starting the stack, when a local service will not boot, or when a local login fails. Keep the repo `.env` files untouched: every local value goes in an override file that is exported before the service starts (`dotenv` never overrides a variable that is already set).

## Topology

```
browser ─▶ jeeves-web :3002 ─▶ [https-header proxy :8001] ─▶ backend :8000 ─▶ authentication-service :8111 (Docker)
                                                                   │
                                                                   └──────────▶ accounting-service :8024 ─▶ jeeves-erp-service :4000 (optional)
all Node services ─▶ MySQL :3306 (Docker, one container)      backend, accounting-service, erp ─▶ LocalStack :4566 (Docker)
```

| Piece | Port | Needed for |
|---|---|---|
| jeeves-web (`npm run dev`) | 3002 | Any browser flow |
| https-header proxy | 8001 | Pages that use a `secure` express-session cookie (the SAP Concur connect page); optional otherwise |
| backend (`npm start`) | 8000 | Login, every web API |
| authentication-service (ECR image) | 8111 | Password and MFA login (`loginSlim`, `verify-2FA`), system tokens |
| accounting-service (`npm start`) | 8024 | The service under test |
| jeeves-erp-service (`npm start`) | 4000 | Only `/card-feed/*` (SAP Concur) flows |
| MySQL 8 | 3306 | Every service's database |
| LocalStack | 4566 | backend and accounting-service queues, SNS, S3; erp's Secrets Manager |

## Prerequisites

- Docker running.
- `fnm` with each repo's `.nvmrc`: backend, accounting-service and jeeves-web need 22.23.4 (backend refuses any other version), jeeves-erp-service 22.17.1. Run every command through `fnm exec --using=<version> --`.
- AWS SSO for `jeeves_dev` (`aws sso login --profile jeeves_dev`): backend loads its `jeeves-development` secret at start-up and migration, and the authentication-service image comes from ECR. The Node SDK does not refresh the SSO token itself, so export the CLI's short-lived credentials into the process instead of setting `AWS_PROFILE`:

  ```bash
  eval "$(aws configure export-credentials --profile jeeves_dev --format env)"
  ```

- `node_modules` that match each lockfile. A stale `node_modules` runs the wrong migrations and fails to compile; check with `fnm exec --using=<v> -- npm ls --depth=0 | grep -E "invalid|missing"` and run `npm ci` when it prints anything.
- A working folder for the files below: `~/github/JeevesInc/.dev/local-stack/` (create it once).

## Shared log file

Run every service through one wrapper so all output lands in one file, each line prefixed with its time and service. macOS `awk` has no `strftime`, so the wrapper uses `perl`.

`~/github/JeevesInc/.dev/local-stack/run-prefixed.sh`:

```bash
#!/usr/bin/env bash
# Usage: run-prefixed.sh <label> <dir> <node-version> <command...>
LOG=~/github/JeevesInc/.dev/local-stack/stack.log
label=$1; dir=$2; nodever=$3; shift 3
cd "$dir" || exit 1
echo "$(date '+%H:%M:%S') [$label] >>> starting: $*" >> "$LOG"
fnm exec --using="$nodever" -- "$@" 2>&1 \
  | L="$label" perl -MPOSIX -ne '$|=1; print strftime("%H:%M:%S", localtime) . " [$ENV{L}] $_"' >> "$LOG"
code=${PIPESTATUS[0]}
echo "$(date '+%H:%M:%S') [$label] <<< exited with code $code" >> "$LOG"
exit "$code"
```

Follow it with `tail -f ~/github/JeevesInc/.dev/local-stack/stack.log`; Docker containers join it with `run-prefixed.sh auth ~ 22.23.4 docker logs -f <container>`.

## 1. Docker: MySQL, LocalStack, authentication-service

**MySQL.** One container on 3306 holds every database; reuse jeeves-erp-service's (`cd jeeves-erp-service && docker compose up -d db`, container `jeeves-erp-service-mysql`, root password `jeevesdbadmin`) or any MySQL 8. The three repos' compose files all bind 3306, so run only one. Create the dev-07 database names and user that backend and accounting-service already expect, so their cross-database queries work unchanged; the password is backend's `MYSQL_PASSWORD`:

```bash
P=$(set -a; . ~/github/JeevesInc/backend/.env >/dev/null 2>&1; printf %s "$MYSQL_PASSWORD")
docker exec -i jeeves-erp-service-mysql mysql -uroot -pjeevesdbadmin <<SQL
CREATE USER IF NOT EXISTS 'develop_07'@'%' IDENTIFIED WITH mysql_native_password BY '$P';
CREATE DATABASE IF NOT EXISTS develop_07;          -- backend
CREATE DATABASE IF NOT EXISTS accounting_07;       -- accounting-service
CREATE DATABASE IF NOT EXISTS billpay_07;          -- read by accounting views only
CREATE DATABASE IF NOT EXISTS cards_07;
CREATE DATABASE IF NOT EXISTS product_account_07;
CREATE DATABASE IF NOT EXISTS wallet_07;
GRANT ALL PRIVILEGES ON *.* TO 'develop_07'@'%';
SQL
```

jeeves-erp-service uses its own `jeeves-erp-service_db` and `jeeves_user` from its compose file.

**LocalStack.** One container on 4566 serves everyone; the accounting-service, backend and erp compose files each start their own on 4566, so stop those (`docker stop accounting-localstack` if it runs). Start it with backend's init scripts, then run accounting-service's with its own `SERVICE_NAME` (the scripts name queues after it). erp's `localstack-bootstrap/sqs.sh` creates no queues today, so it needs no init; erp only needs Secrets Manager (its `local` credential store).

```bash
cd ~/github/JeevesInc
docker run -d --name local-localstack -p 4566:4566 \
  -e ENV_NAME=local -e SERVICE_NAME=api -e LOCAL_AWS_REGION=us-east-2 -e AWS_DEFAULT_REGION=us-east-2 \
  -e SERVICES=sqs,sns,s3,secretsmanager,kms \
  -v "$PWD/backend/.localstack/ready:/etc/localstack/init/ready.d/" \
  -v "$PWD/backend/node_modules/@jeevesinc/jeeves-events/.localstack:/jeeves-events-init/" \
  -v "$PWD/accounting-service/.localstack/ready:/accounting-init/" \
  localstack/localstack:4.0.0
until curl -s localhost:4566/_localstack/init/ready | grep -q '"completed": true'; do sleep 2; done
docker exec -e SERVICE_NAME=accounting -e ENV_NAME=local -e LOCAL_AWS_REGION=us-east-2 local-localstack \
  sh -c 'for f in /accounting-init/*.sh; do sh "$f"; done'
```

**authentication-service.** Pull the image from ECR and run it with backend's `.env`, which carries the shared JWT key pair. Docker's `--env-file` rejects backend's `KEY =value` lines, so clean a copy first; `NODE_ENV=local` stops it rejecting MySQL's self-signed certificate.

```bash
aws ecr get-login-password --profile jeeves_dev --region us-east-2 \
  | docker login --username AWS --password-stdin 558433362422.dkr.ecr.us-east-2.amazonaws.com
docker pull --platform linux/amd64 558433362422.dkr.ecr.us-east-2.amazonaws.com/jeeves-authentication-service:latest
D=~/github/JeevesInc/.dev/local-stack
sed -E -e 's/^([A-Za-z0-9_]+)[[:space:]]+=/\1=/' -e 's/^([A-Za-z0-9_]+)="(.*)"$/\1=\2/' \
  ~/github/JeevesInc/backend/.env > $D/auth.docker.env && chmod 600 $D/auth.docker.env
docker run -d --name local-auth --platform linux/amd64 -p 8111:8111 --env-file $D/auth.docker.env \
  -e PORT=8111 -e NODE_ENV=local -e ENV_NAME=local -e MYSQL_HOST=host.docker.internal -e MYSQL_PORT=3306 \
  -e MYSQL_REQUIRE_SSL=false -e SARDINE_ATO_LOGIN_ENABLED=false -e SCHEDULED_JOB_ACTIVE=false \
  558433362422.dkr.ecr.us-east-2.amazonaws.com/jeeves-authentication-service:latest
```

## 2. Override files

`~/github/JeevesInc/.dev/local-stack/backend.env`:

```bash
NODE_ENV=local                      # rejectUnauthorized=false for the local MySQL's self-signed cert (session store)
PORT=8000
ENV_NAME=local
SERVICE_NAME=api
MYSQL_HOST=127.0.0.1
MYSQL_REQUIRE_SSL=false
URL=http://localhost:3002
API_BASE_URL=http://localhost:8000
BASE_URL=http://localhost:8000
AUTHENTICATION_SERVICE_BASE_HOST=http://localhost:8111
ACCOUNTING_SERVICE_URL=http://localhost:8024
ACCOUNTING_SERVICE_URL_API_PATH=/accounting
AWS_SQS_ENDPOINT=http://localhost:4566   # SQS and SNS pubsub go to LocalStack, not the dev account
AWS_SQS_REGION=us-east-2
AWS_ACCOUNT_ID=000000000000
CLOUDFLARE_TURNSTILE_SECRET_KEY=1x0000000000000000000000000000000AA   # Cloudflare's always-pass test secret
```

`~/github/JeevesInc/.dev/local-stack/accounting.env` (its `.env` points at the dev-07 RDS; these move it to the local MySQL):

```bash
JEEVES_MYSQL_HOST=127.0.0.1
MYSQL_REQUIRE_SSL=false
READ_ONLY_DB_HOST=127.0.0.1
READ_ONLY_DB_REQUIRE_SSL=false
BACKEND_SERVICE_URL=http://localhost:8000
AUTHENTICATION_SERVICE_BASE_HOST=http://localhost:8111
JEEVES_ERP_SERVICE_URL=http://localhost:4000   # required at start-up even when erp is not running
FE_BASE_URL=http://localhost:3002/
AWS_ACCESS_KEY_ID=test
AWS_SECRET_ACCESS_KEY=test
```

`~/github/JeevesInc/.dev/local-stack/erp.env` (optional service). erp's `.env` ships its own local JWT key pair; replace it with backend's at start (below) so it accepts accounting-service's tokens. Its config validation needs the Concur settings even to migrate.

```bash
ENV_NAME=local
PORT=4000
AUTHENTICATION_SERVICE_BASE_HOST=http://localhost:8111
ERP_CONCUR_CLIENT=http              # real Concur; 'fake' is the in-process fake (refused only in production)
CONCUR_TOKEN_BASE_URL=https://us2.api.concursolutions.com
CONCUR_CLIENT_ID=local-dummy-client-id
CONCUR_CLIENT_SECRET=local-dummy-client-secret
ERP_CONCUR_KEEPALIVE_ENABLED=false
ERP_CREDENTIAL_STORE=local          # Secrets Manager on LocalStack
AWS_ENDPOINT=http://localhost:4566
AWS_DEFAULT_REGION=us-east-2
AWS_ACCESS_KEY_ID=test
AWS_SECRET_ACCESS_KEY=test
```

With dummy Concur credentials, a connect fails at Concur with `invalid_client`; use real sandbox app credentials, or `ERP_CONCUR_CLIENT=fake`, to go further.

## 3. Migrations

Run in this order, from each repo, through `run-prefixed.sh` so the output lands in the log.

1. **backend** (needs the AWS credentials for its secret):

   ```bash
   eval "$(aws configure export-credentials --profile jeeves_dev --format env)"
   run-prefixed.sh backend-migrate ~/github/JeevesInc/backend 22.23.4 npm run migrate
   ```

2. **accounting-service.** Migrations `000066` and `000067` create views over `billpay_07`, `cards_07` and `product_account_07`, which belong to other services. Create empty stand-ins with only the columns the views read, then migrate:

   ```sql
   CREATE TABLE IF NOT EXISTS billpay_07.invoices (id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT);
   CREATE TABLE IF NOT EXISTS billpay_07.invoice_attachments (id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
     invoiceId INT UNSIGNED, attachmentType VARCHAR(64), invoiceLink VARCHAR(1024), updatedAt DATETIME, deletedAt DATETIME);
   CREATE TABLE IF NOT EXISTS billpay_07.transactions (id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
     uuid CHAR(36), invoiceId INT UNSIGNED, paymentType VARCHAR(64), deletedAt DATETIME);
   CREATE TABLE IF NOT EXISTS product_account_07.product_accounts_ledger (id INT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
     companyId INT UNSIGNED, transactionReferenceId VARCHAR(64), transactionStatus VARCHAR(64), transactionTypeTag VARCHAR(64));
   CREATE TABLE IF NOT EXISTS cards_07.card_transactions (id VARCHAR(64) PRIMARY KEY, merchantId INT UNSIGNED);
   ```

   ```bash
   set -a; . ~/github/JeevesInc/.dev/local-stack/accounting.env; set +a
   run-prefixed.sh accounting-migrate ~/github/JeevesInc/accounting-service 22.23.4 npm run db-migrate
   ```

   The script runs the seeders after the migrations; a seeder failure there (`createdBy` without a default) leaves the schema complete. Confirm with `SELECT COUNT(*) FROM accounting_07.SequelizeMeta` against the number of files in `src/db/migrations`.

3. **jeeves-erp-service** (optional): `set -a; . erp.env; set +a`, then `run-prefixed.sh erp-migrate ~/github/JeevesInc/jeeves-erp-service 22.17.1 npm run db-migrate`.

## 4. Seed a company and a user

backend's seeders fail on an empty database, so seed only what login needs. Run two lookup seeders, then the SQL.

```bash
cd ~/github/JeevesInc/backend && eval "$(aws configure export-credentials --profile jeeves_dev --format env)"
fnm exec --using=22.23.4 -- node_modules/.bin/sequelize db:seed --env local \
  --seed 20200302063801-create-country-lookup-seeder.js --seed 20200302063824-create-currency-lookup-seeder.js
H=$(fnm exec --using=22.23.4 -- node -e "process.stdout.write(require('bcryptjs').hashSync('Jeeves@123', 10))")
docker exec -i jeeves-erp-service-mysql mysql -uroot -pjeevesdbadmin develop_07 <<SQL
INSERT INTO companies (uuid, countryCode, geoCountryCode, businessName, status, platformCurrency, billingCurrency,
  supported2FAMethods, createdAt, updatedAt)
VALUES (UUID(), 840, 840, 'Local Test Co', 'active', 840, 840, '["otp"]', NOW(), NOW());
SET @cid = LAST_INSERT_ID();
INSERT INTO users (uuid, companyId, email, normalizedEmail, password, role, status, firstName, lastName, fullName,
  isTwoFactorAuth, default2FAMethod, isPhoneVerified, countryCallingCode, phoneNumber, passwordChangedStatus,
  lastPasswordChangeAt, createdAt, updatedAt)
VALUES (UUID(), @cid, 'local.admin@example.com', 'local.admin@example.com', '$H', 'admin', 'active', 'Local', 'Admin',
  'Local Admin', 1, 'otp', 1, '+1', '5555550100', 'DONE', NOW(), NOW(), NOW());
INSERT INTO document_packages (type, version, createdBy, createdAt, updatedAt) VALUES ('STANDARD', '1', 'local-seed', NOW(), NOW());
SQL
```

Why each part is there:

- **Names on the user:** every token the authentication-service builds requires `firstName` and `lastName`.
- **`document_packages`:** the post-login profile load reads the latest terms package.
- **Authenticator-app MFA (`otp`):** email codes are sent by notification-service, which this stack does not run.

The authentication-service generates the user's TOTP secret on the first login. Print the current code with:

```bash
S=$(docker exec jeeves-erp-service-mysql mysql -uroot -pjeevesdbadmin -N develop_07 \
  -e "select twoFactorAuthSecret from users where email='local.admin@example.com'" 2>/dev/null)
cd ~/github/JeevesInc/backend && fnm exec --using=22.23.4 -- node -e \
  "console.log(require('speakeasy').totp({secret: process.argv[1], encoding: 'base32'}))" "$S"
```

## 5. Start the services

Start them in this order; each runs in the background through the wrapper. `D=~/github/JeevesInc/.dev/local-stack`.

```bash
# jeeves-erp-service (optional): backend's JWT key pair, so it accepts accounting-service's tokens
( set -a; . $D/erp.env; eval "$(grep -E '^JEEVES_JWT_(PRIVATE|PUBLIC)_KEY_BASE64ENC=' $D/auth.docker.env)"; set +a
  $D/run-prefixed.sh erp ~/github/JeevesInc/jeeves-erp-service 22.17.1 npm start ) &

# accounting-service
( set -a; . $D/accounting.env; set +a
  $D/run-prefixed.sh accounting ~/github/JeevesInc/accounting-service 22.23.4 npm start ) &

# backend (fresh AWS credentials each start)
( eval "$(aws configure export-credentials --profile jeeves_dev --format env)"; set -a; . $D/backend.env; set +a
  $D/run-prefixed.sh backend ~/github/JeevesInc/backend 22.23.4 npm start ) &

# jeeves-web, pointed at the local API (use :8001 when the proxy below runs)
( NEXT_PUBLIC_REACT_APP_API_URL=http://localhost:8000 \
  NEXT_PUBLIC_CLOUDFLARE_TURNSTILE_SITE_KEY=1x00000000000000000000AA \
  $D/run-prefixed.sh web ~/github/JeevesInc/jeeves-web 22.23.4 npm run dev ) &
```

Health checks: `curl localhost:8024/accounting/health` and `curl localhost:4000/jeeves-erp-service/health-check` answer 200; backend logs `Express server listening on port 8000`; `curl localhost:8111/health` answers 200; jeeves-web answers on `http://localhost:3002/client/web`.

Log in at `http://localhost:3002/client/web` as `local.admin@example.com` / `Jeeves@123`, with the code from the TOTP command. The first login shows the authenticator enrolment.

## 6. Optional: the https-header proxy

backend sets `secure` cookies on express-sessions that run with `proxy: true` (the SAP Concur connect page) only when the request says it came over HTTPS. On dev the load balancer adds `X-Forwarded-Proto: https`; locally, put this proxy in front of backend and point jeeves-web's `NEXT_PUBLIC_REACT_APP_API_URL` at `http://localhost:8001`. Browsers accept `secure` cookies on `http://localhost`.

`~/github/JeevesInc/.dev/local-stack/https-header-proxy.js`, run with `run-prefixed.sh proxy $D 22.23.4 node $D/https-header-proxy.js`:

```js
const http = require('http');
http
  .createServer((req, res) => {
    const upstream = http.request(
      { host: '127.0.0.1', port: 8000, method: req.method, path: req.url,
        headers: { ...req.headers, 'x-forwarded-proto': 'https' } },
      (up) => { res.writeHead(up.statusCode, up.headers); up.pipe(res); },
    );
    upstream.on('error', () => res.writeHead(502).end());
    req.pipe(upstream);
  })
  .listen(8001);
```

## 7. Optional: the SAP Concur connect page

Add these to the overrides; jeeves-erp-service and the proxy must run.

| Where | Setting | Why |
|---|---|---|
| backend | `CONCUR_CONNECT_ENABLED=true`, `CONCUR_PILOT_CONCUR_COMPANY_IDS=*`, `CONCUR_CONNECT_ALLOWED_ORIGINS=http://localhost:3002` | The page's routes are switched off, pilot-gated and origin-checked |
| backend | `CONCUR_TERMS_VERSION` and `CONCUR_PRIVACY_POLICY_VERSION` equal to `termsVersion` in `jeeves-web/src/views/concur-connect/config.ts` | Any other value answers every connect with "Reload to continue" (`CONSENT_VERSION_STALE`) |
| accounting-service | `CONCUR_CONNECT_ENABLED=true` | `/card-feed/links` answers `CONCUR_CONNECT_DISABLED` otherwise |
| jeeves-web | `NEXT_PUBLIC_ENABLE_CONCUR_CONNECT=true`, API URL `http://localhost:8001` | The route is a 404 when off; the session cookie needs the proxy |

Open `http://localhost:3002/client/web/integrations/sap-concur/connect?id=<any UUID>&requestToken=<anything>&userId=<anything>`. The page removes these parameters from the address bar, so restart from this URL, not with Reload.

## Running without jeeves-erp-service

Leave `JEEVES_ERP_SERVICE_URL` set: accounting-service checks it at start-up and refuses to start when it is unset. With nothing on port 4000, the SAP Concur `/card-feed/link-states` and `/card-feed/links` calls fail (the connect page shows its error screens); every other accounting-service route works.

## Troubleshooting

| Symptom (in the shared log) | Cause | Fix |
|---|---|---|
| backend `CredentialsProviderError: Token is expired` / `Could not load credentials from any providers` | SSO session expired, or `AWS_PROFILE` used instead of exported credentials | `aws sso login --profile jeeves_dev`, then restart backend with `export-credentials` |
| backend `TSError … has no exported member` from `@jeevesinc/sequelize-db-models` | `node_modules` older than the lockfile | `npm ci`, then re-run backend migrations (new migrations come with the package) |
| `self-signed certificate in certificate chain` | `NODE_ENV=development` keeps TLS verification on for the local MySQL | `NODE_ENV=local` (backend override; `-e NODE_ENV=local` for the auth container) |
| Login answers `WRONG_PASSWORD` / backend logs `TURNSTILE_TOKEN_MISSING` | `loginSlim`'s IP firewall captcha mode defaults to `always`; the request carried no Turnstile token | Send a token (web does, with the test site key); for curl tests set `IP_ADDRESS_FIREWALL_CAPTCHA_MODE=disabled` in backend's override |
| auth `create-…-token not done Error: Missing required common field(s)` | The user has no `firstName` or `lastName` | Fill both on the user |
| backend `Cannot read properties of null (reading 'version')` after MFA | No `document_packages` row | Insert the STANDARD row from step 4 |
| MFA code `INTERNAL_ERROR` and backend `ENOTFOUND notification-service` | Email or SMS MFA; notification-service is not running | Use `otp` MFA and the TOTP command |
| auth `deviceFingerprintValidation invoked with missing deviceFingerprint` | The 2FA call carried no device fingerprint (curl) | Send `fingerprintValue` / `fingerprintHash`; the browser sends them |
| accounting migration fails on `Table 'billpay_07.…' doesn't exist` | Views over other services' databases | Create the stand-in tables from step 3 |
| erp boots with `Invalid configuration: concur.tokenBaseUrl` | Concur settings are validated even for migrations | Export `erp.env` first |
| Docker `poorly formatted environment: variable 'X ' contains whitespaces` | backend `.env` has `KEY =value` lines | Use the cleaned `auth.docker.env` |
| A service cannot bind its port | A container or an earlier run still holds it | `lsof -nP -iTCP:<port> -sTCP:LISTEN`, stop that process or container |

## Stop and clean up

```bash
for p in 3002 8001 8000 8024 4000; do pid=$(lsof -nP -tiTCP:$p -sTCP:LISTEN); [ -n "$pid" ] && kill $pid; done
docker rm -f local-auth local-localstack
# Databases: drop develop_07, accounting_07, billpay_07, cards_07, product_account_07, wallet_07 when finished
```
