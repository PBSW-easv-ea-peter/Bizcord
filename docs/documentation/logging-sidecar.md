# Logging sidecar – design choices

Week 47: collect logs from ChatService, FileService and RTC with a Fluentd container, without the services knowing where their logs end up.

## Context

Both services already write structured JSON to stdout (`libs/Bizcord.Logging`, format in `docs/logging-template.json`). Shipping logs is a peripheral concern, so it lives in a separate container instead of in the services. The services can then change their log destination without a code change or redeploy.

## How it works

1. Docker's `json-file` driver writes each container's stdout to `/var/lib/docker/containers/<id>/<id>-json.log`.
2. Services opt in with the label `logging=fluentd`. `logging.options.labels` copies the label into every log line as `attrs.logging`.
3. Fluentd tails all log files (`in_tail`) and runs two filters:
   - `grep` keeps only lines where `attrs.logging == fluentd`. This also stops Fluentd from re-reading its own output (a feedback loop).
   - `parser` turns the Serilog JSON in Docker's `log` field into real fields (`Level`, `Location.Service`, `Tracing.TraceId`, ...).
4. Output is Fluentd's stdout, which stands in for a central log system.

## Choices and trade-offs

| Choice | Why | Cost |
|---|---|---|
| One node-level Fluentd (the lab's setup) | Simple, one container for all services | It is really a node agent (Kubernetes: DaemonSet), not a per-service sidecar. It reads every container's log on the host, not only ours |
| Opt-in label instead of a list of service names | The service declares itself; Fluentd does not need to know service names | A service without the label is silently not collected |
| `user: root` on Fluentd | `/var/lib/docker/containers` is root-only (mode 700) | Fluentd can read every container's log. Mounted `:ro` to limit the damage |
| Pinned image `fluent/fluentd:v1.17-1` | Same behaviour for everyone in the group | Upgrades are manual |
| Position file on a named volume | Fluentd resumes where it left off after `down`/`up` | Lines logged while Fluentd is down are still read on restart, but lines from containers removed in the meantime are lost |
| `read_from_head false` | Old logs from unrelated containers are not replayed at first start | Lines written before Fluentd's first start are not collected |

Fluentd's own warnings include the raw log line. This is one more reason the services log ids only, never message content (GDPR).

## Before Kubernetes

The current setup does not move 1:1 to Kubernetes: a container in a pod cannot read another container's stdout. A real per-pod sidecar needs:

- an extra file sink in `Bizcord.Logging` that writes to a shared `emptyDir` volume (stdout stays for `kubectl logs`)
- a Fluentd container in each pod that tails that file, using the same `fluent.conf` minus the label filter
- no root, because Fluentd then only reads its own pod's volume

## Verify

ChatService is only reachable through the API gateway on `:8080` (week 45), so the test chat is created there with a `member` token from the faucet.

The gateway and the services need some seconds after `up`, so the block retries until the chat is created (201). The token is fetched inside the loop: a faucet call before the gateway is up gives an empty token, and every later call would then get 401. Fluentd picks up the line a few seconds later, and other lines (e.g. Npgsql's harmless `libgssapi_krb5` warning) can arrive in between, so we wait and grep instead of reading the last few lines.

```bash
docker compose up -d --build
until TOKEN=$(curl -s -X POST localhost:8080/faucet -H "Content-Type: application/json" \
    -d '{"claims":{"sub":"11111111-1111-1111-1111-111111111111","role":"member"}}' | sed -E 's/.*"value":"([^"]+)".*/\1/') &&
  [ "$(curl -s -o /dev/null -w '%{http_code}' -X POST localhost:8080/chats/group \
    -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{"title":"Sidecar test"}')" = 201 ]; do
  echo "Waiting for the gateway and ChatService..."; sleep 3
done
sleep 5
docker compose logs fluentd | grep '"Group chat created."'   # expect a line with "Service":"ChatService"
```
