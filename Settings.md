# Settings

Everything is saved as soon as you change it. There are two places: the application **Settings** page, and the **settings of a cluster**.

## Application settings

Open **Settings** with the gear at the bottom of the cluster rail, or the **Settings** entry in the sections tree.

| Section | What it does |
|---|---|
| **Appearance** | **Theme**: System (follows your operating system), Light or Dark. **Language**: the interface is in English; translations live in `src/locales/<language>/`, so a new language is a new folder there. |
| **Editor** | **Color scheme** of YAML in the editor, the details panel and Helm: Auto (One Dark in the dark theme, GitHub Light in the light theme), One Dark, GitHub Dark, GitHub Light, Dracula, Nord, Solarized Dark, Solarized Light. |
| **Helm** | Where the `helm` program is: **Find helm in PATH**, or **Use this binary** with a path (**Browse…**). Shows the version found. Installing and changing Helm releases needs it; viewing releases does not. |
| **Kubeconfig** | The sources of clusters (`KUBECONFIG` or `~/.kube/config`, files you added, pasted ones, and the ones Sextant made for cloud clusters), with **Remove** for added, pasted and cloud ones. See [Getting started](Getting-started). |
| **Terminal** | **Node shell image**: the container image of the temporary privileged pod behind **Shell** on a node. Default `busybox:stable`; an empty field restores it. The image needs `nsenter` (busybox has it). Saved when you press Enter or leave the field; it applies to the next node shell. See [Shell on a node](Using-Sextant#shell-on-a-node). |
| **AI agents (MCP)** | The MCP server: on and off, port, token, ready-made configuration for Claude Code, Claude Desktop and Cursor, the activity log. See [MCP server](MCP-server). |
| **Extensions** | Installed extensions (enable, disable, permissions, reload, activity, remove, their own settings sections), **Install from file…**, **Install from URL…**, **Load unpacked folder…** and **Extension activity**. See [Extensions](Extensions). |
| **Updates** | The running version, **Check for updates when Sextant starts**, **Check for updates**. See [[Installation]]. |

![Settings: AI agents (MCP)](images/settings-mcp.png)

## Cluster settings

Right-click a cluster in the rail and choose **Settings**.

| Section | What it does |
|---|---|
| **General** | **Display name** (empty: the context name), **Icon** (letters, an emoji or a picture, **Reset icon**), **Color label**, and read-only information: context, cluster, server, user and the kubeconfig the cluster comes from. |
| **Metrics** | **Prometheus**: **Find automatically** (default), **Manual address** (a Service as `namespace/service:port` with an optional path prefix, or an `http://` / `https://` URL) or **Off**. **Current CPU and memory from**: Automatic (metrics-server, else Prometheus), metrics-server, Prometheus or Off. Shows what was found. Prometheus is used for the last-hour charts. |
| **AI agent access** | What agents connected through the MCP server may do in this cluster: **Off** (default), **Read-only**, **Read + write (no delete)**, **Full** or **Custom** rules. See [MCP server](MCP-server). |

## Where Sextant keeps its files

Sextant has no account and no server. Everything stays on your computer, in two folders named after the application identifier `dev.sextant.app`:

| System | Settings folder | Data folder |
|---|---|---|
| Linux | `~/.config/dev.sextant.app/` (`$XDG_CONFIG_HOME` is honored) | `~/.local/share/dev.sextant.app/` (`$XDG_DATA_HOME` is honored) |
| macOS | `~/Library/Application Support/dev.sextant.app/` | the same folder |
| Windows | `%APPDATA%\dev.sextant.app\` | the same folder |

| File | Folder | What it holds |
|---|---|---|
| `settings.json` | settings | Theme, language, editor scheme, `helm` path, node shell image, kubeconfig sources, per-cluster settings (names, colors, icons, Prometheus, agent access rules), window size, MCP on/off and port, installed extensions and the permissions you granted them |
| `mcp-token` | settings | The MCP token (readable only by you on Linux and macOS) |
| `kubeconfigs/` | data | Private copies of pasted kubeconfigs, and `cloud-aws.yaml`, `cloud-gcp.yaml`, `cloud-azure.yaml` with the cloud clusters you added (addresses and certificate authorities, no credentials; readable only by you on Linux and macOS) |
| `mcp-audit.jsonl` | data | The agent activity log (last 2000 entries) |
| `extensions/`, `extensions-data/` | data | Installed extensions (`<id>/<version>/`) and each extension's own data (`<id>.json`); see [Extensions](Extensions#where-the-files-are) |
| `extensions-audit.jsonl` | data | The extension activity log (last 2000 entries) |

Temporary files: Sextant gives the local terminal and `helm` a private single-context kubeconfig in your system's temporary folder (named `sextant-kubeconfig-…`, readable only by you), which is removed when the session ends; leftovers after a crash are cleaned up at the next start.

### A damaged settings file

If `settings.json` cannot be read or parsed, Sextant copies it to `settings.json.bak-<date>-<time>` next to it, starts with default settings and shows a banner with the path of the copy. If the file cannot be written (permissions), Sextant says changes are not saved; fix the permissions and restart. Sextant never overwrites a file it could not read.

## Environment variables

| Variable | Effect |
|---|---|
| `KUBECONFIG` | Where Sextant reads clusters from (every file in the list), instead of `~/.kube/config` |
| `SHELL` | The shell of the local terminal on Linux and macOS (otherwise `/bin/sh`) |
| `XDG_CONFIG_HOME`, `XDG_DATA_HOME` | Move the settings and data folders on Linux; handy for a throwaway profile |

Sextant sends no telemetry. Apart from your clusters (and Argo CD, through the cluster), the only server it contacts is GitHub, for the update check, which you can turn off in **Settings → Updates**.
