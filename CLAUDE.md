# CLAUDE.md

Guidance for AI assistants working in this repository.

## What this is

An **unofficial** toolkit for controlling a De'Longhi Pinguino portable air
conditioner (tested on the **EL110**) over WiFi via the De'Longhi Comfort
cloud. It ships three cooperating pieces, all centered on one Python CLI:

1. **`aircon`** — Python 3 CLI that authenticates to the cloud and reads/writes
   device properties. This is the core; everything else shells out to it.
2. **`aircon.30s.py`** — a SwiftBar (macOS menu bar) widget that renders state
   and offers quick actions by calling `aircon`.
3. **`index.js`** — a Homebridge platform plugin that exposes the unit as an
   Apple Home thermostat by calling `aircon`.

The cloud stack is **Gigya/FIDM (OAuth/OIDC) → Ayla Networks (device API)**.

## Repository layout

| Path | Purpose |
| --- | --- |
| `aircon` | Core Python CLI (no extension, has shebang, must stay executable) |
| `aircon.30s.py` | SwiftBar widget; refreshes every 30s (the `30s` in the filename) |
| `index.js` | Homebridge platform plugin (`main` in package.json) |
| `config.schema.json` | Homebridge UI config schema for the plugin |
| `scripts/smoke-homebridge-plugin.js` | No-deps smoke test for the plugin |
| `package.json` | npm metadata; `homebridge` is a peer dependency |
| `requirements.txt` | Python deps: `requests`, optional `python-kasa` |
| `.env.example` | Template for required secrets and optional settings |
| `README.md` | Full end-user setup/usage docs |
| `.env` / `.tokens.json` | **Secrets — gitignored, never commit, never read aloud** |

## Architecture / data flow

```
SwiftBar widget ─┐
                 ├─► subprocess ─► ./aircon raw|on|off|temp|mode|fan|silent
Homebridge plugin┘                      │
                                        ▼
                          Gigya/FIDM OAuth  →  Ayla device API
```

- The **CLI is the single source of truth.** The widget and Homebridge plugin
  never talk to the cloud directly — they invoke `aircon` and parse its stdout
  (`aircon raw` returns the full device property dict as JSON).
- This means a change to property names, modes, or auth in `aircon` propagates
  to both consumers automatically. Prefer changing the CLI over duplicating
  logic in the widget or plugin.

### Auth flow (in `aircon`)

`get_access()` is the entry point. Order of preference:
1. Cached access token from `.tokens.json`.
2. Refresh via Ayla `refresh_token.json`.
3. Full 8-step interactive login in `authenticate()` (Gigya authorize →
   getIDs → accounts.login → getUserInfo → OIDC consent → authorize/continue →
   token exchange → Ayla `token_sign_in`).

Tokens are persisted to `.tokens.json` with `chmod 600`. API calls
(`api_get`/`api_post`) auto-retry once on `401` by forcing a token refresh.

### Device property conventions (EL110)

Read state via property names; write via `set_*` datapoints:

| Concept | Read property | Write property | Values |
| --- | --- | --- | --- |
| Power | `get_device_status` | `set_device_status` | read `1`=on/`2`=off; write `"1"`=on/`"2"`=off |
| Mode | `get_device_mode` | `set_device_mode` | `1`=cool, `2`=dry, `3`=fan |
| Fan | `get_int_fan_speed` | `set_int_fan_speed` | `1`=low, `2`=mid, `3`=high, `4`=auto |
| Setpoint | `temp_setpoint` | `set_temp_setpoint` | 18–32 °C (EL110 min is 18) |
| Silent | `get_silent_function` | `set_silent_function` | `1`/`0` |
| Swing | `get_swing_function` | — | read-only in CLI |
| Room | `room_temp`, `room_hum` | — | sensor values |
| Outdoor | `outdoor_temp`, `outdoor_hum`, `outdoor_Weather_condition` | — | sensor values |

These maps live as module-level dicts at the top of `aircon` (`MODE_MAP`,
`MODE_LABEL`, `FAN_MAP`, `FAN_LABEL`) and are duplicated in `aircon.30s.py`
(`MODE_LABEL`, `MODE_EMOJI`, `FAN_LABEL`, `POWER_LABEL`). **If you change a
mapping, update both files.** `index.js` only deals with on/off + cool, so it
generally doesn't need updating for fan/mode changes.

## CLI commands

`./aircon <command>`:

