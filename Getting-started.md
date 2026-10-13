# Getting started

## Where clusters come from

Sextant reads the same kubeconfig as `kubectl`:

1. the files listed in the **`KUBECONFIG`** environment variable (every file, merged the way `kubectl` merges them: the first file that defines a name wins), or, if it is not set, **`~/.kube/config`**;
2. kubeconfig files you **add** from disk;
3. kubeconfig text you **paste**.

Every **context** is one entry in the cluster list on the left of the window ("the cluster rail"). Two contexts that point to the same server are two clusters. Sextant never changes your kubeconfig. Client certificates, tokens, basic authentication and exec plugins (cloud CLIs such as `aws`, `gke-gcloud-auth-plugin` or `kubelogin`) are supported.

If no kubeconfig is found, the welcome screen says "No clusters found" and lists the paths it checked.

> A program started from a desktop launcher or the Dock may not see the `KUBECONFIG` you set in your shell profile. If your clusters are missing, either start Sextant from a terminal or add the file with **Add cluster** below.

## Adding clusters

Press **+** (Add cluster) in the cluster rail, below your clusters:

- **Add kubeconfig file** opens a file chooser. Sextant remembers the path and reads the file every time; changes to the file are picked up when you press **Refresh kubeconfig** (the circular arrows below **+**).
- **Paste kubeconfig** takes the text of a kubeconfig. Sextant keeps a private copy in its data folder (see [[Settings]]).

To remove a source, open **Settings → Kubeconfig** and press **Remove** next to it. Removing a file only forgets it (the file stays on disk); removing a pasted source deletes the private copy. `KUBECONFIG` and `~/.kube/config` cannot be removed here.

If one file cannot be read or parsed, the clusters from the other files still work, and the problem is shown next to the source in the cluster rail and in Settings. Fix the file and press **Refresh kubeconfig**.

## Connecting

Click a cluster to open it; Sextant connects. The dot on its icon shows the state: disconnected, connecting, connected or connection failed. Several clusters can be connected at the same time.

Right-click a cluster (or use its menu) for **Open**, **Connect** / **Reconnect**, **Disconnect**, **Settings** and **Change icon…**. Disconnecting closes everything that cluster had open: watches, logs, shells and port forwards.

If the connection fails, the window says "Cannot connect to <name>" with the reason and a **Reconnect** button. A slow cluster shows how many seconds the attempt has taken. See [[Troubleshooting]] for common causes.

## The window

The layout will look familiar if you have used Lens.

| Area | What it is |
|---|---|
| **Cluster rail** (far left) | Your clusters, each with its own icon, color and state dot. The button at the bottom expands it to show names, and **Settings** is the gear at the bottom. |
| **Sections** (left) | The tree of kinds and pages of the selected cluster: Cluster, Nodes, Workloads, Config, Network, Storage, Namespaces, Events, Helm, Access Control, Flux, Argo CD and Custom Resources. Flux and Argo CD appear only in clusters where they are installed. |
| **Main view** | The table of the selected kind, or a page such as the cluster overview. |
| **Details panel** (right) | Opens when you click an object. |
| **Dock** (bottom) | Tabs for logs, shells, the local terminal and YAML editors. |

![Details panel and a log tab in the dock](images/pod-details-logs.png)

A freshly connected cluster opens the **Cluster overview**: nodes ready, pods and workloads by state, current CPU and memory use, last-hour charts and warnings. Sidebar and dock sizes can be dragged. In a narrow window (down to 360 px) the cluster rail and the sections move into a menu.

Next: [[Using Sextant|Using-Sextant]].
