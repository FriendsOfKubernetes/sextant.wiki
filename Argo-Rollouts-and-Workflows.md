# Argo Rollouts and Argo Workflows

When a cluster has [Argo Rollouts](https://argoproj.github.io/rollouts/) or [Argo Workflows](https://argoproj.github.io/workflows/), Sextant shows their objects in two sidebar sections, with their status read the way the projects' own tools read it: a Rollout's step, weights, ReplicaSets and analysis, and a Workflow's tree of steps with the failed one and its logs. Rollouts can be promoted, fully promoted, aborted and retried with the same changes the `kubectl argo rollouts` plugin sends; the plugin itself is not needed.

Both projects use the API group `argoproj.io`, like Argo CD; each has its own section, and the [Argo CD](Using-Sextant#argo-cd) section is unchanged.

Contents: [The sections](#the-sections) · [Rollouts](#rollouts) · [Promote, abort and retry](#promote-abort-and-retry) · [Analysis runs](#analysis-runs) · [Workflows](#workflows) · [Step logs](#step-logs) · [Cron workflows](#cron-workflows) · [Problems](#problems) · [Limits](#limits) · [What Sextant does not do](#what-sextant-does-not-do)

## The sections

| Section | Kinds |
|---|---|
| **Argo Rollouts** | Rollouts, Analysis Runs, Analysis Templates, Cluster Analysis Templates, Experiments |
| **Argo Workflows** | Workflows, Cron Workflows, Workflow Templates, Cluster Workflow Templates |

A section appears only when the cluster serves at least one of its kinds, and lists only the kinds it serves, at the version it serves; a project installed after you connected shows up without reconnecting. The section header shows how many rollouts need attention or how many workflows failed recently (see [Problems](#problems)).

## Rollouts

The **Rollouts** table has the columns **Status**, **Strategy** (canary or blue-green), **Step** (for example `2/5`), **Weight** (of a canary) and **Ready**.

The status is the one `kubectl argo rollouts get rollout` shows: **Healthy**, **Progressing**, **Paused** or **Degraded**, with the controller's message. A Rollout also counts as **Progressing** while the controller has not seen its latest spec (or the latest spec of the workload it references) yet, or while it is being resumed; the details say which. For a controller older than v1.0, which writes no phase, Sextant works the status out as the plugin does.

A Rollout's details show:

- **Rollout**: status and message, strategy, step, the **Set weight** (what the steps ask for: 0 after an abort, 100 once every step is done) and the **Actual weight** (from the traffic router when there is one, else the canary ReplicaSet's share of the available pods), what paused it (**Paused by**), the stable and canary (or active and preview) Services, and the stable and current pod templates.
- **Steps**: the canary steps, with the current one marked; **All steps are complete.** once they are. After an abort, a note says the stable ReplicaSet serves all traffic until the rollout is retried.
- **ReplicaSets**: the ReplicaSets the Rollout owns, each marked **stable**, **canary**, **active**, **preview** or **old**, with its revision and available pods.
- **Analysis runs**: the newest 20 analysis runs of the Rollout with their phase, start and message.

## Promote, abort and retry

A Rollout offers the actions that apply to it now:

| Action | Offered when | What it does | Same as |
|---|---|---|---|
| **Promote** | the rollout is paused, or a canary is between its steps | leaves the pause and goes on to the next step | `kubectl argo rollouts promote` |
| **Promote fully** | an update is not fully promoted yet, or the rollout is paused | skips the remaining steps, pauses and analysis and makes the new ReplicaSet stable | `kubectl argo rollouts promote --full` |
| **Abort** | an update is under way | stops the update and sends all traffic back to the stable ReplicaSet; the rollout stays **Degraded** until it is retried or updated | `kubectl argo rollouts abort` |
| **Retry** | the update was aborted | starts the aborted update again from the first step | `kubectl argo rollouts retry` |

Each action opens a confirmation that reads the Rollout again and lists **exactly what will be sent**: the change to the Rollout's status (where the controller reads promote, abort and retry), the change to the Rollout itself (`spec.paused: false`, when it is paused), and the change sent instead to a cluster whose Argo Rollouts (v0.9) has no status subresource. These are the plugin's own JSON merge patches; Sextant chooses between them the same way the plugin does. **Promote fully** on a rollout that is already fully promoted and not paused says there is nothing to change and cannot be confirmed.

When you confirm, Sextant reads the Rollout once more. If the controller moved it meanwhile and the changes would be different, nothing is sent: the dialog shows the new changes for you to confirm again. Each change is sent once and never repeated.

Only the Rollout kind can have its status changed this way, and only from the window: AI agents and extensions have no tool or method for it.

## Analysis runs

An **Analysis Run**'s details list its metrics with their provider and the counts of **Successful**, **Failed**, **Inconclusive** and **Error** measurements, and the value and message of the newest measurement that failed, errored or was inconclusive. The table shows the phase, the Rollout it belongs to and its message. Analysis templates show their metrics.

## Workflows

The **Workflows** table has **Phase**, **Progress** (for example `3/5`), **Duration** and **Failed step**: the name of the step that failed and its message.

A Workflow's details show the phase, progress, start, finish and duration, its message, the failed step and its message, and the cron workflow or workflow template it came from, as links. Below is **Steps**, the tree of the Workflow's nodes, read as the Argo UI reads it:

- it starts at the root, collapsed below it; expand a node to see its children;
- **Show the failed step** opens the path to the step that failed first; **Collapse all** closes the tree again;
- a DAG task with two parents is shown once;
- each node shows its type, phase, duration and message, and a step that ran in a pod links to the pod.

The failed step is the first pod or container step to fail or end in an error; when there is none, the first failed node other than the root.

## Step logs

A step that ran in a pod has **Logs**: it opens that pod's logs in the dock, as **Logs** on a pod does. Sextant finds the pod by the name the controller gives it, for both pod name formats (`workflows.argoproj.io/pod-name-format` `v1` and the default `v2`), including the containers of a container set, which run in one pod. If the pod is gone (Argo's pod garbage collection deletes finished pods), the error says so.

## Cron workflows

The **Cron Workflows** table has **Schedule**, **Suspended**, **Active** and **Last scheduled**. Their details add the schedules, time zone, concurrency policy, the active workflows (as links) and the counts of succeeded and failed runs. Workflow templates show their entrypoint and templates.

## Problems

Two problem categories feed the [Problems page](Problems-and-notifications), the notifications and the sections' counters. Both are on by default and can be turned off under **Notify about** like any other.

| Category | Problems |
|---|---|
| **Argo Rollouts** | A Rollout that is **Degraded** (after a minute) or aborted, or whose step, background, pre-promotion or post-promotion analysis run the Rollout reports as **Failed** or **Error**. One notification per Rollout. |
| **Argo Workflows** | A Workflow that failed or ended in an error in the last 24 hours. The runs of one cron workflow notify as one. |

To keep the background cost low whatever the size of your Workflows, Sextant watches only the failed ones, by the phase label the controller puts on them (`workflows.argoproj.io/phase in (Failed,Error)`), and only their names and labels. So a Workflow problem has no message; open the Workflow for the failed step and its message. A failure counts from when Sextant saw the Workflow fail, or, for one that had already failed when Sextant connected, from its creation; a long-running Workflow that failed shortly before you connected may therefore not be listed. Analysis runs themselves are never watched in the background: only what the Rollout reports about them counts.

AI agents do not get these categories from `get_problems`.

## Limits

- Workflow tree: at most 500 rows are drawn ("Only the first 500 of N steps are shown."). Workflows whose node status the controller offloaded to its database or stored compressed show no tree; the details say so.
- Analysis runs of a Rollout: the newest 20.
- Workflow problems: at most 5000 failed Workflows are watched (beyond that the Problems page says the list is incomplete), and at most 500 problems are listed, the most recent failures first.

## What Sextant does not do

- It does not run the `kubectl argo rollouts` plugin or the `argo` CLI, and does not talk to the Argo Workflows server; everything goes through the Kubernetes API.
- It does not resubmit, stop, suspend or retry Workflows; for that use the Argo UI or CLI. Like any object, Workflows and Rollouts can still be edited or deleted under the usual confirmations.
- It writes nothing to the cluster beyond the change you confirmed, marked with the field manager `sextant`.

Next: [[Ecosystem views|Ecosystem-views]], [[Problems and notifications|Problems-and-notifications]], [[Using Sextant|Using-Sextant]].
