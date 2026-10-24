# Problems and notifications

Sextant collects everything that is red in a cluster on one **Problems** page, counts it on the **Cluster** section, and can tell you with a **desktop notification** when something starts to fail while you work in another window.

Contents: [Turning notifications off](#turning-notifications-off) · [The Problems page](#the-problems-page) · [What counts as a problem](#what-counts-as-a-problem) · [When you get a notification](#when-you-get-a-notification) · [AI agents](#ai-agents) · [Privacy](#privacy)

## Turning notifications off

> **Notifications are on by default, and every one of them can be turned off.** Open **Settings → General → Notifications**. Changes are saved at once.

| To stop… | Do this |
|---|---|
| **all notifications, for good** | Untick **Show desktop notifications about new problems in connected clusters**. Nothing is watched for notifications any more; the Problems page still works. |
| **all notifications for an hour** | Press **Mute for 1 hour**: in **Settings → General → Notifications**, under **Recent notifications** on the Problems page, or on a notification itself where your system shows its buttons. **Unmute** ends it early. |
| **one kind of problem** | Under **Notify about**, untick the category: **Nodes**, **Pods**, **Workloads**, **Jobs**, **Volume claims**, **Certificates**, **Flux**, **Argo CD**, **Argo Rollouts**, **Argo Workflows**, **Gateway API**, **Service mesh**, **Knative**, **Crossplane**, **External Secrets**, **CloudNativePG**, **Strimzi**, **Contour**, **Dynamic Resource Allocation**, **NVIDIA GPU Operator**, **Kueue queues**, **JobSet**, **KubeRay** or **KServe**. **Security**, **Best practices**, **Credentials**, **Disk almost full**, **Kyverno policies**, **Prometheus Operator**, **Traefik**, **Sealed Secrets**, **Reflector** and **Kueue Workloads** are the other way round: off until you tick them. |
| **one cluster** (a noisy development cluster) | Under **Clusters**, untick it. A cluster turned off here never notifies. |
| **notifications from Sextant at the system level** | Use your system's notification settings (Windows: Settings → System → Notifications; macOS: System Settings → Notifications; Linux: your desktop's notification settings or do-not-disturb). Sextant uses the system's notification service, so the system's do-not-disturb applies too. |

During **Mute for 1 hour**, what would have been shown is still listed under **Recent notifications** on the Problems page (marked "muted"), so you can catch up later. A category or cluster turned off, or notifications turned off altogether, is not watched for notifications at all, so nothing is recorded for it; its problems are still on the Problems page.

Notifications only ever cover **clusters you have connected** in this run of Sextant. A cluster you never open sends nothing, and Sextant never connects a cluster just to watch it. The one exception is the opt-in **Credentials** category: it comes from your kubeconfig file, not from the cluster, so it covers every cluster of your kubeconfig sources (except clusters you turned off) without connecting any.