- `devices` — list devices on the account
- `status` — human-readable current state
- `on` / `off` — power
- `temp <18-32>` — set setpoint
- `mode cool|dry|fan` — set mode
- `fan low|mid|high|auto` — set fan
- `silent on|off` — silent mode
- `raw` — dump all properties as JSON (used by widget + plugin)
- `doctor` — check local config only; **never contacts the cloud**, never
  prints secrets (masks values)
- `login` — force a fresh login (deletes `.tokens.json`)

## Configuration

All config is via `.env` (next to the `aircon` script) or process env vars
(env vars take precedence). Copy `.env.example` to `.env`.

Required: `DELONGHI_EMAIL`, `DELONGHI_PASSWORD`, `DELONGHI_API_KEY`,
`DELONGHI_CLIENT_ID`, `DELONGHI_CLIENT_SECRET`, `DELONGHI_APP_ID`,
`DELONGHI_APP_SECRET`. Optional: `DELONGHI_DSN` (defaults to first device).

The vendor app/client identifiers are **deliberately not committed** — they're
proprietary app config, not user secrets, and bundling them is brittle and may
violate terms. Never add them to the repo, examples, or tests.

Widget-only optional config: `AIRCON_TAPO_HOST`, `AIRCON_TAPO_OUTLET`,
`AIRCON_CLI` (path override), `AIRCON_ENV` (path override),
`AIRCON_TAPO_PYTHON`, and electricity-rate vars
(`AIRCON_ELECTRICITY_RATE_P_PER_KWH`, or the unit/CCL/VAT breakdown).

## Development workflows

### Testing

```sh
npm test          # node --check index.js  +  smoke-homebridge-plugin.js
```

The smoke test stubs the Homebridge `api` and asserts the plugin registers the
platform under the right name. It needs **no Homebridge install and no
network** — keep it that way. There is no Python test suite; validate the CLI
manually with `./aircon doctor` (offline) and, if credentials are present,
`./aircon status`.

### Running the pieces

- CLI: `./aircon doctor` then `./aircon status`.
- Widget: run `./aircon.30s.py` directly to see the SwiftBar plaintext output.
- Plugin: `npm link` into a global Homebridge, or run `npm test` for a quick
  sanity check.

## Conventions & constraints

- **Python:** 3.10+ syntax (uses `X | Y` unions, walrus, f-strings). Std-lib
  plus `requests` only in `aircon`; `python-kasa` is optional and imported
  lazily inside the widget. Keep the CLI dependency-light. `sys.exit("msg")`
  is the error-handling idiom.
- **No build step.** `aircon` and `aircon.30s.py` run in place; both rely on
  `Path(__file__).resolve().parent` to find sibling files (`.env`,
  `.tokens.json`, the `aircon` binary). Preserve that co-location assumption.
- **Executable bits matter.** `aircon` and `aircon.30s.py` must stay `+x`
  (`git update-index --chmod=+x` if needed). The widget filename's `30s`
  encodes the SwiftBar refresh interval — don't rename casually.
- **JS:** plain CommonJS, `'use strict'`, Node ≥18, no runtime dependencies.
  The plugin shells out with `execFile` (array args, never a shell string) and
  caches `aircon raw` for `refreshIntervalSeconds`.
- **SwiftBar output format:** each line is `text | key=value ...`; actions use
  `shell=`/`param0=`/... with `terminal=false refresh=true`. Helpers
  `menu_line`, `action_line`, `cmd`, `preset_cmd` build these — use them rather
  than hand-formatting, and run user/CLI values through `swift_escape`.
- The Homebridge thermostat intentionally exposes only **Off** and **Cool**.
  Dry/fan/silent/swing stay CLI- and widget-only by design; don't add them to
  the thermostat without reason.

## Security (important)

- **Never** commit, print, echo, or paste the contents of `.env` or
  `.tokens.json`. Both are gitignored — keep it that way.
- Don't surface raw `aircon raw` output unreviewed; it can contain the device
  DSN/serial. Mask identifiers (see `mask_value` in `aircon`).
- Don't hardcode vendor app identifiers anywhere in the repo.
- `doctor` is the safe diagnostic — it never contacts the cloud and masks
  values; prefer it when helping a user debug config.

## Git workflow

- Active development branch for this work: `claude/claude-md-docs-lkqcje`.
- Commit with clear messages; push with `git push -u origin <branch>`.
- After pushing, open a **draft** PR if one doesn't already exist.
- Repo: `adamirving92/delonghi-pinguino-swiftbar` (MIT licensed).
</content>
</invoke>
