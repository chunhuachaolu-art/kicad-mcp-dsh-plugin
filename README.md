# kicad-mcp-dsh-plugin

[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (`dsh`) bundle plugin that bridges [kicad-mcp-pro](https://github.com/oaslananka/kicad-mcp-pro) into `dsh` as an MCP tool family (`mcp__kicad__*`): inspect KiCad schematics and PCBs, run ERC/DRC, review BOM/DFM, and export fabrication outputs without leaving your `dsh` session.

This is a zero-code Cordis bundle wrapper (`dsh.manifestVersion: 1`): it resolves the host's built-in `@deepseek-ai/dsh-mcp-client` from `dsh`'s installation scope (no shadowed copy in your profile's `node_modules`), supports live HMR activation without restarting `dsh`, and forwards configuration through environment variables.

## Install / Upgrade

```bash
dsh plugin --profile web add github:chunhuachaolu-art/kicad-mcp-dsh-plugin
```

Works with any profile (`web`, `headless`, `acp`, custom profiles). If you are upgrading from `v0.1.0` or `v0.1.1` (which pinned `@deepseek-ai/dsh-mcp-client` in `dependencies`), re-running `add` removes the stale local `dsh-mcp-client` copy so the profile uses the host's native MCP client across `dsh` `0.2.2-rc.x` and `0.2.3-alpha.x`.

## Requirements

- **[dsh](https://www.npmjs.com/package/@deepseek-ai/dsh) `>= 0.2.0`** (verified on `0.2.2-rc.5` and `0.2.3-alpha.2+`):
  - Node.js `>= 24.9.0` for `dsh 0.2.2-rc.x`, or Node.js `^24.22.3 || >=26.13.1` for `dsh 0.2.3-alpha.2+`.
- **Python `>= 3.13`** with [kicad-mcp-pro](https://pypi.org/project/kicad-mcp-pro/) (`4.x` supported):
  ```bash
  pip install -U kicad-mcp-pro
  ```
  The `kicad-mcp-pro` executable must be reachable on `PATH`, or pointed to via `KICAD_MCP_CMD`.
- **KiCad 9 or 10**:
  - File-based tools (ERC/DRC/BOM/Gerber/STEP exports) run headless through `kicad-cli`.
  - Live board-interactive tools additionally require the KiCad GUI running with its IPC/socket API enabled.

## Configuration

All knobs are environment variables read by the Cordis patch at `dsh` startup:

| Variable | Default | Meaning |
|---|---|---|
| `KICAD_MCP_CMD` | `kicad-mcp-pro` | Executable used to launch the stdio MCP server (set to full venv path such as `.../Scripts/kicad-mcp-pro.exe` when not on `PATH`). |
| `KICAD_MCP_PROFILE` | `default` | Tool profile of `kicad-mcp-pro`: `default` (24 read-only tools), `review`, `build`, `release`, `expert` (377+ tools), `full`, `pcb_layout`, `schematic_authoring`, ... |
| `KICAD_MCP_OPERATING_MODE` | *(server default: `readonly`)* | Optional risk gate forwarded to `kicad-mcp-pro`: `readonly`, `write`, `manufacturing`, or `experimental`. Only injected when set. |
| `KICAD_MCP_KICAD_CLI` | *(auto-detect)* | Explicit path to `kicad-cli` when not on `PATH`. Omitted when unset so `kicad-mcp-pro`'s built-in discovery runs normally. |
| `KICAD_MCP_PROJECT_DIR` | *(none)* | Optional default KiCad project directory passed to `kicad-mcp-pro` at startup. |
| `KICAD_MCP_CWD` | `""` | Optional working directory for the spawned `kicad-mcp-pro` child process. |
| `KICAD_MCP_LOG_LEVEL` | `warning` | Server-side log level (`debug`, `info`, `warning`, `error`, `critical`). |
| `KICAD_MCP_TOOL_LOADING` | `eager` | Tool registration mode on `dsh >= 0.2.3-alpha.1`: `eager` exposes all tools up front; `on-demand` keeps large profiles (`expert`/`full`) out of every turn's prompt prefix and exposes `mcp__kicad__load_tools` instead. Ignored harmlessly on `dsh 0.2.2`. |
| `KICAD_MCP_STARTUP_TIMEOUT_MS` | `60000` | Timeout (ms) for initial stdio handshake and tool discovery. |
| `KICAD_MCP_TOOL_TIMEOUT_MS` | `300000` | Timeout (ms) per MCP tool call (e.g. DRC, STEP, or fabrication exports). |

### Example — Dedicated venv + non-PATH KiCad + large profile on-demand

```bash
export KICAD_MCP_CMD="E:/kicad-venv/Scripts/kicad-mcp-pro.exe"
export KICAD_MCP_KICAD_CLI="F:/kicad/bin/kicad-cli.exe"
export KICAD_MCP_PROFILE="expert"
export KICAD_MCP_OPERATING_MODE="write"
export KICAD_MCP_TOOL_LOADING="on-demand"
dsh web
```

## Troubleshooting

- **Upgrading from `v0.1.0` / `v0.1.1` (`disabling profile plugin row "mcp-kicad"`)** — Earlier versions listed `@deepseek-ai/dsh-mcp-client` under `dependencies`, causing `pnpm` to hoist an older copy into `<profile>/node_modules` and trigger `dsh`'s startup compatibility gate whenever `dsh` upgraded. Note that `dsh --dump-config` only prints the static config tree and does **not** catch runtime row disabling. Upgrade to `v0.2.0+` so `@deepseek-ai/dsh-mcp-client` resolves directly from the `dsh` host installation with zero version drift.
- **`kicad-mcp-pro` not found** — Run `kicad-mcp-pro --help` in the same shell you launch `dsh` from; if it is in a dedicated virtualenv, set `KICAD_MCP_CMD` to its absolute executable path.
- **DRC/ERC reports `kicad-cli` not found** — Set `KICAD_MCP_KICAD_CLI` to your `kicad-cli` binary (do **not** set it to an empty string `""`).
- **Context / token bloat with `expert` or `full` profiles** — Set `KICAD_MCP_TOOL_LOADING=on-demand` on `dsh 0.2.3+` so the 377+ tool schemas are loaded on demand via `mcp__kicad__load_tools` rather than sent on every turn.
- **Board-interactive tools error out** — Start the KiCad GUI and enable its IPC/socket API; headless file-based tools work via `kicad-cli` without the GUI.

## Credits & License

- All EDA and MCP server functionality is provided by [kicad-mcp-pro](https://github.com/oaslananka/kicad-mcp-pro) (MIT, by oaslananka) and the official `@deepseek-ai/dsh-mcp-client`.
- This plugin: MIT — see [LICENSE](LICENSE) and [NOTICE](NOTICE).
