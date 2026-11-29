# `debezium-connector-manage` (dev Jenkins)

Restarts a `develop-NN` env's Debezium UTV (universal transaction view) connector with fresh offsets. Use it when the env stops producing UTV rows, usually after its pods are scaled up.

Job: [debezium-connector-manage](https://jenkins.dev.tryjeeves.vpn/job/debezium-connector-manage/) (VPN on). Confirm the env with the user before each build, as for any trigger (`build-ops.md`).

| Parameter | Value |
| --- | --- |
| `ACTION` | `stop`, then `restart-delete` |
| `ENVIRONMENT` | The env slot, e.g. `develop-15` |

## Restart flow

1. Run `ACTION=stop` for the env, triggered as `build-ops.md` → "Trigger" describes, and wait for it to finish:

   ```bash
   HDRS=$(mktemp)
   jenkins-api "job/debezium-connector-manage/buildWithParameters" -H "$(jenkins-api crumb)" -X POST \
     --data-urlencode "ACTION=stop" --data-urlencode "ENVIRONMENT=<develop-NN>" -D "$HDRS"
   jenkins-api queued "$(sed -n 's/^location: //Ip' "$HDRS")"
   ```

2. Run the same call with `ACTION=restart-delete` for the same env, and wait for it to finish. `restart-delete` clears the offsets, which is what brings the pipeline back; the plain `restart` keeps the old offsets.
3. After a few minutes, have the user confirm the connector is healthy in Grafana.
4. Create new transactions on the env and confirm they reach UTV and accounting.

| Source | What it gives |
| --- | --- |
| Ashwin Yadav, Slack DM, 19 Jun 2026 | The stop → `restart-delete` sequence |
| Dev Jenkins job API and build history, read 2026-11-29 | The job name and its `ACTION` / `ENVIRONMENT` parameters |
| [universal-transactions-processor-js](https://github.com/JeevesInc/universal-transactions-processor-js) | The UTV code |
