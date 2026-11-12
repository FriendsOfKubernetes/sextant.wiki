# Extensions

An extension adds to Sextant what it does not have out of the box: a page for your own custom resources, a sidebar section of their kinds with Sextant's own tables, a panel in the details of an object, an action in its menu, a column in a table, a button in the dock, a section in Settings. Since 0.30 the views of cluster tools such as Flux, Argo CD and cert-manager are [Sextant's own extensions](#sextants-own-extensions) too. Extensions are small web pages (HTML, JavaScript, CSS), sometimes with a **backend** (a sandboxed WebAssembly program that talks to systems Sextant does not know, such as a paging or ticket service). You install them from the **catalog**, from a file, from a GitHub release or from a folder on your disk.

You stay in control:

- an extension **asks for permissions** in the same model as [AI agent access](MCP-server#choose-what-an-agent-may-do): which clusters, which namespaces, which kinds of resources, which actions; you see them, in plain words, **before** anything is installed;
- every call it makes to a cluster is **checked by Sextant** against what you allowed; anything else is refused;
- changes and deletes **ask you first** in the Sextant window (unless the extension's rule says otherwise, which you see at install);
- Secret values never reach an extension unless it asks for **Secret values** and you agree;
- an extension runs in an **isolated frame** with no network and no way into Sextant's window, files or credentials;
- every call to a cluster is written to an **activity log**;
- a **backend** reaches the network only at the hosts you agreed to, and the credentials you give it stay in your system's keyring.

![A page added by an extension: the pods of a namespace, live](images/extension-page.png)

Contents: [What an extension can do](#what-an-extension-can-do) · [Install an extension](#install-an-extension) · [The catalog](#the-catalog) · [Sextant's own extensions](#sextants-own-extensions) · [Permissions and consent](#permissions-and-consent) · [Backends](#backends) · [Confirmations](#confirmations) · [Activity log](#activity-log) · [Manage extensions](#manage-extensions) · [Security](#security) · [Limits](#limits) · [Where the files are](#where-the-files-are) · [Troubleshooting](#troubleshooting)

Want to write one? See [Writing extensions](Writing-extensions).

## What an extension can do

An extension declares what it adds in its manifest; Sextant draws the menu items, buttons and columns itself and shows the extension's own page wherever its content goes.

| What it adds | Where you see it |
|---|---|
| **Pages** | An item in the cluster's sidebar, in one of Sextant's sections (Workloads, Config, Custom Resources, …) or in a section of the extension's own, below Sextant's. The page fills the main area. |
| **Details sections and tabs** | In the details panel of the kinds it names: a section among Sextant's own (between the conditions and the YAML), or a tab next to **Overview**. |
| **Actions** | A button in the details panel and an item in the row menu of the table, for the kinds it names. Running it opens a window with the extension's content. Since 0.30 an action can say when it applies (and why not, greyed out otherwise), put its button first on the kinds of its own section, be one click (a change written in its manifest, which Sextant shows you and sends itself) or run without a window. |
| **Kinds in a section of its own** | The kinds it lists, in a sidebar section of its own with an icon, placed after one of Sextant's sections: Sextant's own tables, filters, search, **Only problems** and details, as for any kind (since 0.30). They are also found in the command palette, by their short names too. |
| **Table columns** | A column in the table of a kind, read from the object by a JSONPath (like the columns of a CRD); no extension code runs for it. Since 0.30 a column can also be computed: the first of several fields, a number, an age, a duration or a ratio, a list, a coloured status with its own tooltip. |
| **Dock buttons** | A button in the dock bar that opens a dock tab with the extension's content. |
| **A settings section** | Under the extension's row in **Settings → Extensions**. |
| **A cluster settings tab** | A tab in a cluster's settings (since 0.30). |
| **Cluster menu items** | Items in a cluster's context menu in the cluster list, opening a window with the extension's content (since 0.30). |
| **Tools for AI agents** | Tools in Sextant's [MCP server](MCP-server), answered by the extension's backend, only when you turn them on (since 0.30; see [Tools for AI agents](#permissions-and-consent)). |
| **Problem rules** | Problems of the kinds it names on the cluster's **Problems** page, in the sidebar counter and in notifications, in a category named after the extension. Sextant evaluates the rules itself; no extension code runs for them (since 0.28). Since 0.29 a rule can also say that an object it names is not there, leave a problem to the object's owner, or judge only the newest of a series. Since 0.30 the extension's backend can decide some problems itself, from the fields Sextant gives it (see [Problem judges](#permissions-and-consent)). |
| **Section counters** | A counter on a sidebar section of the extension's own: how many objects have a problem of its rules, counted by Sextant (since 0.29). Never on Sextant's own sections. |

![A column, a details section and an action added by the "Widgets" example](images/extension-details-section.png)

Through Sextant, an extension can:

- list the clusters it was allowed and the kinds they serve;
- list, read and watch objects (Secrets always without their values);
- apply YAML, create, patch and delete objects; since 0.30, change the status of the custom kinds you allowed it, and send several changes under one confirmation;
- read the last lines of a pod's log;
- read one value of one Secret, only with the **Secret values** permission;
- run the Prometheus-compatible queries written in its manifest, which you agreed to word for word, against the cluster's Prometheus or VictoriaMetrics (since 0.28);
- run the commands written in its manifest, which you agreed to word for word, in a container its labels name, with only values of the types the manifest gives; a command that changes something asks you every time it runs (since 0.29);
- open the details of an object, open a page, show a short notice;
- open Sextant's logs tab for a pod or a label selector; it never gets the log lines that way (since 0.30);
- start port forwards to pods and Services, with the **Port forward** permission; they are shown on the cluster's port-forward page as the extension's, where you can stop them (since 0.30);
- ask to open a link in your browser: Sextant shows you the whole address and opens it only when you say so, every time (since 0.30);
- send requests to the Services its manifest names, inside a cluster, through a port forward of Sextant's own; sign in to them through Sextant's own dialog, whose values it never sees (since 0.30; see [Services](#permissions-and-consent));
- give AI agents tools of its own, once you turn them on (since 0.30);
- keep up to 1 MB of its own data on your computer;
- with a [backend](#backends), call the hosts you agreed to over HTTPS, with credentials you entered in Sextant.

An extension **cannot**:

- run native code or programs: a [backend](#backends) is WebAssembly in a sandbox, with no files, no environment and no sockets;
- reach your kubeconfig, tokens, Sextant's settings or any file on your disk, or any network host you did not agree to;
- run a command in a container that is not in its manifest, or words of its own; open shells, or use Helm;
- send requests to a Service its manifest does not name, or see a session token, a value you typed into Sextant's sign-in dialog or a Secret value Sextant put into a request for it;
- change or delete the pods behind a [node shell](Using-Sextant#shell-on-a-node), whatever its permissions;
- give AI agents its tools, its metrics or its commands without you: its tools reach agents only when you turn them on in **Settings → AI agents (MCP)** (since 0.30), and its problems only when you turn those on there (since 0.29); an agent never gets more through a tool than its own access allows;
- send a query of its own to Prometheus: it can only name one of the queries in its manifest and give its values;
- do anything in a cluster you did not allow it, or anything at all while it is disabled.

**Languages.** An extension's names, titles and problem messages are shown in Sextant's language when the extension translates them, otherwise in English. Its own pages follow the language too, if the extension supports it. Sextant's own extensions speak every language Sextant has.

## Install an extension

Open **Settings** (the gear at the bottom of the cluster list) and find **Extensions**. There are four ways to install one; every way ends in the same consent window (see [Permissions and consent](#permissions-and-consent)), and nothing is installed or run before you press **Install** there.

![Settings → Extensions with two extensions installed](images/extensions-settings.png)

### From the catalog

The **Catalog** tab lists extensions published by others; see [The catalog](#the-catalog). **Install** downloads the package from its publisher's GitHub release, checks that it is the one the catalog lists and that it is signed with the publisher's key, and shows the consent window.

### From a file

**Install from file…** and choose a `.sextant-ext` or `.zip` file (a `.sextant-ext` file is a zip archive). Sextant checks the package (see [What Sextant checks](#what-sextant-checks)) and shows the consent window. The extension is copied into Sextant's data folder; the file you chose is not needed afterwards.

### From a GitHub release

**Install from URL…**, paste a link to a file attached to a GitHub release and press **Download and check**. Only links of this form are accepted:

```
https://github.com/<owner>/<repo>/releases/download/<tag>/<file>
```

Nothing else: no other site, no `http://`, no other port, no query string. The download may be redirected only to GitHub's own file hosts (`objects.githubusercontent.com`, `release-assets.githubusercontent.com`), it may be at most **20 MB**, and it is cancelled after **60 seconds**. The file is then checked like a file you chose yourself.

### From a folder (development mode)

**Load unpacked folder…** and choose a folder that has `sextant-extension.json` at its top (for example the `dist/` folder of an extension you build). After consent, the extension runs **straight from that folder**:

- it is marked **Development** in the list;
- Sextant looks at the folder **every second** while it is open; when a file changes, the extension's frames reload, and when the manifest changes, its pages, sections, actions, columns and buttons are registered again;
- if the manifest now asks for **more** than you allowed, the extension is **paused** until you agree again (see [Paused extensions](#paused-extensions));
- **Reload** in its row reloads it by hand;
- removing it does not delete the folder.

Entries whose name starts with `.` (such as `.git`) and `node_modules` folders are not part of the extension: they are skipped when the folder is read and never served.

### What Sextant checks

Before the consent window opens, a package must pass every check, otherwise you get an error and nothing is installed:

- `sextant-extension.json` is at the top of the package (not in a folder inside it), at most 512 KB (256 KB before 0.30), and valid; an error names the field, for example `sextant-extension.json: contributes.pages[0].id: …`;
- the manifest's `sextantApi` is one this Sextant supports (now `1` to `5`);
- the manifest's `entry` file is in the package;
- every path is a plain relative path inside the package: no `..`, no absolute path or drive letter, no `\` or `:`, no symbolic links, no two names that differ only by case, no names Windows reserves (`nul`, `con`, `com1`, …);
- at most **2000** files and **50 MB** unpacked (counted while unpacking, not from what the archive claims); encrypted archives are refused;
- the id is not already used by an extension installed **from another kind of source** (see [Updates](#updates)).

A checked package waits for your answer for **10 minutes**; after that, choose it again.

## The catalog

**Settings → Extensions → Catalog** lists extensions from [FriendsOfKubernetes/sextant-extensions](https://github.com/FriendsOfKubernetes/sextant-extensions), where each one was added by a reviewed pull request. Search by name, author or description, filter by category, and open **Details** for the repository, the publisher's key, the size, what the extension adds, what it may do (as published in the catalog; the consent window shows what the package itself asks for) and its backend, if any.

What the catalog promises:

- **who publishes** an extension: its entry names the GitHub repository and the publisher's signing key ([minisign](https://jedisct1.github.io/minisign/));
- **that the package is theirs**: Sextant downloads it from the publisher's release and checks its size, its SHA-256 and the signature before anything is unpacked.

What it does not promise: that the code is safe. Nobody audits every release. What an extension can do is still only what you allow in the consent window.

**Updates.** An extension installed from the catalog shows **Update to X** in its row when the catalog lists a newer version. Updates are never installed by themselves, and the consent window says whether the new version asks for more. When the newest version needs a newer Sextant, the catalog offers the newest version yours can run and says that a newer one needs a newer Sextant (since 0.29; Sextant 0.26–0.28 only say the latter). The publisher's key and repository are remembered at install: if the catalog later names another key or repository, updates are refused until you remove the extension and install it again, so a changed key is always your decision.

**Withdrawn** extensions are no longer offered; one you have installed shows the reason in its row. Sextant never disables or removes it by itself.

**Privacy.** Sextant reads the catalog's list from GitHub only when you open the Catalog tab, or Settings → Extensions while an extension from the catalog is installed, and at most once an hour (**Refresh** asks again). Turn off **Use the extension catalog** and Sextant asks nothing.

## Sextant's own extensions

Some extensions in the catalog are made by Sextant itself: the views of particular operators and tools, kept out of Sextant's core so that Sextant stays small and each view is updated on its own. Their author is "Sextant", their releases are signed with the key of Sextant's own extensions, and they use only the public API, so each one is also an example for authors. [The list](https://github.com/FriendsOfKubernetes/sextant/blob/main/extensions/README.md) names all 32, each with its documentation: everything it adds, asks for, checks and runs.

**Since 0.30.0** the views that used to be built in are among them: Flux, Argo CD, Argo Rollouts, Argo Workflows, Velero, Istio and Linkerd (one extension, *Service mesh*), Knative, Traefik, Contour, Crossplane, Kyverno, CloudNativePG, Strimzi, External Secrets, Sealed Secrets, Prometheus Operator, cert-manager, Trivy, KEDA, Karpenter, Vertical Pod Autoscaler, Cluster API, k3s / RKE2, Dynamic Resource Allocation, NVIDIA GPU Operator, Kueue, JobSet, KubeRay, KServe, Operator Lifecycle Manager and OpenShift. **Rook Ceph** was the first, in 0.28.

After you update to 0.30, their sections are not shown until you install them:

- the **What's new** window after the update lists them with **Install**;
- the sidebar of a cluster that runs one of these tools offers its extension (**Install**, **Not now**, or **Don't offer again**);
- or install them from the **Catalog** tab as any other.

Each install asks for your consent like any extension. Your notification settings for their problems were kept; agents get their problems and tools only when you turn them on in **Settings → AI agents (MCP)**. The MCP tool `gitops_action` is gone: the Flux and Argo CD extensions give agents Reconcile, Suspend and Resume, and Sync, Refresh and Hard refresh.

## Permissions and consent

The consent window shows the extension's name, description, **Author**, **Version** and **Source**, then **What it adds** (its pages, sections, actions, columns, dock buttons and settings section by title) and **What it may do**.

![The consent window of a development folder](images/extension-consent.png)

**What it may do** has two parts.

**Clusters**: **All clusters** (every cluster Sextant knows, now and later), or **Only the clusters named …**. Clusters are named by their **kubeconfig context name**. A name covers **every context with that name, from every kubeconfig source** you have (your `KUBECONFIG`, `~/.kube/config`, added files, pasted kubeconfigs and [cloud clusters](Getting-started#cloud-clusters-eks-gke-aks-yandex-cloud)). If two of your sources have a context called `staging`, an extension allowed `staging` can reach both.

**Access**: one line per rule, such as "Read Pod, Deployment (apps) in all namespaces" or "Modify ConfigMap in the namespace team-a". A rule has:

- **namespaces**: all namespaces, or only the listed ones;
- **kinds**: all kinds, or only the listed ones (a kind is an API group and a kind, such as `apps` / `Deployment`; custom resources included);
- **actions**:

  | Action | Lets the extension |
  |---|---|
  | **Read** | List, read and watch objects |
  | **Modify** | Apply YAML and patch objects |
  | **Delete** | Delete objects |
  | **Logs** | Read pod logs ("Read the logs of …") |
  | **Secret values** | Read the value of a Secret key (shown with a warning, see below) |
  | **Port forward** | Start port forwards to pods and Services, and send requests to the Services its manifest names (since 0.30) |

- whether it **asks before running**: a badge **Asks before running** or **Runs without asking** next to rules that Modify or Delete. Rules ask by default; an extension has to say otherwise in its manifest, and you see it here.

How rules work, exactly as for AI agents:

- a call is allowed when **any** rule covers its namespace, kind and action, and the cluster is one of the extension's clusters;
- if **any** covering rule asks before running, Sextant asks;
- objects that belong to **no namespace** (Nodes, Namespaces, PersistentVolumes, CRDs, …) are covered only by rules for **all namespaces**;
- an extension can never get **Exec / shell**: that action does not exist for extensions; it runs only the [commands](#permissions-and-consent) written in its manifest. Its port forwards never reach a node shell or a pod on the node's network, and it may have at most 8 at once.

**Secret values.** When an extension asks for Secret values, the window shows a warning box "Reads the values of Secrets" and the rule says "Can read the values of Secrets …" in the warning colour. Without that permission an extension still sees Secrets (names, keys, labels) but every value is empty, whatever else it may do. Allow it only if you trust the author.

**Install** grants **exactly** what the manifest asks for; there is no partial consent. If you do not agree with something, press **Cancel**: nothing is installed. Sextant decides every call against what you agreed to, never against the manifest, and an extension cannot change what it was granted: the list of extensions and their permissions in `settings.json` is written only by Sextant itself, when you install, consent, enable or remove.

**Problem rules.** When an extension has problem rules, the window lists the kinds they judge, and apart from them the kinds Sextant lists only to tell whether an object a rule names exists. A rule runs only in the clusters and namespaces where the extension may read its kind. An update whose rules judge another kind asks again. A rule about an object that is not there is never a problem while Sextant cannot tell: a list that is still loading, refused or cut short counts as "cannot tell".

**Commands.** When an extension has commands (since 0.29), the window lists each one with its title, its words as written (`{{osd}}` stands for a value the extension gives), the container and labels of the pod it runs in, and whether it **changes something**. A command runs only in the newest ready pod of those labels, in a namespace where the extension may read pods; never in a node shell or a debug copy, and never through a shell. A value is checked against its type (a whole number in a range, one of a list, a name) and put in as one word, so it cannot add words. A command that changes something asks you every time it runs, with the words it will run. An update that adds or changes a command asks again. Agree only if you are fine with what the commands print: the extension gets their output as it is.

**Status changes.** When an extension may change the status of some of its custom kinds (since 0.30), the window says "May change the status of: …". It works only where its rules also let it modify that kind; the status of Kubernetes' own kinds is never open to an extension.

**Masked values.** When an extension asks to see some kinds' secret fields masked (since 0.30.1), the window names those kinds: k3s and RKE2 node arguments and Helm chart values. Sextant gives it copies with every secret value replaced (`********`, `<hidden>`), computed before anything leaves Sextant; a value it cannot read safely stays empty. Without it, the extension sees those fields empty. AI agents never get the copies.

**Problem judges.** When the extension's backend decides some of its problems (since 0.30), the problem block lists the kinds it gets and the only fields of them it gets. While it decides, the backend can reach neither the clusters nor the network, and nothing of it is written to the activity log; a decision that fails or takes too long gives no problem.

**Services.** When an extension sends requests to Services inside a cluster (since 0.30), the window lists each Service by name and port, and the Secret keys Sextant may put into its requests. A request goes only to a Service listed there, only in namespaces where the extension may read and port-forward to Services, through a port forward of Sextant's own. A session token Sextant takes from an answer stays in Sextant until you disconnect. A value of a Secret key listed there is put into a request by Sextant itself (a key of any other Secret only with **Secret values** there); the extension sees neither the token nor the value. The activity log keeps the method and path, never the query, body or answer. What a Service answers reaches the extension, with the values of any Kubernetes Secret in it removed. When a Service needs a sign-in, Sextant asks in its own dialog: what you type goes only to that Service, and **Remember for this cluster** keeps it in your system's keyring.

**Tools for AI agents.** When an extension offers tools to AI agents (since 0.30), the window lists them. Agents get them only after you tick the extension under **Tools of extensions for agents** in **Settings → AI agents (MCP)**. Whatever a tool does in a cluster needs both the extension's permissions and the agent's own access there, and asks you when either asks.

**Metric queries.** When an extension has metric queries, the window lists each one with its title and the query word for word. Agree only if you are fine with what they read: a Prometheus-compatible source may answer with series of any namespace, including namespaces where the extension may not read objects. An update that adds or changes a query asks again. The activity log records each query's id and values, never its answer.

**Permissions** in the extension's row shows what you allowed (and, for a paused extension, what it asks for now).

## Backends

An extension may have a **backend**: a WebAssembly program in its package that runs outside the window, when the extension's own pages call it. Sextant runs it in a sandbox:

- it reaches clusters only through Sextant, with **the extension's permissions** (the same rules, confirmations and activity log as its pages);
- it reaches the network only at the **hosts listed** in the consent window, over HTTPS; Sextant refuses any other host, any address inside your network or on your computer, and every request is written to the activity log (method, host and path, never the query string);
- it has **no files, no environment variables and no sockets**, and nothing it does survives a call except the extension's own small storage;
- each call is limited to 10 seconds and 64 MB of memory; at most 4 run at once; a backend that fails three times in a row is paused until you **Reload** the extension.

The consent window shows a backend in its own block: **Runs its own code outside the window**, the hosts it may call, and the credentials it asks for. An update that adds a backend, a host or a credential brings the consent window back.

**Credentials.** A backend may ask for credentials, such as an API token for the service it talks to. Enter them under **Credentials** in the extension's row: values are kept in your system's keyring, only this extension's backend can read them, and Sextant never shows them again (the form says **Entered** or **Not entered**). **Remove** deletes one; removing the extension deletes all of them.

**Backend log** in the row shows what the backend wrote, and its failures.

Neither AI agents nor other extensions can call a backend.

## Confirmations

When a call needs your approval, Sextant shows **An extension asks to act** in its window, the same dialog AI agents use. A window that is minimized or hidden in the tray (see [Settings](Settings#the-tray-icon-and-closing-the-window)) is brought back and focused first:

![An extension asks to patch a Widget](images/extension-confirm.png)

- **Extension**: `Extension <name>`; **Cluster**; **Action**: what it wants to do and the API method (for example "Patch a resource `resources.patch`"); **Target**: the object (for example `Widget sextant-demo/demo-widget`); **Details**: the patch or the first lines of the YAML, and the list of objects for a YAML with several documents.
- **Allow** runs it; **Deny** refuses it.
- Without an answer in **2 minutes** (the countdown "Denied automatically in …") it counts as denied.
- Requests wait in a queue, one dialog at a time ("N more requests are waiting").
- After you press **Allow**, Sextant checks the extension and its permissions once more: if you disabled or removed it meanwhile, the call is still refused.
- Reloading or closing the window declines whatever is waiting.

The extension gets a `denied` error when you deny or do not answer, and can show you why (since 0.30 the error's reason tells your "no", `declined`, from a refusal by its rules).

**One-click actions.** An action whose change is written in its manifest (since 0.30) asks in the same dialog, with the object's kind, name and how many objects, and Sextant sends exactly the change shown. A change of several objects under one confirmation stops at the first one that fails.

**Links and sign-in.** **Open a link?** shows the whole address an extension wants to open in your browser; nothing opens unless you press **Open**, every time. **Sign in to …** is Sextant's own dialog for a Service an extension talks to; see [Services](#permissions-and-consent).

## Activity log

Every call an extension makes to a cluster is recorded. **Extension activity** in Settings → Extensions shows all of them (with a filter by extension); **Activity** in an extension's row shows only that one.

![Extension activity](images/extension-activity.png)

| Column | Meaning |
|---|---|
| Time | When the call came |
| Extension | `Extension <name>` |
| Cluster | The cluster it was about (empty for `clusters.list`) |
| Method | The API method, such as `resources.list` or `resources.patch` |
| Target | What it was about, such as `Pod in namespace default` or `Widget sextant-demo/demo-widget`; for a command, its title, namespace and the words it ran |
| Decision | **Allowed** (the rules allow it without asking), **Denied** (no rule covers it, or the extension is not active), **Approved by you**, **Declined by you**, **No answer** |
| Result | `ok`, or the error code (`denied`, `notFound`, `forbidden`, …) |
| Took | How long it took |

The log keeps summaries only: no Secret values, no YAML, no log lines; long texts are cut. It holds the last **2000** calls in `extensions-audit.jsonl` in Sextant's data folder. **Clear** (with a confirmation) deletes it. The extension's own data (`storage`) is not a cluster call and is not logged. The log stays after an extension is removed.

## Manage extensions

Each installed extension has a row in **Settings → Extensions** with its icon, name, version, where it came from (**File …**, a GitHub link, or **Folder …**), its description and its state:

| State | Meaning |
|---|---|
| **Active** | Enabled and within what you allowed: it shows and works |
| **Disabled** | You switched it off |
| **Needs your approval** | A development folder asks for more than you allowed: paused |
| **Failed** | Its manifest or files cannot be read; the row says why |

A development folder also has the badge **Development**.

The buttons:

- **Enable** / **Disable**: a disabled extension shows nothing, its files are not served, and every call it makes is refused.
- **Permissions**: what you allowed.
- **Reload**: reads the manifest again and reloads the extension's frames.
- **Activity**: its activity log.
- **Remove** (with a confirmation): removes the extension, its installed files and the data it stored. Your clusters are not changed. A development folder itself is not deleted.

An extension's settings section, if it has one, is shown under its row while it is active.

### When an extension goes away

When you disable or remove an extension, or it gets paused, everything it added disappears at once: sidebar items, details sections and tabs, actions, columns and dock buttons; its open action windows and dock tabs close, and if one of its pages was open, Sextant shows the cluster overview instead. Its running watches stop, its port forwards and sessions with Services end, and a change it is still waiting to have confirmed is refused even if you press **Allow**.

### Updates

To update, install the new version the same way: a file or a GitHub link with the same extension id. The consent window says **Update …?**, shows **Replaces the installed version …** and either:

- **New permissions**: this version asks for more than you allowed before; read the permissions again. **Update** grants what the new version asks for;
- **Same permissions**: it asks for nothing new.

An update keeps your **Enable** / **Disable** choice; the old version's files are deleted. A package installed from a file can be updated from a GitHub link and the other way round, but a development folder and an installed package cannot replace each other: remove the one before installing the other. A development folder can be loaded again only from the same path.

### Paused extensions

When the manifest in a development folder starts asking for more than you allowed, the extension stops (its contributions disappear and its calls are refused), and Sextant says so:

![A development folder asks for more permissions and is paused](images/extension-paused.png)

**Review permissions** (in the notice or in the row) opens the consent window with what it asks for now; **Install** there grants it and the extension runs again. A manifest that asks for less than you allowed keeps running with what you allowed; load the folder again to grant exactly what it asks for now.

## Security

- **Isolation.** Each view of an extension is an `<iframe>` with `sandbox="allow-scripts allow-forms allow-popups-to-escape-sandbox"` and **without** `allow-same-origin`: its origin is opaque, so it cannot reach Sextant's window, its commands (Tauri IPC), its storage or cookies. It talks to Sextant only by messages, and Sextant accepts messages only from that frame's own window; anything malformed is ignored.
- **No network.** The extension's files are served by Sextant itself (`sextant-ext://<id>/…`; on Windows `http://sextant-ext.localhost/<id>/…`) with the policy `default-src 'none'; script-src <base> 'unsafe-inline'; style-src <base> 'unsafe-inline'; img-src <base> data:; font-src <base> data:; connect-src 'none'; form-action 'none'; sandbox allow-scripts allow-forms allow-popups-to-escape-sandbox`, where `<base>` is the extension's own address (`sextant-ext://<id>/`, on Windows `http://sextant-ext.localhost/<id>/`): no requests anywhere, no scripts, styles or images from the internet or from another extension, and forms cannot be sent anywhere. Only the extension's own files are served, and only while it is active.
- **Checks in Sextant's core.** The window passes a call on; the check is made in Rust, on every call, against what you granted and the extension's current state. Secret values are removed from objects before they leave Sextant. Node shell pods are never changed or deleted by an extension; if Sextant cannot read a pod to make sure, it refuses.
- **No code for contributions.** Menu items, buttons, columns and sections come from the manifest; Sextant registers them without running the extension.
- **A failure stays inside.** If an extension's page throws an error, its place shows "Extension failed: … · Reload"; the rest of Sextant keeps working.
- **Signed in the catalog.** A package from the catalog must be signed by the publisher's key the catalog lists, and an update by the key you installed with. Packages from a file, a link or a folder are not signed; when such a package uses the id of a catalog extension, the consent window says so. Install extensions from people you trust, and read the permissions: they are the real limit of what an extension can do.
- **Backends in a sandbox.** A backend is WebAssembly run by [wasmtime](https://wasmtime.dev) with nothing linked but Sextant's interface: no files, environment or sockets; HTTPS only to the hosts you agreed to, checked on every resolved address.

## Limits

| What | Limit |
|---|---|
| Package | 2000 files, 50 MB unpacked; a package file up to 58 MB |
| Download from a GitHub release | 20 MB, 60 seconds |
| `sextant-extension.json` | 512 KB (256 KB before 0.30) |
| A checked package waits for consent | 10 minutes |
| Development folder | looked at every second |
| An extension's own data (`storage`) | 1 MB in all |
| Watches open at once | 32 per page of an extension |
| Objects in one list | 500 by default, 5000 at most |
| Log lines in one read | 200 by default, 2000 at most |
| Reads from the cluster | 30 seconds each |
| Changes (patch, delete) | 30 seconds each; applying YAML 30 seconds per document |
| Confirmation | 2 minutes, then denied |
| Notice (`ui.notify`) | 500 characters, shown for 8 seconds, at most 4 at once |
| Activity log | the last 2000 calls |
| Backend component | 16 MB |
| One backend call | 10 seconds, 64 MB of memory, 1 MB of parameters and of answer |
| Backend calls at once | 4 per extension |
| One HTTPS request of a backend | 30 seconds, 8 MB of answer |
| Catalog list | read at most once an hour (unless you Refresh), 2 MB |
| Problem rules | 20 per extension, on at most 10 kinds; with `sextantApi` 4, 60 on at most 30 kinds; with `sextantApi` 5, 100 on at most 30 kinds |
| Problem judges | 5 per extension, 10 kinds each; 10 seconds per decision |
| Kinds in a section of its own | 30 per extension, in up to 10 sections |
| Port forwards an extension starts | 8 at once |
| Services | 10 per extension; a request of up to 1 MB, an answer of up to 8 MB within 30 seconds |
| Tools for AI agents | 10 per extension |
| Cluster menu items | 10 per extension |
| An action without a window | 2 minutes |
| A link to open | 2048 characters, `http` or `https`, no user or password |
| Metric queries | 20 per extension; an answer of at most 500 series, 1500 points per series and 8 MB; ranges up to 7 days |
| Commands | 20 per extension, 5 parameters each; 1 to 60 seconds per run (30 by default); 256 KB of output and of errors per run |
| Objects read in one call (`resources.getMany`) | 50 |
| Translations | 30 languages of 300 texts each |

## Where the files are

In Sextant's data folder (see [[Settings]] for its place on your system):

| Path | What it holds |
|---|---|
| `extensions/<id>/<version>/` | Installed extensions (not development folders, which run where they are) |
| `extensions-data/<id>.json` | Each extension's own data; deleted with the extension |
| `extensions-audit.jsonl` | The extension activity log |
| `extensions-pending/` | Packages waiting for consent; emptied when Sextant starts |
| `extensions-compiled/<id>/` | Backends compiled at install |
| `extension-catalog/index.json` | The catalog's list as last read |

The list of installed extensions, where each came from, whether it is enabled and what you granted are in `settings.json` (`extensions`), in the settings folder.

## Troubleshooting

| What you see | What to do |
|---|---|
| "This package cannot be installed" with `sextant-extension.json: <field>: …` | The manifest is wrong at that field; tell the author (or see [Writing extensions](Writing-extensions#the-manifest)). |
| "extension API N is not supported; this Sextant supports 1 to 4" | The extension needs a newer Sextant. |
| "sextant-extension.json must be at the top of the package, not in a folder inside it" | The archive has an extra folder level; the author must pack the folder's content. |
| "The package is not safe to install: …" | A symbolic link, `..` or another unsafe path in the package. |
| "Another extension with this id is already installed" | It is installed from another kind of source (a folder or a package); remove it first. |
| "This is not a link to a file in a GitHub release." | Use the link of the release asset (`…/releases/download/<tag>/<file>`), not of the release page. |
| "The download took too long" / "The file could not be downloaded" | Check your connection and the link, or download the file and use **Install from file…**. |
| "This install is no longer available" | More than 10 minutes passed since the check; choose the package again. |
| The extension is **Failed** | Its files are missing or damaged ("install it again"), or a development folder's manifest is broken; the row says which. |
| "The publisher's key changed in the catalog" | Remove the extension and install it again from the catalog, if you trust the new key. |
| "The package of … is not signed with the publisher's key" | The download is not the publisher's package; do not install it, and tell the catalog's maintainers. |
| "The backend failed three times in a row and is paused" | **Reload** the extension; if it stays, look at its **Backend log** and tell the author. |
| The extension is **Needs your approval** | **Review permissions**, see [Paused extensions](#paused-extensions). |
| "Extension failed: …" in place of its content | An error inside the extension; **Reload**. If it stays, tell the author with the message. |
| The extension says Sextant denied something | It asks for something you did not allow, or you declined it. Its row's **Permissions** shows what you allowed; a wider grant comes only with a version (or folder) that asks for it. |
| Its pages or buttons are gone | It is disabled, paused, failed or removed: see its row in Settings → Extensions. |