The settings are kept in `settings.json` under `notifications` (see [Settings](Settings#where-sextant-keeps-its-files)).

## The Problems page

Open **Cluster → Problems** in the sections tree (or type `problems` in the [command palette](Using-Sextant#command-palette)). It lists the problems of the open cluster:

- **grouped** by category (nodes, pods, workloads, jobs, volume claims, certificates, Flux, Argo CD, Argo Rollouts, Argo Workflows, Gateway API, service mesh, Knative, Crossplane, Kyverno policies, External Secrets, CloudNativePG, Strimzi, Contour, Prometheus Operator, Traefik, Sealed Secrets, Reflector, Dynamic Resource Allocation, NVIDIA GPU Operator, Kueue, JobSet, KubeRay, KServe, security, best practices, firing alerts, Warning events) and then by namespace; each row has the reason, the message, how long ago it began, and a link to the object's details;
- **filtered** by the namespace selector at the top, like any table;
- **Security findings** turns on the **Security** category (off by default): Baseline Pod Security violations of workloads, see [[Security posture|Security-posture]]; it is the same setting as **Security** under **Notify about**;
- **Best-practice findings** turns on the **Best practices** category (off by default): missing probes, unpinned images, single replicas, disruption budgets, requests and limits, see [[Best practices|Best-practices]]; it is the same setting as **Best practices** under **Notify about**;
- **Kyverno policy failures** turns on the **Kyverno policies** category (off by default): objects with failed Kyverno policy results, see [Ecosystem views](Ecosystem-views#kyverno); it is the same setting as **Kyverno policies** under **Notify about**;
- **Prometheus Operator monitors and servers** turns on the **Prometheus Operator** category (off by default): monitors that select nothing and Prometheus or Alertmanager objects that are not available, see [Ecosystem views](Ecosystem-views#prometheus-operator); it is the same setting as **Prometheus Operator** under **Notify about**;
- **Traefik references** turns on the **Traefik** category (off by default): objects with a broken reference, see [Ecosystem views](Ecosystem-views#traefik); it is the same setting as **Traefik** under **Notify about**;
- **Sealed Secrets unsealing** turns on the **Sealed Secrets** category (off by default): SealedSecrets the controller failed to unseal, and Synced ones whose Secret is missing, see [Ecosystem views](Ecosystem-views#sealed-secrets); it is the same setting as **Sealed Secrets** under **Notify about**;
- **Reflector mirrors** turns on the **Reflector** category (off by default): mirrors whose source is missing or stale, or that the source no longer allows, see [Ecosystem views](Ecosystem-views#reflector); it is the same setting as **Reflector** under **Notify about**;
- **Kueue Workloads waiting or evicted** turns on the **Kueue Workloads** category (off by default): Workloads waiting for quota, inadmissible, evicted again and again or deactivated by Kueue for a failure, see [[GPU and AI-ML|GPU-and-AI-ML#kueue]]; it is the same setting as **Kueue Workloads** under **Notify about**;
- **Firing alerts (Prometheus and Alertmanager)** turns on the **Firing alerts** category (off by default): firing critical and warning alerts on the objects their labels name, see [[Alerts, logs and dashboards|Alerts-logs-and-dashboards#alerts]]; it is the same setting as **Firing alerts** under **Notify about**;
- **Only new since…** hides what began before your mark; **Mark all as seen** moves the mark to now (the first visit sets it);
- **Recent notifications** below: the last 100 notifications of every cluster, including those muted for the hour and those folded into a summary, with **Mute for 1 hour** and **Clear**.

The **Cluster** section header shows a red counter: the problems of the open cluster that would notify (see below), so a pending pod or a single restart does not keep it lit.

On a very large cluster the page keeps at most 2000 objects with problems per kind and says so when it has to drop older ones.

## What counts as a problem

| Category | Problems | Notifies |
|---|---|---|
| **Nodes** | Not ready; memory, disk or PID pressure; network unavailable | yes |
| **Pods** | CrashLoopBackOff, image pull errors, container config errors, OOM kills | yes |
| | A recent restart (15 minutes), pending (with the scheduler's reason), running but not ready, failed | screen only |
| **Workloads** | Deployments, Stateful Sets and Daemon Sets with replicas unavailable (not while a rollout is progressing normally), a rollout past its progress deadline or without progress for 10 minutes | yes |
| **Jobs** | Failed | yes |
| **Volume claims** | Lost | yes |
| | Pending | screen only |
| **Certificates** (cert-manager) | Not ready (not while being issued), issuance failed, expiring (within 14 days by default: **Settings → General → Notifications → Warn this many days before a certificate expires**), expired. TLS Secrets without cert-manager are not checked in the background: see [[cert-manager and certificates|cert-manager-and-certificates]] | yes |
| **Flux** | Sources, Kustomizations and Helm Releases that are not ready (not while reconciling or waiting for a dependency) | yes |
| **Argo CD** | Applications that are degraded or whose sync failed | yes |
| **Argo Rollouts** | Rollouts that are Degraded (after a minute) or aborted, or whose analysis run failed or ended in an error; see [[Argo Rollouts and Argo Workflows|Argo-Rollouts-and-Workflows]] | yes, once per Rollout |
| **Argo Workflows** | Workflows that failed or ended in an error in the last 24 hours (watched by their phase label, names and labels only) | yes; the runs of one cron workflow as one |
| **Gateway API** | Gateways, listeners and routes with a problem, as the [[Gateway API|Gateway-API]] section explains it | yes |
| **Service mesh** | Istio configuration mistakes: unknown hosts, missing DestinationRules, subsets or Gateways, TLS modes against STRICT mTLS, conflicting VirtualServices (see [[Service mesh|Service-mesh]]) | yes |
| **Knative** | Knative Services and Configurations, and the Eventing kinds (Brokers, Triggers, Channels, Subscriptions, Sequences, Parallels, sources), that are not ready (after 2 minutes; an object Knative made is told through its owner); only the latest revision's failure counts; see [[Ecosystem views|Ecosystem-views]] | yes |
| **Crossplane** | Claims and composite resources that are not Synced, or not Ready other than while being created or deleted (after 2 minutes; still being created after 30 minutes); paused objects never | yes |
| **External Secrets** | ExternalSecrets, ClusterExternalSecrets and PushSecrets whose sync failed; stores that do not validate | yes |
| **CloudNativePG** | Clusters that are not healthy (after 5 minutes) or whose archiving or last backup fails; failed Backups, for a day; hibernated Clusters never | yes |
| **Strimzi** | Kafka objects that are not ready after 5 minutes (Strimzi's warnings do not count); failed connectors and tasks at once, or after Strimzi's auto-restart window when it can still cure them | yes |
| **Contour** | Invalid HTTPProxies and orphaned ones (not those below an invalid proxy), after 2 minutes; see [[Ecosystem views|Ecosystem-views]] | yes |
| **Kyverno policies** (off by default) | Objects with failed Kyverno policy results, one problem per object; rules that could not be evaluated, listed separately | yes for failures, once turned on; evaluation errors on the screen only |
| **Traefik** (off by default) | Traefik objects with a broken reference (a missing Middleware, Service, TraefikService or TLSOption), after 2 minutes; references into other namespaces are unknown, not problems; Traefik writes no status | yes, once turned on |
| **Vertical Pod Autoscaler** | VPAs the recommender cannot use (after 2 minutes), with no pods matched (after 10 minutes; not for mode `Off`, Jobs, targets scaled to zero or a VPA that holds a recommendation), and VPAs that fight an HPA on the same CPU or memory utilization (after 2 minutes); see [[Ecosystem views|Ecosystem-views]] | yes (a "no pods matched" only when the target is known not to be scaled to zero) |
| **Cluster API** | Clusters, Machines and control planes that failed, at once; Clusters and control planes not available (after 5 minutes, 30 while provisioning); Machines stuck provisioning for 30 minutes; Machine Health Checks whose remediation is blocked (after 2 minutes). Paused and deleting objects never; see [[Ecosystem views|Ecosystem-views]] | yes |
| **Dynamic Resource Allocation** | Pods Pending for 5 minutes because a ResourceClaim they need is not allocated, does not exist or was not made from its template yet; only on clusters that have a DeviceClass; see [[GPU and AI-ML|GPU-and-AI-ML]] | yes; one per owning controller |
| **NVIDIA GPU Operator** | Cluster Policies and NVIDIA Drivers not ready for 10 minutes, enabled components whose pods are not ready or not updated for 10 minutes, nodes whose MIG configuration failed (after 2 minutes) | yes |
| **Kueue queues** | Cluster Queues inactive for another reason than a stop, and Local Queues whose Cluster Queue does not exist (after 2 minutes) | yes |
| **Kueue Workloads** (off by default) | Workloads waiting for quota for 30 minutes, inadmissible for 5 minutes, evicted 3 times or more, or deactivated by Kueue for a failure (not by you) | yes, once turned on |
| **JobSet** | Failed JobSets for a day, with the controller's reason and message; running ones with at most one restart left before `maxRestarts` | yes |
| **KubeRay** | Ray Clusters that failed (after 5 minutes for a replica failure) or whose head is not ready for 5 minutes; failed Ray Jobs for a day; Ray Services not ready for 10 minutes or with an unhealthy Serve application | yes |
| **KServe** | Inference Services whose model failed to load (at once), with an invalid spec (after 2 minutes) or not ready for 10 minutes; stopped ones never | yes |
| **Sealed Secrets** (off by default) | SealedSecrets that failed to unseal (after 5 minutes, with the controller's message), and Synced ones whose target Secret does not exist (after 2 minutes); a Secret list that could not be read is never "missing" | yes, once turned on |
| **Reflector** (off by default) | Mirrors whose source is missing (after 2 minutes), stale (after 10 minutes), or that the source no longer allows (after 10 minutes); "cannot tell" is never a problem; values are never read | yes, once turned on |
| **Prometheus Operator** (off by default) | ServiceMonitors and PodMonitors that select nothing; Prometheus and Alertmanager objects not available, degraded or not reconciled (after 5 minutes); monitors no Prometheus picks up are shown as warnings | yes, once turned on (the warnings on the screen only, not counted) |
| **Firing alerts** (off by default) | Firing `critical` and `warning` alerts from Prometheus, VictoriaMetrics' vmalert and Alertmanager, one problem per alert on the object its labels name (else its namespace), from the time it began; an alert naming neither stays on the Alerts page. Pending, silenced and inhibited alerts never count. Read once a minute through the API server; see [[Alerts, logs and dashboards|Alerts-logs-and-dashboards#alerts]] | yes for `critical` only, once turned on |
| **Security** (off by default) | Workloads and Pods that violate the Baseline Pod Security Standard; see [[Security posture|Security-posture]] | yes, once turned on |
| **Best practices** (off by default) | One problem per workload and check of the [[Best practices|Best-practices]] page (except the right-sizing check), outside the namespaces excluded in its settings | yes for High and Medium findings, once turned on; Low ones on the screen only |
| **Credentials** (off by default) | Kubeconfig credentials (a client certificate, a JWT or OIDC token) that expire within the warning days (**Settings → Clusters → Kubeconfig → Warn about credentials expiring within (days)**, 14 by default) or have expired, read from the kubeconfig without connecting; also for clusters that are not connected. See [[Kubeconfig management|Kubeconfig-management]] | yes, once turned on (not listed on the Problems page; the badge on the cluster icon is shown either way) |
| **Disk almost full** (off by default) | PersistentVolumeClaims at or over the warning (85 %) or critical (95 %) level of space or inodes (**Settings → General → Notifications → Volume usage**), read once a minute from the kubelets or Prometheus; see [[Storage]] | yes, once turned on, once per level |
| **Warning events** | Every Warning event | screen only |

States that often heal by themselves count only after a short grace (2 to 5 minutes), so a pod that is pending for a few seconds is not a problem. Cert-manager, Flux, Argo CD, Argo Rollouts, Argo Workflows, Gateway API, Istio, the projects of the [[Ecosystem views|Ecosystem-views]] and those of [[GPU and AI-ML|GPU-and-AI-ML]] are watched only when the cluster has them. **Firing alerts**, **Kyverno policies**, **Prometheus Operator**, **Traefik**, **Sealed Secrets**, **Reflector** and **Kueue Workloads** are opt-in because, once on, the first polls the alert sources every minute and the others watch every policy report, every monitor with the Services and Pods it looks at, every Traefik object with the Services it names, every SealedSecret with the metadata of its Secrets, the metadata of every Secret and ConfigMap, or every Kueue Workload (each holds its job's pod template), and a failing Audit policy can be a lasting state of hundreds of objects rather than an incident.

## When you get a notification

- **Only new problems.** When a cluster connects (or Sextant starts, or you turn a category on), the problems already there are noted quietly; only problems that **begin afterwards** notify. They show also while the window is [hidden in the tray](Settings#the-tray-icon-and-closing-the-window).
- **Once per state.** A crash-looping Deployment is one notification, not one per pod or restart; a failing CronJob is one, not one per run. The same state is not told again unless it went away for 30 minutes and came back.
- **Grouped and limited.** Problems that start within a few seconds of each other come as up to three notifications, or as one summary ("5 new problems in prod"); at most six notifications a minute, the rest wait. A problem that went away while waiting is not told.
- **Click** a notification to bring Sextant forward and open the object (a summary opens the Problems page). If the cluster was disconnected meanwhile, Sextant opens that cluster instead.

## AI agents

An AI agent connected through the [[MCP server|MCP-server]] can read the same problems with the read-only `get_problems` tool, only for objects its rules let it read. The opt-in categories (**Security**, **Best practices**, **Disk almost full**) are included only while you have them turned on here; **Credentials** never, and neither are the categories added in 0.18 (**Argo Rollouts**, **Argo Workflows**, **Knative**, **Crossplane**, **Kyverno policies**, **External Secrets**, **CloudNativePG**, **Strimzi**, **Prometheus Operator**) and those added in 0.20 and 0.21 (**Contour**, **Traefik**, **Sealed Secrets**, **Reflector**) and in 0.23 (**Dynamic Resource Allocation**, **NVIDIA GPU Operator**, **Kueue**, **JobSet**, **KubeRay**, **KServe**) and 0.24 (**Firing alerts**). See [Diagnostic tools](MCP-server#diagnostic-tools).

## Privacy

Notifications are shown by your operating system's notification service. Nothing is sent anywhere else: no server, no telemetry. Text that comes from the cluster (a condition message, an object name) is shortened and cannot carry formatting or links, because some Linux notification services would otherwise interpret it.

Next: [[Settings]], [[Using Sextant|Using-Sextant]].
