# Troubleshooting

Find your problem below. If it is not here, [open an issue](https://github.com/FriendsOfKubernetes/sextant/issues) with your system, the Sextant version (**Settings → Updates**) and what you saw.

## Clusters

**"No clusters found" or a cluster is missing.**
Sextant reads `KUBECONFIG` (every file in it) or `~/.kube/config`, plus files you add. The welcome screen lists the paths it checked. If you set `KUBECONFIG` in a shell profile, a program started from a launcher or the Dock may not see it: start Sextant from a terminal, or add the file with **+ → Add kubeconfig file**. After editing a kubeconfig, press **Refresh kubeconfig** (the circular arrows in the cluster rail). A file that cannot be parsed is flagged next to its source and in **Settings → Kubeconfig**; the clusters from the other files keep working.

**"Cannot connect to <name>".**
The message below it says why. The usual causes:

| Message | What it means and what to do |
|---|---|
| The cluster cannot be reached | The server is down, the address is wrong, or you are not on the VPN. Check that `kubectl --kubeconfig <file> get nodes` works from a terminal. Sextant waits about 10 s for a connection before it gives up. |
| The cluster did not accept the credentials (401) | Expired token or certificate. Log in again with your usual tool (for example your cloud CLI) and press **Reconnect**. |
| The authentication plugin from the kubeconfig is missing or failed | The kubeconfig runs a helper program (`aws`, `gke-gcloud-auth-plugin`, `kubelogin`...) that Sextant could not start. A program started from a launcher may have a shorter `PATH` than your terminal; start Sextant from a terminal, or give the plugin's full path in the kubeconfig. |
| The server certificate was not accepted | The cluster's certificate authority is missing from the kubeconfig or does not match the server. |
| You don't have permission to do this (403) | You are connected, but your account may not do that. See the next point. |

**A table says "No permission in…" or "You don't have permission to list…".**
Your account may read only some namespaces, or not that kind. Sextant shows what it can and names the namespaces it cannot read. Pick the namespaces you may read in the namespace selector, or ask the cluster administrator for access.

**"The cluster does not serve <kind>".**
The cluster does not have that API (an older cluster, or the CRD is not installed).

**A new CRD (Flux, Argo CD, an operator) does not appear.**
It should appear within a second or two without reconnecting. If it does not, **Reconnect** the cluster.

**Everything is slow, or the first load takes long.**
On a big cluster (hundreds of CRDs, thousands of pods) the first discovery takes time; the built-in kinds open without waiting for it. A line "The cluster is slow to respond" with a seconds counter means the API server is answering slowly. Sextant retries `429`, `503` and `504` answers a few times by itself. Narrowing the namespace selector makes tables lighter.

## Metrics

**CPU and memory show `n/a`, or "Metrics are unavailable".**
There is no source. Current values come from **metrics-server** (install it in the cluster) or from **Prometheus**. Open the cluster's settings → **Metrics** to see what Sextant found, and set the Prometheus address by hand if yours is not found automatically.

**There are no charts.**
The last-hour charts need Prometheus. If it is in the cluster, Sextant looks for it automatically; otherwise set **Manual address** in the cluster's **Metrics** settings.

## Helm

**"Helm is not installed".**
You can view releases without Helm, but installing, upgrading, rolling back and uninstalling need the `helm` program. Install it ([guide](https://helm.sh/docs/intro/install/)) and come back to the window, or choose the binary in **Settings → Helm**. If Sextant says the chosen file "is not a working helm binary", point it at the real `helm` executable.

**A release says "unreadable".**
The stored data of that revision cannot be decoded. Sextant shows the latest revision it can read.

## Shells, logs and port forwarding

**The shell says it failed.**
Sextant tries `bash` and then `sh` in the container. A minimal image (distroless, scratch) has neither; use a debug container or `kubectl debug`.

**The local terminal uses the wrong cluster.**
The shell's startup files may export their own `KUBECONFIG`, which wins. Run `kubectl config current-context` before changing anything.

**"Local port … is already in use".**
Choose **Use a free port** in the port-forward dialog.

**Logs stop.**
A stream ends when the container ends. Press **Reconnect** in the log tab, or tick **Previous container** to see the log before a restart.

## Updates and installers

**macOS says the app "is damaged".** Run `xattr -dr com.apple.quarantine /Applications/Sextant.app`. See [[Installation]].

**Windows shows "Windows protected your PC".** Choose **More info → Run anyway**. See [[Installation]].

**"Updates are turned off in this build".** A build without the project's update key does not update itself. Download new versions from the [releases page](https://github.com/FriendsOfKubernetes/sextant/releases).

**An update cannot be installed.** A `.deb` is updated with your package manager; a copy that is not an installed package cannot replace itself. Sextant says which one applies. "Could not reach GitHub" is a network or proxy problem.

## Settings

**A banner says the settings file was damaged.**
Sextant started with defaults and copied the old file to `settings.json.bak-…` next to it. Copy back what you need from it. See [[Settings]].

**"Changes are not saved".**
The settings file cannot be written. Fix its permissions and restart Sextant.

## Argo CD

**The diff asks me to sign in.** Sextant tried your saved login, `argocd-initial-admin-secret` and API tokens in Secrets labelled `app.kubernetes.io/part-of=argocd`. Enter a user and password, or an API token. Single sign-on is not supported; use a token. **Remember on this computer** saves the login in your system keychain.

**"Several namespaces of this cluster look like an Argo CD installation…".** Sextant refuses to guess, because connecting to a look-alike could expose your password. Ask the administrator to check the Argo CD installation (a cluster-wide Argo CD is recognized by the ClusterRoleBinding of `argocd-application-controller` or `argocd-server`).

**"Argo CD is not reachable".** The `argocd-server` pod is not ready or does not answer.

## AI agents (MCP)

Problems with the port, the token, Claude Desktop or refused calls are covered on the [MCP server](MCP-server#troubleshooting) page.
