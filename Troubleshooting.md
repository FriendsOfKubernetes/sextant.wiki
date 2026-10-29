# Troubleshooting

Find your problem below. If it is not here, [open an issue](https://github.com/FriendsOfKubernetes/sextant/issues) with your system, the Sextant version and what you saw. In **About Sextant** (the tray icon's menu, or the end of **Settings**), **Copy version info** puts the version, the install kind, the operating system, the web view and Tauri versions on the clipboard; paste it into the issue (see [About Sextant](Settings#about-sextant)).

## Clusters

**"Forbidden" errors everywhere, because I may not list namespaces.** Since 0.25 Sextant notices this when it connects: "All namespaces" becomes "All accessible (N)" with the namespaces it found (the kubeconfig context's, your ServiceAccount's, your OpenShift projects) and you may read. Type any other namespace into the namespace filter and press Enter: it is checked and remembered. The list is under the cluster's settings → **Connection** → **Accessible namespaces**. See [Using Sextant](Using-Sextant#resource-tables).

**"No clusters found" or a cluster is missing.**
Sextant reads `KUBECONFIG` (every file in it) or `~/.kube/config`, plus files you add. The welcome screen lists the paths it checked. If you set `KUBECONFIG` in a shell profile, a program started from a launcher or the Dock may not see it: start Sextant from a terminal, or add the file with **+ → Add kubeconfig file**. After editing a kubeconfig, press **Refresh kubeconfig** (the circular arrows in the cluster rail). A file that cannot be parsed is flagged next to its source and in **Settings → Kubeconfig**; the clusters from the other files keep working.

**"Cannot connect to <name>".**
The message below it says why. The usual causes:

| Message | What it means and what to do |
|---|---|
| The cluster cannot be reached | The server is down, the address is wrong, or you are not on the VPN. Check that `kubectl --kubeconfig <file> get nodes` works from a terminal. Sextant waits about 10 s for a connection before it gives up. |
| The cluster did not accept the credentials (401) | Expired token or certificate. Log in again with your usual tool (for example your cloud CLI) and press **Reconnect**. |
| The authentication plugin from the kubeconfig is missing or failed | The kubeconfig runs a helper program (`aws`, `gke-gcloud-auth-plugin`, `kubelogin`, `yc`...) that Sextant could not start, or that ran and failed. See the next two points. |
| The server certificate was not accepted | The cluster's certificate authority is missing from the kubeconfig or does not match the server. |
| You don't have permission to do this (403) | You are connected, but your account may not do that. See the next point. |

**"The login program … was not found" (exec auth plugin not found).**
The kubeconfig's `exec.command` names a program Sextant cannot start. The message names the command exactly as the kubeconfig writes it and says which case it is:

- *not in any folder of Sextant's PATH*: the command is a bare name such as `aws` or `kubelogin`, and no folder on Sextant's `PATH` has it.
- *does not exist*: the file at that path is not there.
- *the folder does not exist on this computer*: the command is a path such as `/home/me/yandex-cloud/bin/yc`, and the folder is missing. This is typical of a kubeconfig **generated on another computer or in WSL**, and then copied or used on Windows.
- *cannot be run, it is not an executable file*: the file exists but is not a program.

What to do: generate the kubeconfig again on this computer with the cloud CLI, or edit the kubeconfig file (Sextant does not change a context's `exec` block) so the command is the bare tool name and the tool is on `PATH`. If you installed the tool after Sextant (or after your desktop session) started, Sextant's `PATH` does not have it yet: restart Sextant, and on Windows sign out and in first. Sextant checks every context of every source when it reads the kubeconfig and marks such a cluster in the rail with the command and the reason, before you connect; it never runs the plugin to check.

**"The auth plugin … failed with exit code …".**
The program started and refused. Below the message Sextant shows **What the login program printed (secrets masked)**: the last lines the program wrote to its error output, in a scrollable block with **Copy**. Typical causes are that you are not signed in, your session expired, or a profile or cluster id the kubeconfig names does not exist for this account. Sign in by running the program in a terminal, then press **Reconnect**: `yc init`, `aws sso login`, `gcloud auth login`, `az login` or `kubelogin` (the one your kubeconfig uses). The same block appears when you check a kubeconfig before adding it. Only the error output is shown, never the program's normal output (which holds the token), and tokens, passwords, keys, certificates and the program's own arguments and environment values are replaced by `<hidden>`. The masking is a best effort over free text: look at it before pasting it into an issue. It is not written to logs, notifications, the MCP activity log, and not given to AI agents or extensions.

**A table says "No permission in…" or "You don't have permission to list…".**
Your account may read only some namespaces, or not that kind. Sextant shows what it can and names the namespaces it cannot read. Pick the namespaces you may read in the namespace selector, or ask the cluster administrator for access.

**"The cluster does not serve <kind>".**
The cluster does not have that API (an older cluster, or the CRD is not installed).

**A new CRD (Flux, Argo CD, an operator) does not appear.**
It should appear within a second or two without reconnecting. If it does not, **Reconnect** the cluster.

**The cluster is reachable only through a proxy.**
Put the proxy in the kubeconfig's cluster entry, as for kubectl:

```yaml
clusters:
  - name: prod
    cluster:
      server: https://10.0.0.1:6443
      proxy-url: socks5://127.0.0.1:1080   # or http://proxy.corp:3128, https://proxy.corp:3129
```

`http://` and `https://` proxies (with `user:password@` in the URL if they need a login) and `socks5://` proxies work. With `socks5://` the proxy resolves the cluster's host name, as `socks5h://` does in kubectl — write `socks5://`: Sextant does not accept the `socks5h://` spelling. A cluster entry without `proxy-url` uses the `HTTPS_PROXY` (or `https_proxy`) environment variable Sextant was started with; `NO_PROXY` is not used. An SSH tunnel opened with `ssh -D 1080 bastion` is a SOCKS5 proxy on `127.0.0.1:1080`. The proxy is used for everything of that cluster: tables, logs, shells and port forwards.

**Everything is slow, or the first load takes long.**
On a big cluster (hundreds of CRDs, thousands of pods) the first discovery takes time; the built-in kinds open without waiting for it. A line "The cluster is slow to respond" with a seconds counter means the API server is answering slowly. Sextant retries `429`, `503` and `504` answers a few times by itself. Narrowing the namespace selector makes tables lighter, and label or field terms in the search box (`app=web`, `status.phase=Pending`) are applied by the API server. A table keeps at most 20 000 objects and asks before listing more than 10 000 in all namespaces; see [[Large clusters|Large-clusters]].

## Cloud clusters

**"aws is not installed" (or `gcloud`, `az`, `yc`) in the From cloud tab.**
Sextant looks for the tool in the `PATH` of the program itself, which for a program started from a launcher or the Dock can be shorter than your terminal's. Install the tool (**Installation guide** links to the vendor's page) or start Sextant from a terminal. A tool installed while Sextant is running is found the next time you open the tab or press **Find clusters**.

**"… is not signed in, or the sign-in expired", with a command.**
Sextant does not sign in for you. Run the command shown (**Copy command**, or **Open terminal**, which opens a local terminal tab in the dock with the command typed and waits for you to press Enter): `aws sso login --profile <profile>` (`aws configure --profile <profile>` for a profile with access keys), `gcloud auth login`, `az login` or `yc init --profile <profile>`. Then press **Find clusters** again. The same command and buttons appear under "Cannot connect to <name>" when an already added cloud cluster fails with "The cluster did not accept the credentials (401)" or "The authentication plugin from the kubeconfig is missing or failed" because its sign-in expired; after signing in, press **Reconnect**. An SSO session usually lasts a few hours, so expect this after a night.

**"The sign-in plugin for gcloud is not installed" (or for `az`).**
GKE needs `gke-gcloud-auth-plugin` and AKS needs `kubelogin`; the tab shows the command to install them (`gcloud components install gke-gcloud-auth-plugin`, `az aks install-cli`). You can add the clusters without the plugin, but connecting fails with "The authentication plugin from the kubeconfig is missing or failed" until it is installed and is in the `PATH` Sextant sees.

**An EKS search finds nothing.**
EKS clusters are searched per region. Tick the regions the clusters live in (only the profile's own region is preselected), and check that the profile may call `eks:ListClusters` and `eks:DescribeCluster`.

**An AKS cluster is found but will not connect.**
Sextant signs in to AKS with the token of `az login`, which works only for clusters with Microsoft Entra ID integration. Also make sure the account you are signed in with has access to the cluster (an Azure Kubernetes Service RBAC role, or a Kubernetes role binding for your Entra ID user or group).

**A Yandex Cloud cluster is listed but cannot be ticked.**
It has no API address of the kind chosen in **API address**, or `yc` gave no certificate for it. A cluster with only an internal address needs **Internal (VPN or private network)**, and this computer must be able to reach that network. Sextant never switches to the other address by itself.

**Yandex Cloud says it may not list clouds or folders.**
The profile's account has no permission to list them. That is not an expired login. Type the folder's ID into **Folder ID**, and the clusters of that folder are searched with the same profile.

**A Yandex Cloud cluster connects with the wrong account.**
Each added cluster signs in with the profile chosen when it was added, never with `yc`'s active profile or with `YC_IAM_TOKEN`. To use another profile, choose it in the From cloud tab and add the cluster again; its entry is replaced.

**The cloud tool says something else.**
Other errors of the tools are shown as they are ("`aws` failed", with the tool's own words). A tool that does not answer within 60 seconds is stopped; check your network and try again.

## Metrics

**CPU and memory show `n/a`, or "Metrics are unavailable".**
There is no source. Current values come from **metrics-server** (install it in the cluster) or from **Prometheus** or **VictoriaMetrics**. Open the cluster's settings → **Metrics** to see what Sextant found, and set the address by hand (with a preset for Prometheus, VictoriaMetrics single-node or cluster) if yours is not found automatically, for example behind vmauth or under other names.

**There are no charts.**
The last-hour charts need Prometheus or VictoriaMetrics. If it is in the cluster, Sextant looks for it automatically (see [VictoriaMetrics](Settings#victoriametrics)); otherwise set **Manual address** in the cluster's **Metrics** settings.

**The Requests section or the Traffic map says "Prometheus has no request metrics" (or "no metrics that name both ends of a call").**
Prometheus is there, but none of Istio, Linkerd, ingress-nginx, Grafana Beyla or Cilium Hubble reports to it — or not under the metric names Sextant looks for. Check that your Prometheus scrapes the mesh proxies, the ingress controller or Beyla; for Hubble, that its HTTP metrics are on with a `labelsContext` naming the source and destination workloads; for the graph from Beyla, that its service graph metrics are on. Sextant looks the sources up again after 5 minutes or on reconnecting. See [Sources and what they need](Request-metrics-and-traffic#sources-and-what-they-need).

**"Prometheus has metrics of …, but none for these pods."**
The source works, but not for this workload: it is not in the mesh, no request came through the ingress, or the scrape renamed the `pod` or `namespace` label. See [[Request metrics and traffic|Request-metrics-and-traffic]].

**"The query for … was too long for a proxy in front of Prometheus."**
A proxy between Sextant and Prometheus answered 414 (URI too long) or 431. Sextant keeps its queries under 6 KiB of URL, but some proxies allow less. Raise the proxy's URL or header limit, or set Prometheus by its `http://` / `https://` URL in the cluster's **Metrics** settings: Sextant then sends a too-long query again as a POST. Through the API server's service proxy it cannot, since a POST there needs the `create` verb on `services/proxy`.

## Alerts and Loki

See [[Alerts, logs and dashboards|Alerts-logs-and-dashboards]] for how each source is found.

**The Alerts page says "No Alertmanager was found: silenced and inhibited alerts are not shown".**
Sextant looked for the Services the kube-prometheus-stack, kube-prometheus, `alertmanager` and VictoriaMetrics charts create, in the namespaces it searches for Prometheus, and none answered through the API server. Firing alerts from Prometheus are still shown, but not silenced or inhibited ones, nor silences. If Alertmanager has another name or namespace, or runs under a route prefix, open the cluster's settings → **Metrics** → **Alerts**, choose **Service address** and enter `namespace/service:port` and the path prefix. If it is only reachable by URL, Sextant cannot read it.

**The Alerts page says "No Prometheus-compatible source was found: pending alerts are not shown".**
Pending alerts come only from Prometheus (or vmalert). Fix the source in the cluster's **Metrics** settings; see the Metrics problems above.

**"VictoriaMetrics … gives alerts only through vmalert, and -vmalert.proxyURL is not set."**
VictoriaMetrics answers its alerts path only when it knows vmalert. Set `-vmalert.proxyURL` on vmselect or vmsingle (the VictoriaMetrics k8s stack chart does when vmalert is enabled), or read the alerts through Alertmanager.

**The Alertmanager's silences "could not be read" or an alert source "did not answer".**
The message names the address and the API server's answer. A 403 means you lack `get` on `services/proxy` for that Service; a refused connection means nothing listens on the port or the Service has no endpoints; "not Alertmanager" means the Service or its path prefix is wrong. A manual address is checked as you save it: a namespace, Service or port that is not valid, or a path prefix with `..`, `?` or `#`, is refused before anything is requested.

**An alert is on the page but on no object.**
Its labels name nothing Sextant maps (for example `kubernetes_pod_name`), or name the exporter that was scraped rather than the object: see [Which object an alert belongs to](Alerts-logs-and-dashboards#which-object-an-alert-belongs-to).

**The logs say "Logs of pods that are gone can be read from Grafana Loki, but this cluster has none that Sextant could find".**
Sextant looks for the Loki charts' Services in the namespaces `loki`, `logging`, `monitoring`, `observability`, `grafana` and `loki-stack`, and for Services labelled `app.kubernetes.io/name=loki`. If yours is elsewhere, choose **Use this Service** under the cluster settings → **Metrics** → **Loki** and enter `namespace/name:port` (for example `loki/loki-gateway:80`).

**"The Loki Service named in the cluster settings did not answer as Loki through the API server."**
Below it Sextant shows what the API server said: no permission (`get` on `services/proxy`), nothing behind the port, or not Loki. Check the Service, the port (the gateway is on 80, the others on 3100) and the **Path prefix**, which is empty or starts with `/`.

**Loki answers "no org id", or the pod's lines are empty although Loki has logs.**
A multi-tenant Loki needs the **Tenant (X-Scope-OrgID)** in the same settings block. Several tenants are joined with `|`.

**"Loki answered, but its log streams have neither the labels namespace and pod nor k8s_namespace_name and k8s_pod_name".**
Sextant cannot tell which lines belong to a pod. Relabel the shipper (Promtail, Grafana Alloy or OpenTelemetry) to give the streams one of those two label sets.

**Loki is behind a login or an OAuth proxy.**
It cannot be read: Sextant sends no credentials of its own, only your Kubernetes credentials through the API server.

**An "Open in Grafana" link does nothing, or a link is missing.**
A link is not built when the template is empty, uses a variable that target does not have, or when a value of the object is not a plain Kubernetes name. Open the cluster's settings → **Dashboards and traces**; each field says what is wrong when you **Save**. A Grafana whose dashboards or data sources have other uids than the presets assume (`loki`, `tempo`) needs the template edited. Sextant does not check the address, so a wrong uid shows as an error page in Grafana.

## Helm

**"Helm is not installed".**
You can view releases without Helm, but installing, upgrading, rolling back and uninstalling need the `helm` program. Install it ([guide](https://helm.sh/docs/intro/install/)) and come back to the window, or choose the binary in **Settings → Helm**. If Sextant says the chosen file "is not a working helm binary", point it at the real `helm` executable.

**A release says "unreadable".**
The stored data of that revision cannot be decoded. Sextant shows the latest revision it can read.

## Shells, logs and port forwarding

**The shell says it failed.**
Sextant tries `bash` and then `sh` in the container. A minimal image (distroless, scratch) has neither; use a debug container or `kubectl debug`. For a shell on a node, see the next point.

**The node shell does not start.**
The message under the tab says why:

| Message | What it means and what to do |
|---|---|
| You need permission to create privileged pods in kube-system | Your account may not create pods there. Ask the administrator, or use a kubeconfig that may. |
| Pod Security admission does not allow privileged pods in kube-system | The `kube-system` namespace enforces the `baseline` or `restricted` Pod Security level, and a node shell is a privileged pod. The administrator has to allow it (label the namespace with `pod-security.kubernetes.io/enforce=privileged`, or use an exemption); Sextant does not change the cluster for you. |
| The node shell pod could not start / did not start on node … in 60 seconds: <reason> | The reason comes from the pod's events. Typical ones: the image cannot be pulled (a registry that is not reachable from the node, or a wrong name in **Settings → Terminal → Node shell image**), no room on the node, or the image has no `nsenter`. Sextant deletes the pod. |

Admission policies of your own (Kyverno, Gatekeeper) may also refuse a privileged pod; their message is shown. If the cluster has no access to Docker Hub, set the node shell image to one in your registry (see [[Settings]]).

**A node shell pod is left in `kube-system`.**
Sextant deletes it when the tab, the cluster or the application closes, and cleans up leftovers (yours from earlier runs, and anyone's older than 8 hours) when a cluster connects. If one stays, look for pods with `sextant.dev/node-shell=true`: `kubectl -n kube-system get pods -l sextant.dev/node-shell=true`. They end by themselves after 8 hours and are safe to delete.

**The local terminal uses the wrong cluster.**
The shell's startup files may export their own `KUBECONFIG`, which wins. Run `kubectl config current-context` before changing anything.

**"Local port … is already in use".**
Choose **Use a free port** in the port-forward dialog.

**Logs stop.**
A stream ends when the container ends. Press **Reconnect** in the log tab, or tick **Previous container** to see the log before a restart.

**A merged logs tab says containers wait.** At most 20 log streams run at once in one tab. Untick pods or containers in the tab's list to choose which ones are read.

**A debug container does not start.** "You need permission to update pods/ephemeralcontainers…": ask for that permission, or choose **A copy of the pod** (it needs permission to create pods). "This cluster does not support ephemeral containers": Kubernetes 1.25 or newer is needed; use a copy. "Pod Security admission refused the debug container": the namespace's Pod Security level does not admit it. An image that cannot be pulled (a registry the nodes cannot reach) shows the reason from the pod; choose an image from your own registry. A container that is still not running after 2 minutes is reported as a timeout.

**A pod named `…-debug-…` is left in a namespace.** It is a debug copy left by a Sextant that crashed or could not reach the cluster when the tab closed. It ends by itself within 8 hours, and the next debug copy you start in that namespace deletes it. List them with `kubectl get pods -A -l sextant.dev/debug-copy=true`; they are safe to delete.

**Files says the container has no tar.** Sextant copies files with `tar` in the container, like `kubectl cp`. Distroless images have none: start a [debug copy](Using-Sextant#debug-containers) or use an image that has `tar`.

**A download stopped, and there is a `.sextant-download-….part` file.** Normally a cancelled or failed download removes it; one can stay only if Sextant was killed during the download. It is safe to delete.

## Updates and installers

**macOS says the app "is damaged".** Run `xattr -dr com.apple.quarantine /Applications/Sextant.app`. See [[Installation]].

**Windows shows "Windows protected your PC".** Choose **More info → Run anyway**. See [[Installation]].

**"Updates are turned off in this build".** A build without the project's update key does not update itself. Download new versions from the [releases page](https://github.com/FriendsOfKubernetes/sextant/releases).

**An update cannot be installed.** A `.deb` is updated with your package manager; a copy that is not an installed package cannot replace itself. Sextant says which one applies. "Could not reach GitHub" is a network or proxy problem.

## The tray and the window

**"Closing the window keeps Sextant in the tray" is disabled and says no system tray was found.** Sextant could not create a tray icon, or on Linux no StatusNotifier/AppIndicator host is running. GNOME needs the "AppIndicator and KStatusNotifierItem Support" extension; Sextant also needs the `libayatana-appindicator` library (Debian and Ubuntu: `libayatana-appindicator3-1`). Until then closing the window quits Sextant, so nothing is hidden where you cannot bring it back. Reopen Settings after enabling the extension, and restart Sextant if it still says so. See [Settings](Settings#the-tray-icon-and-closing-the-window).

**On Linux the window opens empty, with "Failed to create GBM buffer" in the terminal.** WebKitGTK, which draws Sextant's window on Linux, needs GBM for its default renderer, and NVIDIA's proprietary driver has it only from version 495 on (older GPUs such as Kepler are limited to the 470 legacy driver). Since 0.24.1 Sextant notices such a driver and turns that renderer off by itself. With another driver that shows the same symptom, start Sextant as `WEBKIT_DISABLE_DMABUF_RENDERER=1 sextant`; a value you set yourself is always kept.

**The window is gone and I cannot find Sextant.** It is in the tray (the menu bar on macOS): use **Show Sextant** in the icon's menu, or click the Dock icon on macOS, or on Windows click the icon. **Quit Sextant** in the same menu really quits it. To stop it hiding, turn off **Settings → Window**.

## Notifications

**I get too many notifications, or do not want them.** Turn them off in **Settings → General → Notifications**: all of them, one kind of problem, one cluster, or **Mute for 1 hour**. See [[Problems and notifications|Problems-and-notifications]].

**No notifications appear.** Check that the switch in **Settings → General → Notifications** is on, that the category and the cluster are ticked and that nothing is muted; that the cluster is connected (only connected clusters are watched); and that the problem began after the cluster connected (problems already there are not told). Then check your system: notifications for Sextant allowed, do-not-disturb off, and on Linux a running notification service. The **Recent notifications** list on the Problems page shows what Sextant tried to show.

## Installing Flux or Argo CD

The install dialog's problems (the list of versions, a refused download, a failed object, controllers that are not ready, a partial install) are covered on [[Installing Flux and Argo CD|Installing-Flux-and-Argo-CD]]; the manual steps to remove them are there too.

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
