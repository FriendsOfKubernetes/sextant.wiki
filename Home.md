# Sextant

**Sextant** is a desktop application for managing Kubernetes clusters, an alternative to Lens. It reads your kubeconfig, shows the resources of every cluster in live tables, and lets you inspect, edit and operate them in one window. It runs on Linux, macOS and Windows, is written in Rust on [Tauri 2](https://tauri.app), and has no account, no server and no telemetry.

![Sextant: the overview of a kind cluster](images/overview.png)

## What it does

- **Clusters from your kubeconfig**: `KUBECONFIG`, `~/.kube/config`, files you add and kubeconfig text you paste; several clusters connected at once.
- **Image files**: browse the files of a container image straight from its registry, from a pod's container or a typed reference — no exec, no pull on a node, no local Docker; HTTPS only, credentials kept in the backend, every layer verified.
- **Kubeconfig management**: rename a context, set its default namespace, duplicate it for another namespace, delete it, or merge files — always previewed, with a backup and an atomic write, and only in files you allow (`~/.kube/config` is untouched until you do); a warning before a client certificate or token expires, and a check of every kubeconfig you add; **View kubeconfig…** shows a context with its credentials hidden and copies it, with the credentials only after a system dialog confirms.
- **Cloud clusters**: find your Amazon EKS, Google GKE and Azure AKS clusters through the `aws`, `gcloud` and `az` you already use, and add them in a few clicks.
- **Every resource in live tables**: workloads, config, network, storage, namespaces, events, access control, nodes and custom resources, kept up to date by watches — also on very large clusters: rows show while a long list loads, label and field filters run on the API server, and each table keeps at most 20 000 objects.
- **Accessible**: everything works from the keyboard and with screen readers, contrast is checked in both themes, motion follows your system, and the window zooms with Ctrl+= / Ctrl+-.
- **Details and YAML**: metadata, kind-specific fields, each container's liveness, readiness and startup probes in plain words, conditions, events, links between objects, a YAML editor with conflict detection.
- **A YAML editor that knows your cluster**: completion of fields and allowed values, unknown fields, wrong types and missing required fields underlined as you type, documentation on hover and **Explain** (F1), from the cluster's own schema — custom resources included.
- **Custom columns**: add a column from a label, an annotation or a field path such as `.spec.nodeName` to any table, sortable and searchable, for one cluster or all; saved views and exports carry them, and Secret values can never be one.
- **Saved views, favourites and workspaces**: save a table with its filters, label selector, sort and columns; pin objects and views; switch between groups of clusters; export and import them without credentials.
- **Command palette**: Ctrl+K (Cmd+K) to jump to any section, page, setting or cluster, find an object by name and run its actions.
- **Safe apply**: **Preview changes** shows what the API server would store before a save, an apply or a Helm upgrade — a server-side dry run with defaults, webhooks and validation, Secret values never shown — and production-named clusters ask for it every time.
- **Changes**: actions on the rows you select (delete one object at a time with a result for each, restart, logs), edit, create from multi-document YAML, delete, scale, restart (one object or several selected, ReplicaSets, Argo Rollouts and Pods too, one at a time with Stop), cordon, drain, trigger and suspend CronJobs; **Set image…** on workloads, CronJobs and Pods, with a check of the image name, an optional preview and a patch of the image fields only; a rollout history with a side-by-side diff of revisions and **Roll back** like `kubectl rollout undo`.
- **Logs, shells and port forwarding**: container logs with search, the logs of all pods of a workload or a selector merged in one tab, a shell in any container, a shell on a node, a local terminal already pointed at the cluster, port forwards you can open in the browser.
- **Terminal panes, snippets and broadcast**: split a terminal tab into up to 8 shells, type saved commands with the namespace, pod or cluster filled in and quoted for the shell, and send your input to several panes at once — only after you confirm.
- **Debugging and files**: a debug container (busybox, netshoot or your image) for pods without a shell, as an ephemeral container or in a copy of the pod that Sextant removes for you; download and upload files and folders like `kubectl cp`.
- **Problems and notifications**: one page with everything that is red in a cluster, and desktop notifications when something starts to fail, which you can turn off completely, per kind of problem, per cluster or for an hour.
- **Alerts, logs and dashboards**: the firing and pending alerts of Prometheus, VictoriaMetrics and Alertmanager on an Alerts page and on the objects they name, with silences read-only; the logs of pods that are gone, read from Grafana Loki; and links from an object to your Grafana dashboards and traces, built in the settings and opened in your browser — Sextant never requests them.
- **Metrics**: CPU and memory from metrics-server, last-hour charts from Prometheus or VictoriaMetrics, and charts from metrics-server while the details are open when there is no Prometheus; a node's Pods and Resources tabs.
- **Platforms**: OpenShift Routes, DeploymentConfigs, Builds and ImageStreams; OLM operators and their install plans; vcluster virtual clusters with **Connect**; k3s and RKE2 with their bundled components and helm-controller charts.
- **Request metrics**: a workload's request rate, error rate and latency (p50, p95, p99) over the last hour, and its CPU throttling with a hint when the CPU limit is the cause, from what Istio, Linkerd, ingress-nginx, Grafana Beyla or Cilium Hubble already report to Prometheus (and Caretta's TCP bytes in the traffic graph) — nothing installed.
- **Right-sizing**: requests and limits against a day or a week of real usage from Prometheus or VictoriaMetrics, with a suggested `resources:` block per container and the waste and risks (throttling, OOM kills, memory near the limit) of every namespace.
- **Storage**: how full each PersistentVolumeClaim is (space and inodes) with an optional "disk almost full" warning; VolumeSnapshots and Velero backups explained, and snapshots, restores to a new claim, namespace backups and restores created after a review, never overwriting anything.
- **Cost**: with OpenCost or Kubecost in the cluster, what each namespace, workload, Pod, node or label value costs, split by resource with the idle cost, a monthly estimate per workload and the savings of its right-sizing recommendation.
- **All clusters**: up to 10 clusters on one page with a health card each, pods, workloads and Warning events across them, and a search by name in all of them; nothing connects until you click.
- **Upgrade readiness**: before a Kubernetes upgrade, the deprecated and removed API versions still used by your objects, Helm releases, Argo CD and Flux, and the version skew to resolve.
- **Security posture**: workloads checked against the Pod Security Standards with the exact field and a fix to copy, what each namespace's Pod Security labels would reject, and Trivy Operator's vulnerability reports.
- **Best practices**: workloads checked for missing probes, `:latest` images, single replicas, missing or blocking PodDisruptionBudgets, all replicas on one node, missing requests or memory limits and oversized limits, each with the field and a fix to copy; checks whose input Sextant cannot read are skipped.
- **Traffic diagnosis**: why a Service, Ingress, Gateway API route, Traefik IngressRoute or Contour HTTPProxy gets no traffic, link by link — class and controller, certificate, backend Service, selector, Ready pods, ports, endpoints and network policies — from objects only, without sending traffic.
- **Resource map and live traffic**: a **Related** tab on every object that says what would break if you deleted it and what uses it, a map of a namespace coloured by health, and a live graph of who calls whom with the rate, errors and latency of each call.
- **Change timeline**: what changed before it broke — every change of the objects Sextant watches, field by field, with the program that made it and the problems that began soon after, plus what the cluster keeps from before; Secret values never recorded, kept between restarts only if you choose.
- **Cleanup**: objects that look unused or left over, each with the reason and what deleting it would touch, deleted only after a confirmation and a fresh check of each object; when in doubt, nothing is offered, and ConfigMaps and Secrets only if you turn them on.
- **Autoscaling insights**: why an HPA did or did not scale, by the controller's own formula; why a Pending pod has no node; what KEDA, Karpenter and Cluster Autoscaler decided.
- **Compare and drift**: an object next to its twin in another cluster or namespace, its last-applied configuration or its Helm release's manifest, without the noise the server adds; two namespaces compared kind by kind; Secrets compared by hash inside Sextant, values shown only when you ask.
- **Network connectivity**: "can pod A reach pod B?" from NetworkPolicies and Cilium and Calico policies, with the deciding rule for each side; "Unknown" rather than a wrong "Allowed"; a coverage view of which pods no policy isolates, for ingress and egress.
- **RBAC, who can do what**: a subject's effective permissions as a matrix that names the binding behind every cell, "who can delete Secrets here", and "Can I" answered by the API server.
- **cert-manager and certificates**: Certificates, requests, issuers and ACME orders explained in plain words with the issuance chain, and the certificate inside any TLS Secret with its expiry, read without the private key ever leaving Sextant's backend.
- **Service mesh**: Istio and Linkerd objects explained in plain words, where a request goes through VirtualServices and DestinationRules, who may call a workload under its AuthorizationPolicies ("Cannot tell" rather than a wrong "Allowed"), its mTLS mode, whether a pod is in the mesh, and Istio configuration mistakes.
- **Gateway API**: Gateways, listeners and routes with their status explained in plain words, a topology per Gateway, the ReferenceGrant a cross-namespace reference needs, and a request check that shows where a request goes and why.
- **Argo Rollouts and Argo Workflows**: a Rollout's status, steps, weights, ReplicaSets and analysis runs, with **Promote**, **Promote fully**, **Abort**, **Retry**, **Pause** and **Resume** sent as the `kubectl argo rollouts` plugin sends them; a Workflow's tree of steps with the failed one, its message and its pod's logs, with **Suspend**, **Resume**, **Stop** and **Terminate**; cron workflows.
- **Ecosystem views**: Knative Serving, Crossplane (claim → composite → managed resources, paused state), Kyverno (policy results on every object), External Secrets (never the secret data), CloudNativePG (primary, replicas, backups, hibernation), Strimzi (with connector and task failures) and Prometheus Operator (what a monitor selects and which Prometheus picks it up), Knative Eventing (the event path), Traefik (references checked, since Traefik writes no status), Contour (includes tree, weights, TLS delegation), Sealed Secrets (the controller's verdict, never a value or the sealing certificate) Reflector (mirrors in step or stale, judged from annotations), the Vertical Pod Autoscaler (the recommendation against the requests, what a new pod would get, HPA conflicts, the VPA components) and Cluster API (clusters, control planes, machines and health checks in both status shapes, the chain, a workload cluster opened only on your click), each explained from the operator's own status, with problem categories.
- **GPU and AI-ML**: Dynamic Resource Allocation (claims, devices, why a pod waits for one; CEL is never evaluated), the NVIDIA GPU Operator (components, MIG, GPU nodes), Kueue (quota against usage, why a Workload waits, a Queue section on jobs), JobSet, KubeRay (clusters, jobs and services, logs, secrets masked) and KServe (components, canary, which runtime was chosen and why, URIs shown without credentials), each explained from the operator's own status, with problem categories.
- **Helm, Flux and Argo CD**: releases, charts and values, any two revisions of a release compared, and newer versions of each release's chart from your repositories; Flux sources, Kustomizations and HelmReleases; Argo CD applications with sync and diff. Missing Flux or Argo CD can be installed from their official manifests, with a preview and a confirmation.
- **An MCP server for AI agents**: let Claude Code, Claude Desktop or Cursor look at your clusters, with rules you set per cluster, confirmations in the window and an activity log; read-only diagnostic tools give agents the window's own answers (problems, traffic diagnosis, connectivity, permissions, recent changes, autoscaling), only from what the agent may read.
- **A tray icon**: keep Sextant running in the tray when you close the window (an option), and an **About Sextant** window with the version and a button that copies version info for bug reports.
- **In your language**: English, Russian, Ukrainian, German, French, Spanish, Portuguese (Brazil), Italian, Polish, Turkish, Chinese (Simplified and Traditional), Japanese and Korean, following your system by default; Kubernetes terms stay in English.
- **Extensions**: add your own pages, details sections, actions, table columns and dock buttons, for your custom resources and processes; each extension runs isolated and reaches a cluster only with the permissions you agree to.

## Pages

| Page | What is in it |
|---|---|
| [Installation](Installation) | Installers for Linux (x86_64 and arm64: AppImage, deb, rpm), macOS and Windows, package managers (coming soon), unsigned installers, optional tools, which installs update themselves |
| [Getting started](Getting-started) | Where Sextant finds clusters, adding a kubeconfig (and the check before adding) or cloud clusters (EKS, GKE, AKS), connecting, the layout |
| [Views and workspaces](Views-and-workspaces) | Saved views, favourites (pins), workspaces, export and import, **what is never exported** |
| [Custom columns](Custom-columns) | Columns from labels, annotations and field paths: adding and removing them, the path syntax, saved views and export, Secrets, limits |
| [Kubeconfig management](Kubeconfig-management) | **How Sextant writes your kubeconfig safely**, Allow Sextant to edit, viewing and copying a context's kubeconfig, renaming, namespaces, duplicating and deleting contexts, merging files, credential expiry, the check when adding |
| [Using Sextant](Using-Sextant) | Tables, the command palette, details (header icons, the Actions menu), editing, Copy namespace/name, Set image, the change preview, rollout history and rollback, container probes, logs (also of several pods), shells (containers and nodes), debug containers, copying files, port forwarding, metrics, right-sizing, related objects and the map, cert-manager, permissions, Helm (revision compare, newer charts), Flux, Argo CD |
| [YAML editor](YAML-editor) | Completion, problems, hover and Explain from the cluster's schema; where the schema comes from; without a schema |
| [Terminal](Terminal) | Split panes, keyboard, snippets and their placeholders and quoting, **broadcast input and its safeguards** |
| [Storage](Storage) | Volume usage and where it comes from, Disk almost full, volume snapshots, Velero backups and restores, **how the actions create objects** |
| [Cost](Cost) | Costs from OpenCost or Kubecost: what you need, the Cost page, a workload's estimate and savings, how Sextant reaches the cost service, limits |
| [Image files](Image-files) | Browsing the files of an image from its registry: opening from a pod or a reference, credentials and the Docker opt-in, HTTPS only and refused addresses, limits, cache, text view and download |
| [Set image](Set-image) | Changing container images: the image check, the preview, what is sent, conflicts, owned and static Pods |
| [Safe apply (Preview changes)](Safe-apply) | The server-side dry run before saving, applying YAML and Helm upgrades or installs, the per-cluster setting, Secrets, agent dry runs |
| [All clusters](All-clusters) | The overview of several clusters: choosing and connecting them, health cards, tables across clusters, find by name |
| [Upgrade readiness](Upgrade-readiness) | Deprecated and removed API versions in use, where they come from, served deprecated versions, version skew, the deprecation table |
| [Security posture](Security-posture) | Pod Security Standards findings and fixes, namespace labels, "added at admission", Trivy Operator reports, the Security problem category |
| [Best practices](Best-practices) | The checks, findings and fixes, the details section, settings, the Best practices problem category |
| [Right-sizing](Right-sizing) | Requests and limits against real usage, how recommendations and findings are made, the cluster's own VPA beside them |
| [Resource map](Resource-map) | The Related tab, what a deletion would break, the Map page and its Traffic mode |
| [Request metrics and traffic](Request-metrics-and-traffic) | The Requests section, CPU throttling, the traffic graph, **which metrics each source needs**, limits, what is never installed or sent |
| [Change timeline](Change-timeline) | What changed, when and by which program; history before Sextant; problems after a change; keeping the timeline between restarts |
| [Cleanup](Cleanup) | Unused and left-over objects, **what is never offered for deletion and why**, the safe bulk deletion, its settings |
| [Autoscaling](Autoscaling) | The HPA scaling decision, why a Pod is not scheduled, Karpenter, Cluster Autoscaler, KEDA |
| [Traffic diagnosis](Traffic-diagnosis) | Why a Service, Ingress or route gets no traffic: the path link by link, statuses, Ingress controllers, network policies, limits |
| [Connectivity](Connectivity) | Can pod A reach pod B: the check, Allowed / Denied / Unknown, the policy map, coverage of pods no policy isolates, Cilium and Calico, what counts as unknown |
| [RBAC: who can do what](RBAC) | Effective permissions of a subject, who can do an action, Can I, the RBAC rules as Sextant reads them |
| [cert-manager and certificates](cert-manager-and-certificates) | The cert-manager section, the issuance chain, the certificate in TLS Secrets, the TLS certificates page, the expiry warning |
| [Problems and notifications](Problems-and-notifications) | The Problems page, what counts as a problem, desktop notifications and **how to turn them off** |
| [Alerts, logs and dashboards](Alerts-logs-and-dashboards) | Alerts from Prometheus, vmalert and Alertmanager, the Alerts page, how labels map to objects, the opt-in problem category; Loki logs of gone pods; Grafana and trace links, presets and variables; limits |
| [Service mesh](Service-mesh) | Istio and Linkerd sections, request routing, who may call a workload, mTLS, mesh membership, mesh problems, assumptions |
| [Compare and drift](Compare) | Compare with…, what is left out, ignored paths, drift from last-applied and Helm, Secrets by hash, comparing namespaces |
| [Argo Rollouts and Argo Workflows](Argo-Rollouts-and-Workflows) | Rollout status, steps and weights, promote, abort, retry, pause, resume and restart **and exactly what they send**, workflow suspend, resume, stop and terminate, analysis runs, the workflow step tree and step logs, cron workflows, problems |
| [Ecosystem views](Ecosystem-views) | Knative Serving and Eventing, Crossplane, Kyverno, External Secrets, CloudNativePG, Strimzi, Prometheus Operator, Traefik, Contour, Sealed Secrets, Reflector, the Vertical Pod Autoscaler and Cluster API: what each section shows, their problem categories (five of them opt-in), what Sextant does not do |
| [GPU and AI-ML](GPU-and-AI-ML) | Dynamic Resource Allocation, the NVIDIA GPU Operator, Kueue, JobSet, KubeRay and KServe: what each section shows, why a claim, Workload or model waits, what is masked, their problem categories (**Kueue Workloads** opt-in), what Sextant does not do |
| [Gateway API](Gateway-API) | Gateways, routes and policies, explained problems, topology, the request check and the hostname map |
| [Installing Flux and Argo CD](Installing-Flux-and-Argo-CD) | Installing them into a cluster from the app: sources and checks, rights, the preview, progress, partial installs, removing them by hand |
| [MCP server](MCP-server) | Connecting AI agents: setup, per-cluster permissions, confirmations, the tool list, dry runs, the read-only diagnostic tools, security |
| [Extensions](Extensions) | Installing extensions from a file, a GitHub release or a folder; permissions and consent, confirmations, the activity log, security |
| [Writing extensions](Writing-extensions) | For authors: the SDK and template, the manifest, contributions, the API, packaging and publishing, two examples |
| [Large clusters](Large-clusters) | How Sextant stays responsive with tens of thousands of objects: lists in parts, limits, server-side filters, measurements |
| [Accessibility](Accessibility) | Keyboard shortcuts, tables, dialogs, the dock and the terminal (Ctrl+Shift+E), screen readers, contrast, reduced motion, zoom |
| [Settings](Settings) | Application settings (including language and notifications), the timeline and Cleanup page settings, the tray icon, About Sextant, cluster settings (in tabs), where the files live |
| [Troubleshooting](Troubleshooting) | Common problems and what to do about them |
| [Building from source](Building-from-source) | Requirements and commands to build and run Sextant |
| [Development](Development) | Repository layout, translations in code, checks, the test cluster, end-to-end tests, releases |
| [Translating](Translating) | The interface languages, where the texts are, and how to correct a translation |

## Links

- Source code and issues: <https://github.com/FriendsOfKubernetes/sextant>
- Latest release: <https://github.com/FriendsOfKubernetes/sextant/releases/latest>
- Plans: [milestones](https://github.com/FriendsOfKubernetes/sextant/milestones)
- License: MIT or Apache-2.0, at your option
