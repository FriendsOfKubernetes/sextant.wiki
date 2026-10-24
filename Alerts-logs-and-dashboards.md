# Alerts, logs and dashboards

Three optional connections to the tools many clusters already run for observability:

- **Alerts**: the firing and pending alerts of Prometheus, VictoriaMetrics (vmalert) and Alertmanager, on an **Alerts** page and on the objects they name.
- **Loki**: the logs of pods that are gone, read from Grafana Loki, in the logs view and from a workload's details.
- **Dashboards and traces**: links from an object's details and from the traffic graph to your Grafana dashboards and to traces in Tempo or Jaeger.

Sextant reads alerts and logs only; it silences nothing, installs nothing and changes nothing in the cluster. Everything it reads goes through the Kubernetes API server's service proxy, with your own credentials. Dashboard and trace links are opened in your browser; Sextant never requests them. AI agents (MCP) and extensions get none of this.

Contents: [Alerts](#alerts) · [Logs of gone pods from Loki](#logs-of-gone-pods-from-loki) · [Dashboards and traces](#dashboards-and-traces) · [Limits](#limits)

## Alerts

### Where alerts come from

- **Prometheus** (or any Prometheus-compatible source: the one in the cluster's **Metrics** settings, found automatically or set by hand) gives the alerts of its rules, including **pending** ones, which Alertmanager does not know yet. Sextant asks it for `api/v1/alerts`.
- **Alertmanager** gives the alerts it received, with **silenced** and **inhibited** ones, and the silences.
- **VictoriaMetrics** answers the alerts path only through **vmalert**. When the source is VictoriaMetrics, Sextant asks `vmalert/api/v1/alerts`. Without `-vmalert.proxyURL` VictoriaMetrics refuses it, and the page says "VictoriaMetrics gives alerts only through vmalert" instead of showing an empty list. The VictoriaMetrics k8s stack chart sets the flag whenever its vmalert is enabled.

If both sources answer, an alert is shown once: a firing Prometheus alert is dropped when Alertmanager has an alert of the same name that carries all its labels (Alertmanager adds the external labels). Pending alerts always stay.

Either source may be missing. The page has a note for each source saying what it read or why it could not, and the page works with whichever answers.

### Finding Alertmanager

Sextant looks, like it does for Prometheus, in the namespaces `monitoring`, `prometheus`, `kube-prometheus-stack`, `lens-metrics`, `observability`, `victoria-metrics` and `vm` (the same ones as for Prometheus) for the Services the common installs create, and uses the first that answers as Alertmanager through the API server:

| Service | Installed by |
|---|---|
| `alertmanager-operated` (9093) | prometheus-operator, so kube-prometheus and kube-prometheus-stack |
| `alertmanager-main` (9093) | kube-prometheus |
| `<release>-…-alertmanager` (9093, else 80) | kube-prometheus-stack and the `alertmanager` and `prometheus` charts |
| `alertmanager` (9093) | the `alertmanager` chart |
| `vmalertmanager-<name>` (9093) | the VictoriaMetrics operator and its k8s stack chart |

Prometheus' Alertmanagers come before VictoriaMetrics'. The result, including "not found", is remembered for a few minutes per connection.

### Setting the address by hand

Open the cluster's settings → **Metrics** and find the **Alerts** block. **Alertmanager** is **Find automatically** (default), **Service address** or **Off**. For a manual address enter the Service as `namespace/service:port` and, if Alertmanager is served under a prefix, a **Path prefix** such as `/alertmanager`, then **Save**. There is no URL form: Alertmanager is reached only as a Service through the API server, so one that is only reachable by URL (outside the cluster, behind an authenticating proxy) is not supported.

The block also shows which sources were found. A manual address that does not answer says why (no permission on `services/proxy`, nothing behind the port, or not an Alertmanager); see [Troubleshooting](Troubleshooting#alerts-and-loki).

### The Alerts page

Open **Cluster → Alerts** (after Problems). The page shows the source notes, then the alerts grouped by severity (critical, error/high, warning/medium, info/low, others, no severity) and by name. Each row has its state (**Firing**, **Pending**, **Silenced**, **Inhibited**), the object it names, how long it has been active, the summary and description, its labels, and links. Filters narrow it by severity, namespace, state and text.

A second tab, **Silences**, lists the active and pending silences with their matchers, period, author and comment. **Silences are read-only**: create or expire them in Alertmanager. Expired silences are only counted.

Links come from the alert's annotations: `runbook_url`, `dashboard_url`, `grafana_url` and similar names whose value is an `http` or `https` address. They open in your system browser, with any user name, password, query and fragment left out. Every other text is shown as plain text, so a `javascript:` value is never a link. Other annotations show as text.

The page refreshes every minute while it, a details section or the Alerts problem category is open, pauses while the window is hidden and reads again when it comes back.

### Which object an alert belongs to

An alert is shown on the object its labels name. Sextant takes the first label it finds, in this order, as kube-state-metrics, the kubelet and the kube-prometheus rules set them:

1. `pod`, then `deployment`, `statefulset`, `daemonset`, `replicaset`, `job_name`, `cronjob`, `horizontalpodautoscaler`, `persistentvolumeclaim` (each with the alert's `namespace`), `persistentvolume`;
2. `node`, then `service`;
3. otherwise the alert's `namespace` alone names the Namespace.

Alerts whose labels name none of these appear on the page but on no object. A workload's details also list the alerts of its own pods.

**kube-prometheus-stack specifics.** Its rules scrape kube-state-metrics, node-exporter and the kubelet, and prometheus-operator adds the *scrape target's* `namespace`, `service`, `pod`, `container` and `endpoint` to those series. Reading them naively would put `KubeDeploymentReplicasMismatch` on the kube-state-metrics pod, or `NodeFilesystemSpaceFillingUp` on the node-exporter pod. Sextant therefore:

- ignores `pod` on an alert of node-exporter, and on a kube-state-metrics alert that names a workload, HPA, claim, volume or node, or whose `container` or pod name is the exporter's (a pod series with a `uid` is the exception);
- ignores `service` unless the alert has neither `pod` nor `instance` (`TargetDown`, aggregated by Service, keeps its Service);
- never takes node-exporter's `namespace` as the object; such an alert names its Node by `node` or by an `instance` without a port.

Alerts whose rules name objects differently (for example `kubernetes_pod_name` or `exported_namespace`) are shown on the page only.

### On the objects

An **Alerts** section appears in the details of Pods, Deployments, Stateful Sets, Daemon Sets, Replica Sets, Jobs, Cron Jobs, HPAs, Persistent Volume Claims, Persistent Volumes, Nodes, Services and Namespaces, with the count in its heading and **All alerts** to open the page. It is hidden while no source answers. No table column of alert counts exists, so an open Pods table never polls alerts by itself.

### Alerts as problems

The **Firing alerts** category is **off by default**. Turn it on with **Firing alerts (Prometheus and Alertmanager)** on the Problems page, or under **Notify about** in **Settings → General → Notifications**. Then every firing alert with severity `critical` or `warning` is a problem of its object (or its namespace) from the time it began. Pending, silenced and inhibited alerts never are, and only `critical` ones notify. See [[Problems and notifications|Problems-and-notifications]]. Agents get no alerts through the MCP diagnostic tools.

## Logs of gone pods from Loki

Once a pod is deleted, or its node rotated its log files, the kubelet has nothing to stream, and **Previous container** reaches back only one run. If your cluster ships logs to **Grafana Loki**, Sextant can read the older lines from it.

### Finding Loki

Sextant looks, in the namespaces `loki`, `logging`, `monitoring`, `observability`, `grafana` and `loki-stack`, and for Services labelled `app.kubernetes.io/name` `loki` or `loki-distributed`, for the Services the Loki Helm charts create: the gateway (port 80), the query frontend or the read Service (3100), or the single binary (3100); and `loki-stack`'s `<release>` Service. The best one that answers Loki's `buildinfo` (else `/ready`) through the API server is used. It is never installed and never reached by any other route.

To name it yourself, open the cluster's settings → **Metrics** and find the **Loki (logs of pods that are gone)** block: **Find automatically**, **Use this Service** or **Off**.

- **Service**: `namespace/name:port`, for example `loki/loki-gateway:80`.
- **Path prefix**: empty, or starting with `/`.
- **Tenant (X-Scope-OrgID)**: for a multi-tenant Loki, the tenant Sextant sends in the `X-Scope-OrgID` header: letters, digits and `! - _ . * ' ( )`, at most 150 characters; several tenants are joined with `|`. Without it a multi-tenant Loki answers "no org id", and Sextant says so.

The block says what was found and which labels its streams carry. If a manual address does not answer, it shows what the API server said.

### The labels Sextant understands

Loki's streams must say which pod a line belongs to. Sextant reads Loki's label list and accepts either of two schemes:

- `namespace`, `pod` and `container`: Promtail and Grafana Alloy with the usual Kubernetes relabelling;
- `k8s_namespace_name`, `k8s_pod_name` and `k8s_container_name`: OpenTelemetry resource attributes as Loki's OTLP ingestion indexes them.

Without namespace and pod labels nothing is read, and the window says so. Without a container label the lines of all containers of the pod are shown together, and the window says that too.

### In the logs view

In a pod's **Logs** tab, **Load older lines from Loki** reads a period: **Last hour**, **Last 6 hours**, **Last 24 hours** or **Custom** (at most 24 hours, not ending in the future). For a pod that is already gone the bar is open at once; otherwise it is behind the button.

- The lines end where the shown run began (the container's start, or the previous run's with **Previous container**), so they come before the live ones without overlap. With **Timestamps** on, a Loki line identical to one of the oldest live lines is dropped; without it, a line at the boundary may show twice.
- Loki's lines carry a **Loki** mark, are searched and saved with the others, and use the same timestamp format.
- **Stop** ends a read, **Remove the lines from Loki** takes them out again.

### Previous pods of a workload

In the details of a Deployment, Stateful Set, Daemon Set, Replica Set, Job or Cron Job, **Logs of previous pods (Loki)** has **Find pods in Loki**. It lists the pods the workload had in the period, found by the names its controller gives its pods (including the cut names of very long workload names); a name opens a tab with Loki's lines only, with no live stream.

Without Loki both places say what Sextant looked for and where to name the Service.

## Dashboards and traces

Links from the details of workloads, pods, nodes and namespaces and from the traffic graph's calls to your Grafana dashboards, and from workloads and pods to traces. **Sextant requests none of these addresses**: it builds the address when you click and hands it to your system browser. It checks no dashboard, asks no Grafana API and sends no credentials.

### Setting them up

Open the cluster's settings → **Dashboards and traces**.

1. **Grafana URL**: `https://grafana.example.com`, or with a sub-path `https://example.com/grafana`. https only; plain `http` is accepted only for `localhost`, `127.0.0.1` and `[::1]` (a port-forward to Grafana). No user name or password, no `?` or `#`.
2. **Dashboards**: one template for **Workloads**, **Pods**, **Nodes**, **Namespaces** and **Calls in the traffic graph**. Choose **Use a preset…** or write your own.
3. **Traces URL** (empty: the Grafana URL is used) and a **Trace search** template.
4. **Save**. **Remove links** clears them. Every field is checked on Save.

An empty template gives no link.

### Templates and variables

A template is a path under the base URL (`/d/<uid>?…`) or a full address on the same site; an address on another site is refused. A `{…}` is a variable and must be one this link has:

| Variable | Value |
|---|---|
| `{namespace}`, `{name}` | the object's |
| `{kind}` | its kind in lower case (`deployment`) |
| `{pod}`, `{container}`, `{node}` | for pods, nodes and the preset dashboards |
| `{service}` | the `app.kubernetes.io/name` or `app` label, else the name; for a call in the traffic graph, the destination's name |
| `{source}`, `{destination}` | the two ends of a call in the traffic graph |
| `{from}`, `{to}` | the hour before the click, in milliseconds |

Each target allows only the variables that make sense for it, and the dialog lists them. A literal brace is written `%7B` or `%7D`. Values are URL-encoded and must look like Kubernetes names; an object whose value does not (or lacks it) gets no link rather than a wrong one. Spaces, control characters and backslashes are refused, and the finished address must still be on the Grafana site and carry no credentials.

### Presets

- The **kube-prometheus-stack** dashboards "Kubernetes / Compute Resources" for Workload, Pod, Node (Pods) and Namespace (Pods). They use the dashboards' fixed uids, the same in every installation of the Kubernetes mixin, and its variables.
- **Pod logs in Grafana Explore** for a Loki data source.
- **Tempo in Grafana Explore** for traces.
- **Jaeger UI search**.

**The data source assumption.** The Loki and Tempo presets assume the data sources' uids are `loki` and `tempo`, which is what a provisioned Grafana often has but a click-made one does not. If yours differ, or your dashboards were imported under other uids, edit the template: the uid is in the URL of the data source's settings page. Sextant does not look it up, because that would mean sending requests to Grafana.

### Opening them

A **Dashboards and traces** section in the details of Deployments, Stateful Sets, Daemon Sets, Replica Sets, Jobs, Cron Jobs, Pods, Nodes and Namespaces has **Open in Grafana** and **Find traces** (nodes and namespaces have no trace link). The traffic graph's edge panel has both for a call. A link opens in your browser; the time window is the hour before the click.

### Sharing them

Links are part of a cluster's shareable settings, but they decide which addresses Sextant opens, so [export and import](Views-and-workspaces#export-and-import) treat them like agent access rules: they are exported only when **Include dashboard and trace links** is ticked, and imported only when **Apply the dashboard and trace links from the file** is ticked, only onto a cluster matched by the same kubeconfig file and context, and each template is checked again.

## Limits

| What | Limit |
|---|---|
| A request to Alertmanager, Prometheus or Loki | 20 s for alerts, 30 s for Loki; an answer over 8 MiB is refused, not cut |
| Alerts | the 5000 most severe, and 5000 active or pending silences; the page says how many there were |
| An alert's labels and texts | 64 labels, values of 512 bytes, 16 more annotations, texts of 2 KB, 8 links |
| Loki period | at most 24 hours, ending at most 5 minutes ahead |
| Loki lines | at most 5000 per read, in pages of 1000; at most 16 MiB of text and 14 requests; longer lines than 64 KiB are cut in pieces. When the limit stops a read, the window says only the newest lines are shown |
| Pods listed from Loki | 200 names |
| Dashboard and trace links | a URL or template of at most 2048 characters |

Sextant sends Loki a stream selector it builds from the namespace, pod and container names (or a workload's anchored pod-name pattern); nothing you type is passed to Loki as a query. A Loki behind its own authentication (basic auth, an OAuth proxy in front of the gateway) cannot be read, because Sextant sends no credentials of its own.
