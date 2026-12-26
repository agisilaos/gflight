# gflight

Generate a Google Flights link, search for fares and get an alert when a price meets your target.

Build from `main` on macOS with Go 1.27.1. The [v0.1.0 source tag](https://github.com/agisilaos/gflight/tree/v0.1.0) lacks the `cmd/gflight` directory used below.

[Install](#install) · [Quick start](#quick-start) · [Watches](#watch-commands) · [Recovery](#recovery) · [Docs](#docs)

## Install

This installs `gflight` in `~/.local/bin` and replaces any previous copy there.

```sh
git clone https://github.com/agisilaos/gflight.git
cd gflight
mkdir -p "$HOME/.local/bin"
go build -o "$HOME/.local/bin/gflight" ./cmd/gflight
export PATH="$HOME/.local/bin:$PATH"
gflight --help
```

Add `~/.local/bin` to your shell’s startup path to use the command in future terminals.

## Usage

### Quick start

Create a link for a flight from San Francisco to Athens 30 days from today. The `google-url` provider builds the link locally without a key.

```sh
depart=$(date -v+30d +%F)
GFLIGHT_PROVIDER=google-url gflight search --from SFO --to ATH --depart "$depart"
```

Look for `Open Google Flights:` followed by the URL. The message `No priced flights returned` is expected in this mode. If the date fails validation, set `depart` to a future date in `YYYY-MM-DD` format. Keep the same terminal for the examples below.

### Search for prices

Make your SerpAPI key available as `GFLIGHT_SERPAPI_KEY` through your secret manager. This search contacts SerpAPI and can consume your quota.

```sh
GFLIGHT_PROVIDER=serpapi gflight search --from SFO --to ATH --depart "$depart" --json
```

Use `gflight doctor --json` to check provider credentials, paths and notification settings.

### Preview a price watch

Review the route, target and terminal notification settings without saving a watch.

```sh
gflight watch create --name athens --from SFO --to ATH \
  --depart "$depart" --target-price 700 --notify-terminal --dry-run
```

To save the watch locally, repeat the command without `--dry-run`. Run `gflight watch list` to find its ID. Saving a watch does not schedule checks.

### Run a saved watch

Replace `WATCH_ID` with the ID from the list. This checks live prices and can send alerts through the watch’s configured channels. Inspect [notification recovery](#recovering-watch-notifications) before retrying an uncertain delivery.

```sh
GFLIGHT_PROVIDER=serpapi gflight watch run --id WATCH_ID --once
```

### Search and watch argument validation

<details>
<summary>Dates, fares, cabin classes and argument syntax</summary>

`--depart` and optional `--return` must be real calendar dates in `YYYY-MM-DD`
format. The return date must be on or after departure. Invalid dates fail before
searching or saving a watch, including `watch create --dry-run`. Previously saved
invalid watches can still be listed or deleted; running one records a failure
without contacting the provider. Delete and recreate it with corrected dates.

Searches and watches accept `--cabin economy` (default), `premium-economy`,
`business`, or `first`; numeric aliases `1`–`4` remain accepted. Invalid cabins
fail before a request or watch is saved. SerpAPI searches use one-way trips
unless `--return` is supplied; `--nonstop` requests nonstop results.

JSON flight `duration` uses SerpAPI’s total itinerary minutes (including layovers),
formatted as `240m`. It is omitted when the provider supplies no positive total;
individual flight segments are not presented as the complete journey.

Search and watch commands accept named flags only. Unexpected positional words,
including words before a trailing `--dry-run`, now fail with exit 2 before
configuration/state access or execution. Put multiword values inside quotes.
Valid documented commands and previews keep their existing behavior.

</details>

## Watch Commands

<details>
<summary>Manage watches and interpret run results</summary>

- `gflight watch create ...` create a saved watch.
  - `--plain` output: `watch_id=<id>`
  - Supports `--notify-webhook` and optional `--webhook-url`.
- `gflight watch list` list existing watches.
  - `--plain` output header: `id	name	enabled	target_price	from	to	depart`
- `gflight watch enable --id <watch-id>` enable a watch.
  - `--plain` output: `watch_id=<id>\tenabled=true`
- `gflight watch disable --id <watch-id>` disable a watch.
  - `--plain` output: `watch_id=<id>\tenabled=false`
- `gflight watch delete --id <watch-id> --force` delete a watch.
  - `--plain` output: `deleted_id=<id>`
  - Safety: requires `--force` or `--confirm <watch-id>`.
- `gflight watch run --all --once` executes selected watches and prints a summary.
  - Requires exactly one selector: `--all` or `--id <watch-id>`.
  - Exit behavior for provider failures:
    - default: exits `4` only when all evaluated provider requests fail
    - strict mode: `--fail-on-provider-errors` exits `4` on any provider failure
  - Human mode summary: `evaluated`, `triggered`, `provider_failures`, `notify_failures`, `pending`, `uncertain`, `recovered`.
  - `--plain` output starts with stable summary `key=value` fields, followed by stable alert lines when alerts trigger.
  - JSON mode returns:
    - `evaluated`
    - `triggered`
    - `provider_failures`
    - `notify_failures`
    - `pending` (remaining alerts)
    - `uncertain` (held or newly ambiguous channel deliveries)
    - `recovered` (previously pending alerts completed this pass)
    - `alerts` (triggered alert objects)

</details>

## Agent-Friendly Contract

<details>
<summary>Output modes, preflight checks and errors</summary>

- `--json` for deterministic structured output.
- `stdout` carries primary output; `stderr` carries diagnostics/alerts.
- `--no-input` avoids prompts.
- `--plain` emits stable line-based output for shell pipelines.
  - For mutation commands, plain output uses stable `key=value` fields.
  - `search --plain` emits stable TSV header/rows plus a trailing `url=<google_flights_url>` line.
  - `auth status --plain` and `notify test --plain` emit stable `key=value` fields.
- `--timeout` overrides provider request timeout per command (`search`, `watch run`).
- `doctor --json` provides preflight checks for provider auth, writable paths, and notification config.
- `doctor --strict` treats warnings as failures (CI/agent preflight mode).
- Query objects in JSON now use normalized `snake_case` keys (for example `query.from`, `query.depart`, `query.sort_by`).
- Focused help is available for `search`, `watch create`, `watch delete`, `watch run`, `doctor`, and `completion`. Use `gflight help search` or `gflight search --help` (also `-h`); help does not require provider credentials or a valid configuration.
- Search/create/delete help lists required inputs, current flag defaults, examples, and preview/confirmation boundaries. Missing route inputs or a delete ID point directly to the owning help topic.
- Errors now include actionable `next:` hints on `stderr` when a known remediation exists.
- Unknown commands/subcommands include typo suggestions when a close match exists (for example `did you mean "watch"?`).

</details>

### Plain field encoding

<details>
<summary>Field escaping and tab-separated output</summary>

Plain tables use tabs between fields and one newline per row. Each field escapes
backslash as `\\`, tab as `\t`, carriage return as `\r`, newline as `\n`, and
other ASCII controls (including ESC and DEL) as lowercase `\xHH`. Unicode text
is preserved. Split rows/columns first, then decode escapes in a single pass;
for key/value records split each field at its first `=` before decoding.
Consumers that previously treated backslashes literally must adopt this decoder.
JSON output retains the original field values.

`--plain watch list` always prints its seven-column header, even when empty.
`--plain watch create --dry-run` prints one tab-separated key/value preview:
`dry_run`, `name`, `from`, `to`, `depart`, `return`, `cabin`, `adults`, `children`,
`nonstop`, `max_price`, `currency`, `sort_by`, `enabled`, `target_price`,
`notify_terminal`, `notify_email`, `notify_webhook`, `email_to`, `webhook_url`.
It saves no watch. Use `--json` for the existing full JSON preview; when both
output flags are supplied, JSON retains precedence.

</details>

## Exit Codes

- `0` success
- `1` generic/runtime failure
- `2` invalid usage/validation
- `3` auth required/missing credentials
- `4` provider/upstream failure
- `6` notification delivery failure

## Config

Config path: `$XDG_CONFIG_HOME/gflight/config.json` (fallback `~/.config/gflight/config.json`)

State path: `$XDG_STATE_HOME/gflight` (fallback `~/.local/state/gflight`)

<details>
<summary>Configuration keys and environment variables</summary>

Supported config keys:

- `provider` (`serpapi` or `google-url`)
- `serp_api_key`
- `provider_timeout_seconds`
- `provider_retries`
- `provider_backoff_ms`
- `webhook_url`
- `smtp_host`
- `smtp_port`
- `smtp_user`
- `smtp_pass`
- `smtp_sender`
- `notify_email`

Related environment variables:

- `GFLIGHT_PROVIDER`
- `GFLIGHT_SERPAPI_KEY`
- `GFLIGHT_PROVIDER_TIMEOUT_SECONDS`
- `GFLIGHT_PROVIDER_RETRIES`
- `GFLIGHT_PROVIDER_BACKOFF_MS`
- `GFLIGHT_WEBHOOK_URL`

</details>

### Test notifications

```sh
gflight notify test --channel terminal
```

The following tests send real messages or HTTP requests. Substitute a recipient or endpoint you control. Keep credentials out of shell history.

| Channel | Test |
|---|---|
| Email | `gflight notify test --channel email --to you@example.com` |
| Webhook | `gflight notify test --channel webhook --url https://example.com/hook` |

Webhook error hints:

- DNS issues are reported as `webhook dns lookup failed`.
- Timeouts are reported as `webhook timeout`.
- HTTP `429` is reported as `webhook endpoint rate limited`.
- HTTP `5xx` is reported as `webhook endpoint server error`.

## Recovery

### Network diagnostics

Provider and webhook failures report a failure category and HTTP status when
available. Diagnostics omit request URLs and remote response bodies because they
can contain API keys or webhook credentials. Existing retry and exit-code
classifications remain unchanged.

### Local state save failures

<details>
<summary>Check whether a write completed</summary>

Configuration updates are written to a private temporary file beside the target,
then replace it only after writing, syncing, and closing succeed. A failed staging
write leaves the previous configuration readable. Saved configs use permissions
0600. Atomic replacement does not serialize concurrent writers or guarantee
recovery after power loss.

State updates are staged beside the destination and atomically replace it only
after the complete file is written and closed. Failed staging leaves the previous
state readable. Existing regular-file permissions are preserved; new files use
0600. Symlink and directory targets are rejected without replacement. Use a
regular state file. Run one state-writing process at a time; atomic replacement
does not provide cross-process locking or a power-loss durability guarantee.

</details>

### Recovering watch notifications

<details>
<summary>Inspect pending alerts and resolve uncertain delivery</summary>

`watch run` saves the latest price separately from pending notifications. Each
pending alert retains its original price, time and channel destinations. Successful
channels are not sent again. Known failures before dispatch (such as missing SMTP
configuration) remain pending and are retried on the next selected watch run, even
when the price is unchanged or that provider request fails.

A timeout, interrupted send, or failed save after sending may mean delivery already
happened. These channels remain uncertain and make the run exit with notification
failure. Inspect the inbox or webhook receiver first. Only if a possible duplicate
is acceptable, run `gflight watch run --id <id> --retry-uncertain` (or `--all` to
apply that decision to every selected watch). This is not exactly-once delivery.
Unknown recovery statuses are held even with this flag. `watch test` remains an
explicit, untracked test notification.

JSON/plain reports add `pending` (remaining alerts), `uncertain` (held or newly
ambiguous channel deliveries), and `recovered` (previously pending alerts completed
this pass). `triggered` counts new observations; `notify_failures` counts alerts
with unresolved delivery. A newer price does not overwrite an older pending alert.
Identical target-price alerts are suppressed while that price remains pending.
Pending destinations are snapshots: changing watch settings does not retarget old
alerts. Disabled/unselected watches are not delivered.

Run one watch writer at a time. Retain the state file for recovery and do not use
older binaries on recovery-bearing state: they do not retain pending deliveries.
Atomic saves do not provide power-loss durability or cross-process coordination.

</details>

### Output delivery failures

A failed or short stdout write exits with status 1 when the command otherwise
succeeded. Existing command error statuses are preserved. The diagnostic goes to
stderr; output may be incomplete. Saved configuration, watches and completed
notifications remain applied. Inspect state before retrying a mutation: gflight
does not retry operations or failed writes to recover a missing receipt.

## Shell completion

Choose your shell. These commands create directories and overwrite the corresponding completion file.

<details>
<summary>Zsh</summary>

```sh
mkdir -p "$(dirname "$(gflight completion path zsh)")"
gflight completion zsh > "$(gflight completion path zsh)"
```

Verification:

```bash
test -s "$(gflight completion path zsh)" && echo "zsh completion installed"
```

</details>

<details>
<summary>Bash</summary>

```sh
mkdir -p "$(dirname "$(gflight completion path bash)")"
gflight completion bash > "$(gflight completion path bash)"
```

Reload your shell to pick up the new file.

</details>

<details>
<summary>Fish</summary>

```sh
mkdir -p "$(dirname "$(gflight completion path fish)")"
gflight completion fish > "$(gflight completion path fish)"
```

Reload your shell to pick up the new file.

</details>

### Bash completion updates

Regenerate the Bash completion script after upgrading, using the installation
command above. Completion now suggests child commands only at a group position,
respects global-option values, and stops at leaf arguments or `--`. It does not
yet suggest leaf flags or dynamic IDs; no CLI syntax or other shell changes are
introduced.

## Scheduled Runs (No Daemon)

Each invocation checks all enabled watches once and may send notifications. Choose one scheduler. Make sure it can access the same provider credentials and configuration as your interactive shell. Replace `YOUR_NAME` with your macOS account name.

```sh
gflight --json watch run --all --once
```

### macOS launchd (recommended)

<details>
<summary>Run at load and every 15 minutes</summary>

Save the following as `~/Library/LaunchAgents/com.agis.gflight.watch.plist` using absolute paths. The scheduler does not expand `~` inside the plist.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>Label</key>
    <string>com.agis.gflight.watch</string>

    <key>ProgramArguments</key>
    <array>
      <string>/Users/YOUR_NAME/.local/bin/gflight</string>
      <string>--json</string>
      <string>watch</string>
      <string>run</string>
      <string>--all</string>
      <string>--once</string>
    </array>

    <key>StartInterval</key>
    <integer>900</integer>

    <key>RunAtLoad</key>
    <true/>

    <key>StandardOutPath</key>
    <string>/Users/YOUR_NAME/Library/Logs/gflight.watch.out.log</string>
    <key>StandardErrorPath</key>
    <string>/Users/YOUR_NAME/Library/Logs/gflight.watch.err.log</string>
  </dict>
</plist>
```

After checking the paths and notification settings, load the job. This starts the first check immediately.

```sh
launchctl bootstrap "gui/$(id -u)" ~/Library/LaunchAgents/com.agis.gflight.watch.plist
launchctl print "gui/$(id -u)/com.agis.gflight.watch"
```

Check `~/Library/Logs/gflight.watch.out.log` and `~/Library/Logs/gflight.watch.err.log` for results. To stop the job, run `launchctl bootout "gui/$(id -u)/com.agis.gflight.watch"`.

</details>

### cron (alternative)

<details>
<summary>Run every 15 minutes via crontab</summary>

```cron
*/15 * * * * /Users/YOUR_NAME/.local/bin/gflight --json watch run --all --once >> /Users/YOUR_NAME/Library/Logs/gflight.watch.cron.log 2>&1
```

For custom state and configuration paths, see [the scheduler wrapper](scripts/run-watch-once.sh).

</details>

## Architecture

<details>
<summary>Source directory guide</summary>

- `internal/cli`: command handlers and CLI-facing validation/output.
- `internal/cli/watch_cmd_mutation.go`: watch create/list/enable/disable/delete command handlers.
- `internal/cli/watch_cmd_run.go`: watch run/test command handlers.
- `internal/cli/watch_service.go`: watch evaluation/selection/run logic (pure service helpers, unit-tested).
- `internal/cli/auth_service.go`: auth status + login mutation/validation helpers.
- `internal/cli/config_service.go`: config key get/set mutation/validation helpers.
- `internal/cli/config_validate.go`: shared runtime/docter config readiness validation.
- `internal/cli/notify_dispatcher.go`: notification abstraction boundary used by CLI orchestration.
- `internal/cli/errors.go`: centralized exit-code/error taxonomy mapping.
- `internal/cli/cli_integration_test.go`: table-driven CLI integration harness for agent flows.
- `internal/provider`: flight data providers (`serpapi`, `google-url`).
- `internal/notify`: terminal and SMTP notification delivery.
- `internal/watcher`: watch persistence store.

</details>

## Release

Run `make verify` during development. Gather evidence with `make changelog-context VERSION=vX.Y.Z`, then review and commit the changelog. Check the release candidate and inspect the dry run.

```sh
make release-check VERSION=vX.Y.Z
make release-dry-run VERSION=vX.Y.Z
```

After approval, publish with `make release VERSION=vX.Y.Z`.

Release scripts:

- `scripts/changelog-context.sh`
- `scripts/release-check.sh`
- `scripts/release.sh`
- `scripts/smoke-real-provider.sh` (opt-in real-network smoke)

Every new changelog list item links to its pull request or direct commit. The approved changelog section becomes the GitHub Release notes. The dry run builds version-stamped macOS archives and renders the Homebrew formula without remote writes. See [RELEASING.md](RELEASING.md) for the full runbook and [release recovery](docs/release-recovery.md) for an interrupted publication.

<details>
<summary>Optional live SerpAPI check</summary>

This uses real requests and may consume quota. Supply `GFLIGHT_SERPAPI_KEY` securely before running the check. The smoke script passes it to a local login process as an argument.

```sh
(
  export RUN_REAL_PROVIDER_SMOKE=1 GFLIGHT_SMOKE_REAL=1
  export GFLIGHT_FROM=SFO GFLIGHT_TO=ATH
  export GFLIGHT_DEPART=$(date -v+30d +%F)
  make release-check VERSION=vX.Y.Z
)
```

To run the smoke test alone, replace the Make command inside the block with `make smoke-real-provider`.

</details>

## Docs

| Guide | What you’ll find |
|---|---|
| [Documentation index](docs/README.md) | Explore project guides |
| [Search](docs/help/search.txt) | Check query options |
| [Create a watch](docs/help/watch-create.txt) | Select prices and notification channels |
| [Run watches](docs/help/watch-run.txt) | Control provider failures |
| [Release guide](RELEASING.md) | Prepare a release |
| [Changelog](CHANGELOG.md) | See release history |
