# Using Sextant

Contents: [Resource tables](#resource-tables) · [Details](#details) · [Changing things](#changing-things) · [Logs](#logs) · [Shells and the terminal](#shells-and-the-terminal) · [Shell on a node](#shell-on-a-node) · [Port forwarding](#port-forwarding) · [Metrics](#metrics) · [Events](#events) · [Gateway API](#gateway-api) · [Helm](#helm) · [Flux](#flux) · [Argo CD](#argo-cd) · [Cluster icons and colors](#cluster-icons-and-colors) · [AI agents](#ai-agents)

## Resource tables

The **Sections** tree on the left has a section per group of kinds:

| Section | Contents |
|---|---|
| **Cluster** | The overview: nodes, pods and workloads by state, current CPU and memory, last-hour charts, warnings |
| **Nodes** | Nodes |
| **Workloads** | Pods, Deployments, Daemon Sets, Stateful Sets, Replica Sets, Jobs, Cron Jobs |
| **Config** | Config Maps, Secrets, Resource Quotas, Limit Ranges, HPA, Pod Disruption Budgets, Priority Classes |
| **Network** | Services, Endpoints, Ingresses, Ingress Classes, Network Policies, **Port Forwarding** |
| **Gateway API** | Gateway Classes, Gateways, HTTP, GRPC, TLS, TCP and UDP Routes, Reference Grants, Backend TLS Policies, Policies, **Request check**; shown only when the cluster serves the Gateway API (see [[Gateway API|Gateway-API]]) |
| **Storage** | Persistent Volume Claims, Persistent Volumes, Storage Classes |
| **Namespaces** | Namespaces |
| **Events** | Events of the selected namespaces |
| **Helm** | Charts and Releases |
| **Access Control** | Service Accounts, Roles, Cluster Roles, Role Bindings, Cluster Role Bindings |
| **Flux**, **Argo CD** | Their kinds, shown only when the tool is installed in the cluster (Sextant can install a missing one: see [[Installing Flux and Argo CD|Installing-Flux-and-Argo-CD]]) |
| **Custom Resources** | Every CRD of the cluster, with its resources |

Tables update live through Kubernetes watches, so a pod that restarts or a deployment that rolls out changes in front of you, and they stay smooth with thousands of rows. Sextant handles clusters where you can list only some namespaces: it shows what you may see and says where permission is missing.

- **Namespaces:** the selector at the top right filters by one or several namespaces ("All namespaces" by default).
- **Search:** type a name, a namespace, or a label such as `app=web`.
- **Sort:** click a column header.
- **Columns** come from the kind; for custom resources they come from the CRD's `additionalPrinterColumns`. CPU and memory columns appear in the pod and node tables when metrics are available (see [Metrics](#metrics)).
- **Row actions:** the **⋮** button on a row opens the actions for that kind. Tick rows to act on several at once (for example delete).

Custom resources, including ones installed after you connected (Flux, Argo CD, any operator), show up without reconnecting.

## Details

Click an object to open the details panel on the right: metadata (labels, annotations, owners), fields specific to the kind (a pod's containers, a service's ports, a node's capacity, an ingress's rules...), conditions, events and the YAML. References are links: from a pod to its owner, node, service account and volumes, and from a node, a service or a volume back. Pods with several containers show one container at a time, init containers first and marked, and their requests and limits next to current usage.

At the top of the panel are the actions for the object: **Logs**, **Shell** (on a pod, or on a node: see [Shell on a node](#shell-on-a-node)), **Port forward…**, **Edit**, **Delete** and whatever else applies (Scale, Restart, Cordon, Drain, Trigger, Suspend).

**Secrets** show their keys but not their values. A value is read from the cluster only when you press **Show** next to a key, and hidden again with **Hide**. The same applies to the YAML view of a Secret. Sextant does not keep Secret values in the table or in the watch.

## Changing things

| Action | Where | Notes |
|---|---|---|
| **Edit** | Details panel, row menu | Opens the object's YAML in a dock tab. **Save** checks for conflicts: if someone changed the object after you opened it, nothing is saved and you can **Reload** to get the current version. |
| **Create resource** | **+** in the dock's bar | Paste or type YAML; several objects can be separated by `---`. **Apply** uses server-side apply and lists what was applied. |
| **Delete** | Details panel, row menu, several rows | Asks for confirmation and names what will be deleted. |
| **Scale** | Deployments, Stateful Sets, Replica Sets | Sets the replica count. |
| **Restart** | Deployments, Stateful Sets, Daemon Sets | Rollout restart. |
| **Cordon / Uncordon** | Nodes | Marks the node unschedulable, or schedulable again. |
| **Drain** | Nodes | Shows a preview first: pods to evict, pods without a controller, pods with `emptyDir` data and DaemonSet pods that stay. Pods without a controller and with `emptyDir` data are touched only if you tick **force** and **delete emptyDir data**. Behaves like `kubectl drain`. |
| **Trigger now**, **Suspend / Resume** | Cron Jobs | Starts a Job from the CronJob's template; pauses or resumes the schedule. |

Changes made through Sextant are marked with the field manager `sextant`.

## Logs

Press **Logs** on a pod (or on a workload, then choose a pod) to open a tab in the dock. The toolbar has the container choice (init containers are marked), **Follow**, **Timestamps**, **Previous container** (the log of the container before its last restart), **Wrap lines**, **Save** to a file and **Reconnect**. The search box highlights matches and jumps between them. Streaming starts immediately; Sextant keeps the newest 100,000 lines in a tab and tells you if older ones were dropped.

## Shells and the terminal

- **Shell** on a pod opens an interactive terminal in a container (you choose the container if there are several). Sextant tries `bash` and falls back to `sh`.
- **Terminal** in the dock's bar opens a **local terminal** on your computer: your `$SHELL` on Linux and macOS, PowerShell on Windows. `kubectl` in it already points at the selected cluster, because Sextant gives the shell a private single-context kubeconfig. If your shell profile exports its own `KUBECONFIG`, it can win; check with `kubectl config current-context` before changing anything.

Terminal tabs end when you disconnect the cluster or close the window.

### Shell on a node

**Shell** on a node (in the details of a node, or in the **⋮** menu of its row in the **Nodes** table) opens a shell on the node itself, as Lens does. It works by running a temporary privileged pod on that node, so Sextant asks first: "Sextant will create a privileged pod on node <name> in kube-system. It is deleted when you close the shell." Press **Open** to go on. The shell opens in a dock tab titled "Node: <name>"; its shell is the node's `bash`, or `sh` if the node has no `bash`. **Reconnect** in that tab asks again and makes a new pod.

What Sextant creates in the cluster:

- one pod named `sextant-node-shell-<node>-<random>` in the **`kube-system`** namespace, pinned to the node (`nodeName`), tolerating every taint, with `hostPID`, `hostNetwork` and a **privileged** container. Its first process enters the node's namespaces (`nsenter -t 1 …`), and the shell you get joins them, so you see the node's processes, network and file system. It does not mount a service account token.
- the labels `app.kubernetes.io/managed-by=sextant` and `sextant.dev/node-shell=true`, plus `sextant.dev/session` (one value per run of Sextant) and `sextant.dev/owner` (a hash of your OS user name and the computer's name, so the names themselves never reach the cluster).
- an `activeDeadlineSeconds` of 8 hours, so the cluster ends the pod by itself even if Sextant cannot.

**Permissions.** You need to be allowed to create pods in `kube-system`, and the namespace must admit privileged pods: a cluster whose Pod Security admission enforces `baseline` or `restricted` there refuses them (see [[Troubleshooting]]). The pod uses the image set in **Settings → Terminal → Node shell image** (default `busybox:stable`; it must contain `nsenter`).

**When the pod goes away.** Sextant deletes it when you close the tab, disconnect the cluster or quit Sextant (quitting waits a few seconds for the deletions to be answered). A shell closed while its pod is still starting leaves nothing behind either. As a safety net, whenever you connect a cluster Sextant deletes node shell pods of your user left over from earlier runs (for example after a crash), and anyone's node shell pods older than 8 hours; a colleague's live shell is never touched. Only pods in `kube-system` carrying both Sextant labels are ever deleted.

If the pod does not become `Running` within 60 seconds (the image cannot be pulled, the node is full), Sextant deletes it and shows the reason from the pod's events.

**AI agents never get a node shell.** The MCP server cannot open one, and it refuses to run commands in a node shell pod whatever the cluster's access rules say. See [[MCP server|MCP-server]].

## Port forwarding

**Port forward…** on a pod or service opens a dialog: choose the port to forward and a local port (a random free one, or a specific one). Active forwards are listed on the **Port Forwarding** page (under **Network**) with **Open in browser** and **Stop**, and in the details of the object. Forwards listen only on `127.0.0.1`, and they stop when you disconnect the cluster or quit Sextant. If the local port is taken, Sextant says so and offers a free one.

## Metrics

- **Current CPU and memory** come from metrics-server, or from Prometheus when metrics-server is not there, and show in the pod and node tables and in details, next to requests and limits.
- **Last-hour charts** (CPU, memory, pods, disk) in the cluster overview and in details come from Prometheus.

Sextant finds Prometheus in the cluster automatically. If yours is somewhere else, or you want a particular source for the current values, set it in the cluster's settings (see [[Settings]]). Without any source, metrics columns show `n/a` and a hint to open the cluster settings.

## Events

The **Events** page lists events of the selected namespaces with type, reason, message, involved object, source, count and last-seen time, and has a search box. Each object's details panel also shows its own events.

## Gateway API

When the cluster serves the Gateway API, a **Gateway API** section lists Gateway classes, Gateways, routes, ReferenceGrants and policies, with a problem counter and an **Only problems** filter. Details explain broken listeners and routes in plain words and offer the ReferenceGrant a cross-namespace reference needs; a Gateway has a **Topology** tab; **Request check** shows where a request would go and why. Services, TLS Secrets and policy targets show the Gateways and routes that use them. See [[Gateway API|Gateway-API]].

## Helm

Sextant reads Helm releases straight from the cluster, so you can look at them without Helm installed. Changing them uses the `helm` program (see [[Installation]] and **Settings → Helm**).

- **Releases** (under **Helm**): name, namespace, chart, version, app version, status, updated. Open a release to see its **Values**, **Manifest**, **Notes** and **History**. Values and manifest are hidden until you press the eye button, because they may contain secrets.
- **Edit values** upgrades the release with new values; **Roll back** returns to an earlier revision; **Uninstall** removes the release and everything it created. Uninstall asks you to type the release name.
- **Charts** (under **Helm**): add chart repositories (with an optional user name and password), update them, search charts, read a chart's default values and **Install** it into a namespace with your values.

## Flux

When Flux is installed, a **Flux** section lists its sources (Git, OCI and Helm repositories, Helm charts, buckets), Kustomizations, Helm Releases, image automation objects and notification objects, all through the Kubernetes API (no `flux` CLI needed). Details show readiness, the revision, the source, the objects a Kustomization applied, and who uses a source.

Actions: **Reconcile now**, **Reconcile with source** (reconciles the source first, then the object), **Suspend** and **Resume**.

Flux is not in the cluster? Right-click the cluster and choose **Install Flux…**: see [[Installing Flux and Argo CD|Installing-Flux-and-Argo-CD]].

## Argo CD

When Argo CD is installed, an **Argo CD** section lists Applications, ApplicationSets and AppProjects. An Application's details show sync status and health, source, destination, sync policy, the tree of its resources (managed objects and what they own, as links) and the sync history.

Actions: **Sync…** (revision, prune, dry run), **Refresh**, **Hard refresh**, **Terminate…** (stop a running sync), **Diff** and **Open Argo CD UI** (opens the Argo CD web interface in your browser through a port forward).

**Diff** shows, per resource, what Argo CD would apply next to what is in the cluster. It needs a session in Argo CD's API, which Sextant opens through a port forward to `argocd-server`. Sextant looks for credentials in this order: the login you saved, the `admin` password in `argocd-initial-admin-secret`, an API token in a Secret labelled `app.kubernetes.io/part-of=argocd` with a `token` key, and finally asks you for a user and password or an API token. **Remember on this computer** saves the login in your system keychain. Single sign-on through the browser is not supported. Argo CD passwords and tokens stay in Sextant's backend and are not logged; Secret values in the diff are hidden.

Argo CD is not in the cluster? Right-click the cluster and choose **Install Argo CD…**: see [[Installing Flux and Argo CD|Installing-Flux-and-Argo-CD]]; Sextant then signs in with the initial admin secret by itself.

## Cluster icons and colors

Each cluster has an icon and a color in the cluster rail. The default is a color with the initials of the cluster name. In the cluster's settings (right-click the cluster → **Settings**, or **Change icon…**) you can set a display name, a color label, one or two letters or an emoji, or a picture (PNG, JPEG, SVG or WebP, up to 5 MB). **Reset icon** returns to the initials. The button at the bottom of the rail widens it to show cluster names.

## AI agents

Sextant can serve your clusters to AI agents such as Claude Code, Claude Desktop and Cursor, with permissions you set per cluster. See [[MCP server|MCP-server]]. The server runs only while Sextant does; to keep it running with the window closed, turn on **Settings → Window → Closing the window keeps Sextant in the tray** (see [Settings](Settings#the-tray-icon-and-closing-the-window)).

Next: [[Settings]], [[Troubleshooting]].
