# Development

Build and test commands and code conventions are in [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Manual end-to-end test

This test checks that Keman raises detections for abusive traffic, and that rotating a leaked key with no grace period blocks the old copy.

Everything runs locally against a mock upstream. [`scripts/demo.sh`](scripts/demo.sh) seeds the test data. It needs Go, and ports 8080, 8081, 18090 and 18091 free.

### Setup

Run all commands from the repo root.

**Terminal 1.** Seed the test install and leave it running. This takes under a minute.

```sh
KEMAN_DEMO_KEEP=1 ./scripts/demo.sh
```

`KEMAN_DEMO_KEEP=1` keeps the server, mock upstream and alert sink running. The requests below need them.

**Terminal 2.** Wait until terminal 1 prints `Server, mock upstream and alert sink are running`, then open the terminal UI. Opening it earlier can take the port that terminal 1 needs.

```sh
KEMAN_ADMIN_TOKEN="$(cat .demo/admin.token)" .demo/keman --config .demo/keman.yaml
```

**Terminal 3.** Send requests from here. This command sends one request with the `support-bot` key from an outside address:

```sh
.demo/demo traffic -proxy http://127.0.0.1:8080 -key-file .demo/keys/support-bot -ip 203.0.113.200 -profile anthropic -n 1
```

### Steps

| # | Action | Expected result |
| --- | --- | --- |
| 1 | View the key list in the UI | The list includes the disabled `old-intern` key and the decoy `repo-decoy`. Keys that have been used show where they were last seen. |
| 2 | Press `2` to view detections | The rules below are listed. |
| 3 | Open `support-bot` | Detections include `new_country`, `new_asn` and `spend_spike`. |
| 4 | Run the terminal 3 command | `200`. The key has no address lock, so the outside request is accepted. |
| 5 | Select `support-bot`, press `r`, use ←/→ to pick `none, revoke it now`, and press Enter | A replacement key is shown once. The old key is revoked. |
| 6 | Run the terminal 3 command again | `401`. The file still holds the old key. |

### Expected detections after seeding

| Key | Rules | Cause |
| --- | --- | --- |
| `support-bot` | `new_country`, `new_asn`, `spend_spike` | Expensive requests from new locations |
| `prod-api` | `allowlist_violations`, `new_country`, `new_asn` | Use from outside its allowed network and country |
| `billing-svc` | `allowlist_violations` | Requests to paths it may not call |
| `old-intern` | `disabled_key_used` | A disabled key still in use |
| `staging-worker` | `upstream_auth_burst` | The upstream rejects its credential |
| `repo-decoy` | `canary_used` | A decoy key was used |

Alerts are written to `.demo/alerts.jsonl`.

### Reset

Quit the UI, press Ctrl+C in terminal 1, and run the seed command again. It deletes `.demo/` and starts over.

## Proxy overhead

See [`benchmarks/RESULTS.md`](benchmarks/RESULTS.md) for the results and the commands to run the benchmark again.
