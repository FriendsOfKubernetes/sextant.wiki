# Ecosystem views

Many clusters run operators whose state lives in custom resources: Knative, Crossplane, Kyverno, External Secrets, CloudNativePG, Strimzi, Prometheus Operator. Any custom resource is already listed under **Custom Resources**, but its YAML rarely says plainly whether it works. For these seven projects Sextant has its own sidebar sections, with the operator's status explained in plain words, the links between objects, and problems on the [Problems page](Problems-and-notifications). Argo Rollouts and Argo Workflows have their own page: [[Argo Rollouts and Argo Workflows|Argo-Rollouts-and-Workflows]].

Contents: [How the sections work](#how-the-sections-work) · [Knative Serving](#knative-serving) · [Crossplane](#crossplane) · [Kyverno](#kyverno) · [External Secrets](#external-secrets) · [CloudNativePG](#cloudnativepg) · [Strimzi](#strimzi) · [Prometheus Operator](#prometheus-operator) · [Problems](#problems) · [What Sextant does not do](#what-sextant-does-not-do)

## How the sections work

- **Only what the cluster has.** A section appears only when the cluster serves at least one of its kinds, and lists only the kinds it serves, at the version it serves. An operator installed after you connected shows up without reconnecting. Nothing is watched before Sextant knows the kinds are there.
- **The operator's own verdict.** Each view reads the conditions and status fields the operator writes and says what they mean; Sextant does not guess whether something is healthy by other means.
- **Read-only.** These views add no actions. Their objects have the usual **Edit** and **Delete** under the usual confirmations, and nothing else is written to the cluster.
- **A counter** on each section header shows how many of its objects need attention (see [Problems](#problems)).

## Knative Serving

Section **Knative**: Services, Configurations, Revisions, Routes and Domain Mappings (`serving.knative.dev`).

- Tables have a **Status** column (**Ready**, **Progressing**, **Failed**) with the reason of the failing condition, and the URL, latest created and latest ready revision, traffic or replicas where they apply.
- Details explain the first condition that fails (ConfigurationsReady, RoutesReady, ContainerHealthy, ResourcesAvailable…) in a sentence, for example "The latest revision web-00004 failed (ContainerMissing). Traffic stays on web-00003, the last revision that became ready."
- **Traffic** shows the split between revisions, with tags, the share of each and whether it follows the latest revision, as links to the Revisions. While Knative has not applied a new split yet, the asked one is shown and marked "asked, not yet in effect".
- A Revision shows its actual and desired replicas, images, requests per container at once and request timeout. A revision that is scaled to zero is **Ready**, not failed: the first request starts a Pod.

## Crossplane

Section **Crossplane**: Composite Resource Definitions (XRDs), Compositions, Providers, Configurations, Functions, and the page **Composite Resources**.

- **XRDs** say whether they are established and which composite kind and claim kind they define. **Providers, Configurations and Functions** say whether the package is installed and healthy, with its current revision.
- **Claims, composite resources and managed resources** (of any provider) get a **Crossplane** section in their details: their role, Synced and Ready, the first failing condition with its reason and message, the Composition, the connection Secret and, for a managed resource, its ProviderConfig, external name, deletion and management policies. Both the classic (v1) and the v2 field layouts are read.
- **The chain.** **Resources** in the details follows a claim to its composite resource and the composite to its composed resources, each with its state; a managed resource links up to its composite. The objects are read when you open the details and again when the shown object changes.
- **Paused** is its own state: an object whose reconciling is paused (annotation `crossplane.io/paused: "true"`, or management policies that pause it) is shown as **Paused**, never as failed, and is not a problem.
- **Composite Resources** lists the claims and composite resources of every kind the XRDs define, in all namespaces, with their kind, state, Synced, Ready, reason and Composition, and an **Only problems** filter.

Limits: the claim and composite kinds of at most 20 XRDs (the first by name) are listed and judged, at most 5000 objects per kind, and at most 30 objects of a chain are read; each limit is stated on the page when it is reached.

## Kyverno

Section **Kyverno**: Cluster Policies, Policies, Policy Reports, Cluster Policy Reports, and Kyverno's Ephemeral Reports and Cluster Ephemeral Reports (listed only; they are intermediate results that end up in the policy reports).

- **A policy** shows whether it is ready (Kyverno applies it), its **Mode** — **Enforce** (a request that breaks a rule is refused), **Audit** (it is let through and the failure goes into a report) or **Mixed** when its rules differ (per-rule modes since Kyverno 1.13) — whether it runs background scans, and its rules with type, mode and kinds. **Results in reports** sums up passes, failures, warnings, errors and skips of the policy over the reports that carry its label, in all namespaces for a ClusterPolicy and in its namespace for a Policy.
- **Every object** — a Deployment, a Pod, a Namespace, anything Kyverno checks — gets a **Policy results** section in its details: the policies and rules checked against it, with their results and messages. Sextant reads the one report Kyverno 1.10 and later writes for that object, not the namespace's whole list of reports.
- **Reports** show their counts and results with the object each one is about.

Kyverno older than 1.10 (one report per namespace) shows no per-object results and no policy summary; its reports are still listed.

## External Secrets

Section **External Secrets**: External Secrets, Cluster External Secrets, Secret Stores, Cluster Secret Stores and Push Secrets.

- **An ExternalSecret** shows whether its last sync worked (**Ready**, **Pending**, **Failed**) with the reason and the **Last error**, its refresh interval and last sync, the store (and whether that store is ready), the target Secret as a link, its creation policy, and the **Keys**: each Secret key with the remote key and property it comes from, and the keys taken in bulk (`dataFrom`).
- **Stores** show their provider, whether they validate, and their capabilities. A **ClusterExternalSecret** shows the namespaces it created its ExternalSecret in, and those that failed with the reason. A **PushSecret** shows its source Secret, stores and pushed keys.
- **No secret data.** Only the names of keys are shown, never their values. Sextant does not read the target Secret to show what was synced; it links it, and a Secret's values are shown only when you press **Show** in its own details, as for any Secret.

## CloudNativePG

Section **CloudNativePG**: Clusters, Backups, Scheduled Backups and Poolers.

- **A Cluster** shows its state in words — **Healthy**, **Switchover** (the primary is moving from one instance to another), **Failing over**, **Progressing**, **Unhealthy** — with the operator's phase, ready instances of desired, the current and target primary, image and storage, continuous archiving, the last successful and last failed backup and the earliest point it can be recovered to.
- **Instances** lists each instance with its role (**Primary** or **Replica**), health and timeline.
- **Hibernation.** A Cluster hibernated on request (annotation `cnpg.io/hibernation: "on"`) is shown as **Hibernating** while its pods are deleted and **Hibernated** once they are gone, with its volumes kept; it is never a problem, although the operator leaves its phase and ready instances as they were.
- **Backups** show their method, target, start and stop, backup ID and destination; **Scheduled Backups** their schedule, whether they are suspended, last and next run; **Poolers** their type, instances and pool mode.

## Strimzi

Section **Strimzi**: Kafkas, Kafka Node Pools, Kafka Topics, Kafka Users, Kafka Connects and Kafka MirrorMaker 2.

- Each object is **Ready**, **Not ready** (with its reason) or **Pending**, from Strimzi's `Ready` and `NotReady` conditions. Strimzi's **Warnings** (deprecated fields, for example) are listed in the details and never count as a problem.
- **A Kafka** shows its version, metadata state, cluster ID and node pools, and its **Listeners** with the type, port, TLS and the bootstrap address and addresses Strimzi reports for each. A node pool has no readiness of its own; its roles, replicas, node IDs and storage are shown.
- **Topics** show partitions, replication factor and config; **Users** their authentication, authorization (with the ACL rules) and the Secret holding their credentials, as a link (its data is not read). **Kafka Connect** shows its REST address, connector plugins and connectors; **MirrorMaker 2** its mirrors.

## Prometheus Operator

Section **Prometheus Operator**: Service Monitors, Pod Monitors, Probes, Prometheus Rules, Prometheuses and Alertmanagers.

- **A ServiceMonitor or PodMonitor** shows the namespaces it looks in and its selector, and **Selects now**: the Services (or Pods) its selector matches right now, with the endpoints' ports and whether each port name is found on them ("on 2 of 3"). "Selects no Service: Prometheus scrapes nothing for it." is the usual reason a target is missing in Prometheus.
- **Picked up by** names the Prometheus (or PrometheusAgent) objects whose selectors match the monitor's labels and namespace, or says that none does. A Prometheus that ignores monitors' namespace selectors (`ignoreNamespaceSelectors`) is taken into account.
- **A Prometheus or Alertmanager** shows whether it is available (**Available**, **Degraded**, **Failed**, **Pending**) with the reason, its replicas, shards, version, retention and whether it is paused. A Prometheus also shows **What it picks up**: its selectors and namespaces for ServiceMonitors, PodMonitors, Probes and PrometheusRules.
- **A PrometheusRule** lists its groups with their alerting and recording rules; **a Probe** its prober, module and targets.

Selectors are read the way the operator reads them: a missing selector selects nothing, an empty one everything. The Services or Pods are listed by the selector on the API server, in at most 20 namespaces; a monitor of every namespace is listed cluster-wide by its selector, and an empty selector over every namespace is not listed at all.

## Problems

Each project has a problem category. Seven are on by default; **Kyverno policies** and **Prometheus Operator** are off until you turn them on, because they can be large and lasting rather than incidents.

| Category | Problems | By default |
|---|---|---|
| **Knative** | A Service that is not ready, or a Configuration that is not (one a Service owns is told through the Service), after 2 minutes. Only the latest revision's failure counts; an old revision that failed is history. | on |
| **Crossplane** | A claim or composite resource that is not Synced, or not Ready for another reason than being created or deleted, after 2 minutes; one still being created after 30 minutes. A composite is told through its claim. Paused and deleting objects are never problems. | on |
| **External Secrets** | An ExternalSecret, ClusterExternalSecret or PushSecret whose sync failed, and a store that does not validate. | on |
| **CloudNativePG** | A Cluster that is not healthy (after 5 minutes), whose continuous archiving or last backup fails; a failed Backup, for a day after it stopped. A hibernated Cluster is not a problem. | on |
| **Strimzi** | A Kafka, topic, user, Connect or MirrorMaker 2 that is not ready after 5 minutes. | on |
| **Kyverno policies** | An object with failed policy results (one problem per object, naming the policies). A rule that could not be evaluated is listed as a problem of its own, but does not notify. | **off** |
| **Prometheus Operator** | A ServiceMonitor or PodMonitor that selects nothing; a Prometheus or Alertmanager that is not available, degraded or not reconciled (after 5 minutes). A monitor no Prometheus picks up is shown as a warning, never notified or counted, and only when the cluster has a Prometheus object at all. | **off** |

Turn the two opt-in categories on with **Kyverno policy failures** and **Prometheus Operator monitors and servers** on the Problems page, or under **Notify about** in **Settings → General → Notifications** (the same setting). Turned on:

- **Kyverno policies** watches the PolicyReports and ClusterPolicyReports of the whole cluster (at most 5000 of each kind).
- **Prometheus Operator** watches the monitors and Prometheus objects in all namespaces, and the names and labels of the Services and Pods in the namespaces the monitors look in, at most 40 namespaces. A monitor of every namespace, or of more namespaces than that, is never reported as selecting nothing; its details still show what it selects.

Strimzi topics and users are watched up to 5000 of each. When a list is cut short, the Problems page says it is incomplete.

AI agents do not get these categories from `get_problems`.

## What Sextant does not do

- It installs, configures or upgrades none of these operators, and runs none of their CLIs (`kn`, `crossplane`, `kyverno`, `kubectl cnpg`…).
- It does not trigger syncs, backups, switchovers, hibernation or reconciles; use the operator's own tools, or change the object with **Edit**.
- It does not read Secret values for External Secrets, Strimzi users or CloudNativePG, and does not talk to Prometheus, Kafka or a database: everything comes from the Kubernetes API.
- AI agents and extensions get nothing new from these views.

Next: [[Argo Rollouts and Argo Workflows|Argo-Rollouts-and-Workflows]], [[Problems and notifications|Problems-and-notifications]], [[Using Sextant|Using-Sextant]].
