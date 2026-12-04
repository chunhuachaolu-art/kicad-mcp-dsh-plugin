# kicad-mcp-dsh-plugin

[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (`dsh`) bundle plugin that bridges [kicad-mcp-pro](https://github.com/oaslananka/kicad-mcp-pro) into `dsh` as an MCP tool family (`mcp__kicad__*`): inspect KiCad schematics and PCBs, run ERC/DRC, review BOM/DFM, and export fabrication outputs without leaving your `dsh` session. How much of that you get depends on the upstream tool profile: out of the box you get the read-only review set of `default` (ERC/DRC, BOM pricing, DFM and design-rule checks, schematic and board inspection), while fabrication exports such as Gerber, drill or pick-and-place need `KICAD_MCP_PROFILE=expert` (or `full`) together with `KICAD_MCP_OPERATING_MODE=manufacturing` (or `experimental`) — see [What each profile exposes](#what-each-profile-exposes).

This is a zero-code Cordis bundle wrapper (`dsh.manifestVersion: 1`): it resolves the host's built-in `@deepseek-ai/dsh-mcp-client` from `dsh`'s installation scope (no shadowed copy in your profile's `node_modules`), supports live HMR activation without restarting `dsh`, and forwards configuration through environment variables.

## Install / Upgrade

```bash
dsh plugin --profile web add github:chunhuachaolu-art/kicad-mcp-dsh-plugin#v0.3.1
```

Works with any profile (`web`, `headless`, `acp`, custom profiles). The tag pins the release documented here. To upgrade, add the newer release by its tag. If you installed with an untagged address instead, re-running it is not an upgrade: pnpm sees an unchanged spec, reports the lockfile up to date and keeps the locked commit, while the command still exits successfully — run `dsh plugin --profile web update kicad-mcp-dsh-plugin` in that case.

If you are upgrading from `v0.1.0` or `v0.1.1`, which bundled `@deepseek-ai/dsh-mcp-client` under `dependencies`, do not upgrade in place. The bundled copy's version still satisfies the peer range of `v0.2.0+`, so pnpm keeps it bound as the peer (and `dsh plugin --profile web install --force` finds the lockfile up to date), and `dsh` `0.2.2` and later then disable the `mcp-kicad` row at startup. Remove the plugin from the profile first, then add the new release:

```bash
dsh plugin --profile web remove kicad-mcp-dsh-plugin
dsh plugin --profile web add github:chunhuachaolu-art/kicad-mcp-dsh-plugin#v0.3.1
```

After restarting `dsh`, the launch terminal must not print `disabling profile plugin row "mcp-kicad"`.

## Requirements

- **[dsh](https://www.npmjs.com/package/@deepseek-ai/dsh) `>= 0.2.0`** (verified on `0.2.2-rc.5` and `0.2.3-alpha.2+`):
  - Node.js `>= 24.9.0` for `dsh 0.2.2-rc.x`, or Node.js `^24.22.3 || >=26.13.1` for `dsh 0.2.3-alpha.2+`.
- **Python `>= 3.13`** with [kicad-mcp-pro](https://pypi.org/project/kicad-mcp-pro/) (tested on `4.3.0` and `4.25.0`; other `4.x` releases may work, but tool counts vary between releases and the upstream license changed at `4.17.0` — see [Credits & License](#credits--license) and [What each profile exposes](#what-each-profile-exposes)):
  ```bash
  pip install -U kicad-mcp-pro
  ```
  This plugin is a zero-code bundle and does not pin the Python package, so `-U` tracks the latest release and its tool set may differ from the counts documented here. To reproduce the documented behaviour exactly, pin the verified release instead:

  ```bash
  pip install "kicad-mcp-pro==4.25.0"
  ```

  The `kicad-mcp-pro` executable must be reachable on `PATH`, or pointed to via `KICAD_MCP_CMD`, **before `dsh` starts**: since `v0.3.0` a backend that cannot be launched fails the plugin row at startup instead of leaving a session that silently has no KiCad tools (see [Troubleshooting](#troubleshooting)).
- **KiCad 9 or 10**:
  - File-based tools (ERC/DRC/BOM/Gerber/STEP exports) run headless through `kicad-cli`.
  - Live board-interactive tools additionally require the KiCad GUI running with its IPC/socket API enabled.

## Configuration

All knobs are environment variables read by the Cordis patch at `dsh` startup:

| Variable | Default | Meaning |
|---|---|---|
| `KICAD_MCP_CMD` | `kicad-mcp-pro` | Executable used to launch the stdio MCP server (set to full venv path such as `.../Scripts/kicad-mcp-pro.exe` when not on `PATH`). |
| `KICAD_MCP_PROFILE` | `default` | Tool profile of `kicad-mcp-pro`: `default`, `review`, `build`, `release`, `expert`, `full`, `pcb_layout`, `schematic_authoring`, ... Which tools each profile exposes, and which of them include the exports, is listed in [What each profile exposes](#what-each-profile-exposes). |
| `KICAD_MCP_OPERATING_MODE` | *(server default: `readonly`)* | Optional risk gate forwarded to `kicad-mcp-pro`: `readonly`, `write`, `manufacturing`, or `experimental`. Only injected when set. |
| `KICAD_MCP_KICAD_CLI` | *(auto-detect)* | Explicit path to `kicad-cli` when not on `PATH`. Omitted when unset so `kicad-mcp-pro`'s built-in discovery runs normally. |
| `KICAD_MCP_KICAD_TOKEN` | *(none)* | Optional token for KiCad's IPC/API socket, forwarded only when set. `dsh` strips inherited environment names containing `TOKEN`, so exporting `KICAD_MCP_KICAD_TOKEN` (or `KICAD_API_TOKEN`) in your shell is not enough — only this variable reaches `kicad-mcp-pro`. |
| `KICAD_MCP_PROJECT_DIR` | *(none)* | Optional default KiCad project directory passed to `kicad-mcp-pro` at startup. |
| `KICAD_MCP_CWD` | `""` | Optional working directory for the spawned `kicad-mcp-pro` child process. |
| `KICAD_MCP_LOG_LEVEL` | `warning` | Server-side log level (`debug`, `info`, `warning`, `error`, `critical`). |
| `KICAD_MCP_TOOL_LOADING` | `eager` | Tool registration mode on `dsh >= 0.2.3-alpha.1`: `eager` exposes all tools up front; `on-demand` keeps large profiles (`expert`/`full`) out of every turn's prompt prefix and exposes `mcp__kicad__load_tools` instead. Ignored harmlessly on `dsh 0.2.2`. |
| `KICAD_MCP_STARTUP_TIMEOUT_MS` | `60000` | Timeout (ms) for initial stdio handshake and tool discovery. |
| `KICAD_MCP_TOOL_TIMEOUT_MS` | `300000` | Timeout (ms) per MCP tool call (e.g. DRC, STEP, or fabrication exports). |
| `KICAD_MCP_FAIL_ON_STARTUP` | `true` | When `true`, a failed first connection or tool discovery makes the `mcp-kicad` plugin row fail at startup with an error, so a missing or misconfigured backend is visible right away; fix the cause, then reload the plugin or restart `dsh`. Set to `0` (or `false`, `no`, `off`) to keep the older behaviour: `dsh` loads the row with no tools and retries the connection up to 10 times. Reconnection after a successful start is not affected. |

Where the values may come from: `dsh` resolves every variable as *inherited environment* > `.env` in the directory you start `dsh` from > `.env` in the Harness home (`~/.dsh/.env`), and the first layer that sets a name wins. Its `.env` checks refuse only the names that decide how `dsh` itself boots (`PATH`, `NODE_OPTIONS`, `DSH_*`, proxies, …), so every variable above may also come from the launch directory's `.env` — including `KICAD_MCP_CMD`, `KICAD_MCP_CWD` and `KICAD_MCP_KICAD_CLI`, which decide **which programs run** (`KICAD_MCP_CWD` included: the backend is started without a shell, and Windows then searches a bare command name in that directory first). Treat that file as code: with this plugin enabled, start `dsh` only from directories you trust — a `.env` that travels with a cloned repository can otherwise choose the program that gets launched. An exported value always outranks any `.env`.

### Example — Dedicated venv + non-PATH KiCad + fabrication exports on-demand

```bash
export KICAD_MCP_CMD="E:/kicad-venv/Scripts/kicad-mcp-pro.exe"
export KICAD_MCP_KICAD_CLI="F:/kicad/bin/kicad-cli.exe"
export KICAD_MCP_PROFILE="expert"
# "manufacturing" adds the fabrication exports (Gerber, drill, pick-and-place, BOM, STEP);
# use "write" for the editing tools instead, or "experimental" for the largest set.
export KICAD_MCP_OPERATING_MODE="manufacturing"
export KICAD_MCP_TOOL_LOADING="on-demand"
dsh web
```

## What each profile exposes

The feature list at the top is the union across upstream profiles. `default` is deliberately a small read-only review set; exports only appear in larger profiles. Tool counts below were measured on `kicad-mcp-pro` `4.25.0` with the KiCad GUI not running — other releases differ, and tools that need a live KiCad IPC connection stay hidden until the KiCad GUI is running:

| `KICAD_MCP_PROFILE` | default mode (`readonly`) | `write` | `manufacturing` | `experimental` |
|---|---|---|---|---|
| `default` | 25 | 25 | 25 | 25 |
| `review` | 25 | 25 | 25 | 25 |
| `build` | 12 | 18 | 12 | 18 |
| `release` | 20 | 20 | 24 | 24 |
| `pcb_layout` | 56 | 98 | 58 | 113 |
| `schematic_authoring` | 75 | 190 | 78 | 196 |
| `expert` | 129 | 282 | 164 | 333 |
| `full` | 129 | 282 | 164 | 333 |

Where the export tools live on `4.25.0`:

- `default` and `review` contain no export tools at all — only ERC/DRC, BOM pricing (`lib_get_bom_with_pricing`), DFM and design-rule checks, and read-only inspection of the schematic and board.
- `export_bom`, `export_step` and the other 3D / PDF / SVG / netlist exporters are available from `expert` and `full` upwards, in every operating mode.
- `export_gerber`, `export_drill`, `export_pick_and_place`, `export_odb`, `export_ipc2581` and the other fabrication-package exporters appear from `expert` and `full` upwards only with `KICAD_MCP_OPERATING_MODE=manufacturing` or `experimental`.
- Below `expert` the only fabrication outputs are `export_manufacturing_package` (`release` with `manufacturing` or `experimental`) and, in `schematic_authoring`, `variant_export_schematic` and `variant_export_bom` in every operating mode plus `variant_export_manufacturing_package` with `manufacturing` or `experimental`. (`drc_export_rules` and `route_export_dsn` export rule and routing files, not fabrication data.)
- `KICAD_MCP_KICAD_CLI` does not change the list; it decides whether the `kicad-cli`-backed tools succeed when called.

Large profiles pay a context price: on `4.25.0`, the complete MCP tool definitions of `expert` — name, description, input and output schemas, annotations — amount to roughly 133K characters in the default operating mode and 423K under `experimental`; the input schemas alone are about 27K and 95K. What `dsh` sends per turn depends on its own tool serialization, so combine it with `KICAD_MCP_TOOL_LOADING=on-demand` (see [Troubleshooting](#troubleshooting)).

## Troubleshooting

- **No `mcp__kicad__*` tools, or the `mcp-kicad` row does not activate** — Since `v0.3.0` a backend that cannot be launched fails fast: the launch terminal prints the cause (usually `'"kicad-mcp-pro"' is not recognized`, i.e. the executable is neither on `PATH` nor set through `KICAD_MCP_CMD`), then `dsh: warning: 1 entry did not activate` and `mcp-kicad (@deepseek-ai/dsh-mcp-client): Error: mcp-client(kicad): initial connection or tool synchronization failed`. The rest of `dsh` still starts. Fix the cause (see the entries below), then reload the plugin or restart `dsh`. Before `v0.3.0` (or with `KICAD_MCP_FAIL_ON_STARTUP=0`) the row stayed active with zero tools while the host retried ten times — about 2.5 minutes of `is not recognized` errors — and the Connectors settings page still listed the server as on. To switch KiCad off on purpose, disable the plugin row instead (plugin manager, or `- id: mcp-kicad` with `disabled: true` in the profile's `cordis.patch.yml`): a disabled row never starts the backend.
- **`Tool already exists: sch_annotate` in the terminal at startup** — Harmless upstream noise: `kicad-mcp-pro` `4.25.0` registers that tool twice in most profiles, and the MCP Python SDK warns while keeping a single definition. Nothing to configure on the `dsh` side.
- **Installed next to `kicad-studio-dsh-plugin`** — Keep the two plugins in separate profiles. Both insert a row with id `mcp-kicad` and the server name `kicad`, so within one profile only the bundle listed later in `dsh.profile.bundles` takes effect and the other is silently dropped. On top of that, `kicad-studio-dsh-plugin` `0.1.0` and earlier install their own copy of `@deepseek-ai/dsh-mcp-client@0.2.1-rc.2`, which `dsh` `0.2.2` and later refuse at startup — both `mcp-kicad` rows get disabled: `disabling profile plugin row "mcp-kicad": Plugin @deepseek-ai/dsh-mcp-client@0.2.1-rc.2 is incompatible with dsh …`.
- **Upgrading from `v0.1.0` / `v0.1.1` (`disabling profile plugin row "mcp-kicad"`)** — Earlier versions listed `@deepseek-ai/dsh-mcp-client` under `dependencies`, so `pnpm` hoisted an older copy into `<profile>/node_modules`, which `dsh` `0.2.2` and later refuse at startup. An in-place `add` keeps that copy even though it reports success and updates the version: the old client still satisfies the peer range of `v0.2.0+`, so pnpm binds it as the peer, and `install --force` finds the lockfile up to date. Remove the plugin from the profile, then add the new release (see [Install / Upgrade](#install--upgrade)); from `v0.2.0+` the host's own `@deepseek-ai/dsh-mcp-client` is used directly, with zero version drift. Note that `dsh --dump-config` only prints the static config tree and does **not** catch runtime row disabling.
- **`kicad-mcp-pro` not found** — Run `kicad-mcp-pro --help` in the same shell you launch `dsh` from; if it is in a dedicated virtualenv, set `KICAD_MCP_CMD` to its absolute executable path.
- **A backend you never configured starts, or `KICAD_MCP_CMD` seems to be ignored** — Check for a `.env` in the directory `dsh` was started from and in `~/.dsh/.env`: a value there is used whenever the variable is not exported, and an exported value always wins. See [Configuration](#configuration).
- **DRC/ERC reports `kicad-cli` not found** — Set `KICAD_MCP_KICAD_CLI` to your `kicad-cli` binary (do **not** set it to an empty string `""`).
- **Context / token bloat with `expert` or `full` profiles** — Set `KICAD_MCP_TOOL_LOADING=on-demand` on `dsh 0.2.3+` so their tool schemas are loaded on demand via `mcp__kicad__load_tools` rather than sent on every turn (on `4.25.0`, `expert` is 129 tools in the default operating mode and up to 333 under `experimental`).
- **Board-interactive tools error out** — Start the KiCad GUI and enable its IPC/socket API; headless file-based tools work via `kicad-cli` without the GUI. If your KiCad API requires a token, set `KICAD_MCP_KICAD_TOKEN` — a token merely exported in your shell never reaches the server.

## Credits & License

- All EDA and MCP server functionality is provided by [kicad-mcp-pro](https://github.com/oaslananka/kicad-mcp-pro) by oaslananka. Its license is **AGPL-3.0-only since `4.17.0`** (releases through `4.16.0` were MIT) — check the license of the version you install. The official `@deepseek-ai/dsh-mcp-client` is MIT.
- This plugin: MIT — see [LICENSE](LICENSE) and [NOTICE](NOTICE).
