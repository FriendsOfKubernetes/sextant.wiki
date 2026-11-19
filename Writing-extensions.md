# Writing extensions

This page is for authors. An extension is a folder (or a `.sextant-ext` archive of it) with a manifest, `sextant-extension.json`, and a web page: HTML, JavaScript and CSS. The manifest says what the extension adds to Sextant and what it may do in clusters; the page runs in an isolated frame and talks to Sextant by messages. How users install and control extensions is on [Extensions](Extensions).

The SDK lives in the Sextant repository, in [`sdk/`](https://github.com/FriendsOfKubernetes/sextant/tree/main/sdk): the package `@sextant/extension-sdk` (types, the client for the frame, the theme helper, a test host), the command `sextant-ext` (build, pack, check), a template and examples. It is not published to npm; you use it from a checkout of the repository.

> **Use the SDK build.** It bundles your TypeScript and puts the scripts and styles inside the HTML page. A hand-written page may also load its own files with `<script src>` and `<link rel="stylesheet">` — only from its own package.

Contents: [Quick start](#quick-start) · [The package](#the-package) · [The manifest](#the-manifest) · [Contributions](#contributions) · [Translations](#translations) · [Views and the context](#views-and-the-context) · [The API](#the-api) · [Watching objects](#watching-objects) · [Errors](#errors) · [Theme and language](#theme-and-language) · [The UI kit](#the-ui-kit) · [Storage](#storage) · [A backend](#a-backend) · [Permissions and confirmations](#permissions-and-confirmations) · [Development mode and debugging](#development-mode-and-debugging) · [Testing](#testing) · [Packaging and publishing](#packaging-and-publishing) · [Publishing to the catalog](#publishing-to-the-catalog) · [API versions](#api-versions-and-compatibility) · [The wire protocol](#the-wire-protocol) · [Example: hello-page](#example-hello-page) · [Example: crd-view](#example-crd-view) · [Sextant's own extensions](#sextants-own-extensions) · [A full extension: Rook Ceph](#a-full-extension-rook-ceph)

## Quick start

You need a checkout of the Sextant repository and Node.js 22 or newer (see [Building from source](Building-from-source)); `npm ci` at the root of the checkout installs what the SDK uses (Vite, TypeScript, Vitest).

The template, [`sdk/template`](https://github.com/FriendsOfKubernetes/sextant/tree/main/sdk/template), is an extension with one page:

```
sdk/template/
├── sextant-extension.json   the manifest
├── index.html               the page every view opens
├── package.json             build, pack, typecheck, test scripts
├── tsconfig.json
└── src/
    ├── main.ts              connects to Sextant and draws the page
    ├── hello.ts             the page itself
    └── hello.test.ts        a test against the SDK's test host
```

Build it and load it into Sextant:

```sh
npm ci
npm run sdk:build -- sdk/template          # writes sdk/template/dist/
```

In Sextant: **Settings → Extensions → Load unpacked folder…**, choose `sdk/template/dist`, and **Install**. A section **Hello** appears in the cluster's sidebar with the page **Hello**; it shows the cluster and the theme, and its button shows a notice. Change `src/hello.ts`, build again, and Sextant reloads the page within a second.

To start a project of your own, copy `sdk/template` anywhere and point its dependency at the SDK of your checkout:

```json
"devDependencies": {
  "@sextant/extension-sdk": "file:/path/to/sextant/sdk",
  …
}
```

Then, in your project:

```sh
npm install
npm run build        # sextant-ext build .            → dist/
npm test             # vitest with jsdom
npm run typecheck    # tsc --noEmit
npm run pack         # build, then sextant-ext pack dist → <id>-<version>.sextant-ext
```

Give the extension its own `id`, `name`, `author` and `description` in `sextant-extension.json` (the template's id is `example.hello`). The `$schema` line of the template points to the schema by a path inside the repository; in a copy, fix the path or remove the line (Sextant ignores it).

## The package

A package is a folder with `sextant-extension.json` at its top, the HTML file named by `entry`, and whatever that page loads:

```
dist/
├── sextant-extension.json
└── index.html          (the SDK build puts the JavaScript and CSS inside it)
```

Rules (checked by Sextant at install and by `sextant-ext pack`):

- at most **2000** files and **50 MB** in all; the manifest at most **512 KB** (256 KB before Sextant 0.30);
- plain relative paths only: no `..`, no absolute paths, no `\` `:` `*` `?` `"` `<` `>` `|`, no names ending with `.` or a space, no Windows device names (`nul`, `con.txt`, `com1`, …), no two names that differ only by case, no symbolic links;
- entries whose name starts with `.` and `node_modules` folders are left out of a package and never served;
- the files are served by Sextant at `sextant-ext://<id>/<path>` (Windows: `http://sextant-ext.localhost/<id>/<path>`), with `Content-Type` by extension (`.html`, `.js`, `.mjs`, `.css`, `.json`, `.svg`, `.png`, `.jpg`, `.gif`, `.webp`, `.avif`, `.ico`, `.woff`, `.woff2`, `.ttf`, `.otf`, `.txt`, `.md`; anything else is `application/octet-stream`) and never cached;
- every response carries the content policy `default-src 'none'; script-src <base> 'unsafe-inline'; style-src <base> 'unsafe-inline'; img-src <base> data:; font-src <base> data:; connect-src 'none'; form-action 'none'; sandbox allow-scripts allow-forms allow-popups-to-escape-sandbox`, where `<base>` is the extension's own address (`sextant-ext://<id>/`, on Windows `http://sextant-ext.localhost/<id>/`): no network at all (`fetch`, `XMLHttpRequest` and WebSockets fail), no scripts, styles, images or fonts from elsewhere. Images and fonts may be `data:` URLs (the SDK build turns small ones, up to 64 KB, into `data:` URLs).

## The manifest

`sextant-extension.json` is checked strictly against a JSON schema, [`crates/sextant-core/src/extensions/manifest.schema.json`](https://github.com/FriendsOfKubernetes/sextant/blob/main/crates/sextant-core/src/extensions/manifest.schema.json): any unknown field or wrong value refuses the install with the path of the field, for example

```
sextant-extension.json: contributes.pages[0].id: …
```

Check a manifest without installing it: `node sdk/scripts/cli.mjs check <folder or manifest>` (in a project: `npx sextant-ext check .`). An example with every top-level field:

```json
{
  "$schema": "https://raw.githubusercontent.com/FriendsOfKubernetes/sextant/main/crates/sextant-core/src/extensions/manifest.schema.json",
  "id": "acme.widgets",
  "name": "Widgets",
  "version": "1.2.0",
  "description": "Pages and actions for Acme's Widget resources.",
  "author": "Acme platform team",
  "sextantApi": 1,
  "entry": "index.html",
  "icon": "customResource",
  "permissions": {
    "clusters": { "type": "all" },
    "rules": [
      {
        "namespaces": { "type": "all" },
        "kinds": { "type": "only", "kinds": [{ "group": "acme.example.com", "kind": "Widget" }] },
        "actions": ["read", "modify"]
      }
    ]
  },
  "contributes": {
    "pages": [{ "id": "board", "title": "Widget board", "section": "customResources" }]
  }
}
```

| Field | Required | Rules |
|---|---|---|
| `$schema` | no | Any string (up to 2048 characters); lets an editor find the schema; Sextant ignores it. |
| `id` | yes | 3–64 characters: lowercase letters, digits, `.` and `-`; starts with a letter or digit, does not end with `.`, no `..`, not a Windows device name. Unique: it names the extension's folder, its data and its contributions. |
| `name` | yes | 1–80 characters, not only spaces. Shown in the list, the consent window, confirmations and the log. |
| `version` | yes | A [semantic version](https://semver.org): `1.2.0`, `1.2.0-beta.1`, `1.2.0+build.5` (up to 64 characters). |
| `description` | yes | Up to 500 characters (may be empty). |
| `author` | yes | 1–100 characters, not only spaces. |
| `sextantApi` | yes | The major version of the extension API: `1`; `2` for [problem rules](#problems), [metric queries](#metricqueries) and [translations](#translations) (since Sextant 0.28); `3` for [section counters](#sectionbadges), rules across objects and [commands](#commands) (since Sextant 0.29); `4` for listed [kinds](#listed-kinds), own [sections](#sections), computed [columns](#columns), action conditions and fixed patches, [menu items](#menuitems), [cluster settings](#clustersettings), [services](#services), [agent tools](#agenttools), [problem judges](#problemjudges), status patches and port forwards (since Sextant 0.30); `5` for the additions in [API 5](#what-api-5-adds) (since Sextant 0.30.1); `6` for the additions in [API 6](#what-api-6-adds) (since Sextant 0.30.5). |
| `entry` | yes | The HTML file (`.html` or `.htm`) every view opens, relative to the package root, such as `index.html` or `app/index.html`; up to 255 characters; no part may start with `.` or be `node_modules`. Must be in the package. |
| `icon` | no | A name of Sextant's icon set (letters, digits and `-`, starting with a letter, up to 40), such as `customResource`, `pod`, `deployment`, `workloads`, `config`, `network`, `storage`, `overview`, `scale`, `logs`. The names are those of [`src/components/icons.tsx`](https://github.com/FriendsOfKubernetes/sextant/blob/main/src/components/icons.tsx); an unknown name shows the default icon. |
| `permissions` | yes | What the extension may do in clusters, see below. |
| `contributes` | yes | What it adds, see [Contributions](#contributions); may be `{}`. |
| `translations` | no | Its texts in other languages, see [Translations](#translations). |

Sextant fills what may be left out: contribution lists default to empty, `confirm` of a rule to `true`, `danger` and `multiple` of an action to `false`.

### permissions

```json
"permissions": {
  "clusters": { "type": "only", "names": ["kind-sextant-test", "staging"] },
  "rules": [
    {
      "namespaces": { "type": "only", "namespaces": ["team-a"] },
      "kinds": { "type": "only", "kinds": [{ "group": "", "kind": "ConfigMap" }, { "group": "apps", "kind": "Deployment" }] },
      "actions": ["read", "modify"],
      "confirm": true
    },
    {
      "namespaces": { "type": "all" },
      "kinds": { "type": "all" },
      "actions": ["read"]
    }
  ]
}
```

| Field | Rules |
|---|---|
| `clusters` | `{"type": "all"}`, or `{"type": "only", "names": [...]}` with up to 100 kubeconfig **context names** (unique, not blank). A name covers every context with that name from every kubeconfig source of the user. `{"type": "only", "names": []}` reaches no cluster. |
| `rules` | Up to 100 rules. An empty list gives no access to any cluster data (the extension can still list its clusters, show pages and use its storage). |
| `rules[].namespaces` | `{"type": "all"}` or `{"type": "only", "namespaces": [...]}` (1–100 names, up to 63 characters each). Objects without a namespace (Nodes, Namespaces, CRDs, …) are covered only by `all`. |
| `rules[].kinds` | `{"type": "all"}` or `{"type": "only", "kinds": [{"group", "kind"}, ...]}` (1–100). `group` is the API group without a version, `""` for the core group (`Pod`, `ConfigMap`, `Secret`, …); kinds are compared ignoring case. |
| `rules[].actions` | 1 or more of `read`, `modify`, `delete`, `logs`, `secretValues`, `portForward`, no repeats. `portForward` (since Sextant 0.30, `sextantApi: 4`) covers [port forwards](#portforward) to the Pods and Services the rule names, and, with `read`, [requests to services](#service). |
| `rules[].confirm` | Ask the user before every `modify` and `delete` the rule allows. Default `true`; reads, logs and Secret values are never asked about. |
| `readGroups` | Up to 10 patterns `*.<domain>`, such as `*.cluster.x-k8s.io`: `read` on every kind of the API groups under that domain, in every namespace. Only domains of custom resources, never Kubernetes' own (`k8s.io`, `kubernetes.io`). Since Sextant 0.30, `sextantApi: 4`. |
| `statusPatches` | Up to 20 kinds whose `status` subresource the extension may patch where a rule allows `modify` (see [resources.patch](#resourcespatch)). Custom resources only: a group with a dot that is not Kubernetes' own, no wildcards. Since Sextant 0.30, `sextantApi: 4`. |
| `maskedSecrets` | Some of `{"group": "", "kind": "Node"}`, `{"group": "helm.cattle.io", "kind": "HelmChart"}`, `{"group": "helm.cattle.io", "kind": "HelmChartConfig"}`: the extension gets [masked copies](#masked-copies-of-inline-secrets) of their inline secret fields instead of empty texts. Since Sextant 0.30.1, `sextantApi: 5`. |

A call is allowed when any rule covers it; it asks when any covering rule has `confirm: true`. The user grants exactly what the manifest asks for, at install (see [Permissions and consent](Extensions#permissions-and-consent)).

## Contributions

All titles are 1–80 characters (not only spaces) and shown as written; ids are 1–40 characters of lowercase letters, digits and `-`, unique among contributions of the same type. A kind in `kinds` is `{"group": "", "kind": "Pod"}` as in rules. Every contribution shows the extension's `entry` page with `?view=<view>&id=<contribution id>` in its URL; the page learns the same from the [context](#views-and-the-context). Inside Sextant a contribution's id becomes `ext:<extension id>:<id>`.

Since Sextant 0.30, `sextantApi: 4` adds contributions that need no extension code at all: [kinds](#listed-kinds) listed with Sextant's own tables, own [sections](#sections), computed [columns](#columns), actions that send a fixed patch, and [problem rules](#problems) that read more. Sextant's own Flux, Argo CD and Argo Rollouts extensions, which replaced its built-in views, are built on them.

### pages

A sidebar item that opens a page filling the main area (view `page`). Up to 50.

```json
"pages": [
  { "id": "board", "title": "Widget board", "section": "customResources", "icon": "customResource", "order": 5 },
  { "id": "report", "title": "Weekly report", "section": "acme", "sectionTitle": "Acme" }
]
```

| Field | Rules |
|---|---|
| `id`, `title` | As above. |
| `section` | One of Sextant's sections, `cluster`, `nodes`, `workloads`, `config`, `network`, `gatewayApi`, `storage`, `namespaces`, `events`, `helm`, `accessControl`, `volumeSnapshots`, `customResources`, or a section of the extension's own (a letter, then letters, digits and `-`, up to 40). `gatewayApi` and `volumeSnapshots` show only while the cluster serves one of their kinds. Own sections come after Sextant's, unless [`sections`](#sections) places them. Before Sextant 0.30 the list also had `flux` and `argocd`: they are now the sections of Sextant's own Flux and Argo CD extensions, which keep their old places. |
| `sectionTitle` | The header of an own section (the first page that gives one wins); without it the section id is shown. Ignored for Sextant's sections. |
| `icon` | Icon of the item; default: the extension's `icon`, else the default icon. |
| `order` | −10000 to 10000, default 0; smaller comes first among the section's items. |

### detailsSections

A section or a tab in the details panel of objects of the named kinds (view `details`). Up to 50.

```json
"detailsSections": [
  { "id": "summary", "title": "Widget summary", "kinds": [{ "group": "demo.sextant.dev", "kind": "Widget" }], "placement": "section" },
  { "id": "history", "title": "History", "kinds": [{ "group": "apps", "kind": "Deployment" }], "placement": "tab", "order": 10 }
]
```

- `placement: "section"`: a section with the title as its header, among Sextant's sections (default `order` 50: after the conditions, before the YAML). The frame is as tall as the page asks (the SDK does it for you; 120 px until the first `resize`, at most 5000 px).
- `placement: "tab"`: the details panel gets a tab bar, **Overview** (Sextant's sections) plus one tab per such contribution; the frame fills the tab.
- `kinds`: 1–100 kinds. `order`: −10000 to 10000.

Since Sextant 0.30 (`sextantApi: 4`):

| Field | Meaning |
|---|---|
| `kinds` | May also be one pattern: `{"group": "*", "kind": "*"}` alone (every kind), `{"group": "*.*", "kind": "*"}` (every kind of a custom resource group) or `{"group": "*.<domain>", "kind": "*"}` (every kind of the groups under that domain). Not with `when`. |
| `when` | A [condition](#problems) on the shown object; the section or tab shows only where it holds. Only conditions that read the object itself (no `missing`, `related`, `judged`, …). |
| `heading` | `false`: a section without a visible heading; the title stays its accessible name. Sections only. |
| `startHidden` | The section stays hidden until its frame calls `ui.setHidden(false)`. Sections only. |
| `certificate` | `{"secretNamePath": ".spec.secretName"}`: instead of a frame, Sextant's own TLS certificate view of the Secret named at that path, in the object's namespace. Sections only, kinds named one by one. |

The context's `selection` holds the shown object (an `ObjectRef`) and `resourceVersion` its `metadata.resourceVersion`, which changes whenever the object changes: read the object again with `resources.get` (or watch it).

![A details section of the crd-view example](images/extension-details-section.png)

### actions

A button in the details panel and an item in the table's row menu for objects of the named kinds. Running it opens a window with the extension's page (view `action`); `ui.close()` closes it. Up to 50.

```json
"actions": [
  { "id": "scale", "title": "Scale widget", "icon": "scale", "kinds": [{ "group": "demo.sextant.dev", "kind": "Widget" }] },
  { "id": "purge", "title": "Purge", "kinds": [{ "group": "", "kind": "ConfigMap" }], "danger": true, "multiple": true }
]
```

- `danger: true` shows it in red; `multiple: true` offers it when several rows are selected (otherwise only for one object).
- The context's `selection` holds the objects it runs on.

Since Sextant 0.30 (`sextantApi: 4`) an action can say where it applies and run without a window:

```json
{
  "id": "suspend", "title": "Suspend", "icon": "suspend",
  "kinds": [{ "group": "kustomize.toolkit.fluxcd.io", "kind": "Kustomization" }],
  "when": { "type": "not", "of": { "type": "equals", "path": ".spec.suspend", "value": true } },
  "whyNot": "Already suspended.",
  "placement": "primary",
  "patch": { "spec": { "suspend": true } },
  "ask": { "title": "Suspend {{kind}} {{name}}?", "text": "Flux stops reconciling {{kind}} {{name}} until it is resumed.", "confirm": "Suspend" }
}
```

| Field | Meaning |
|---|---|
| `when` | A [condition](#problems) on each object; the action is offered only where it holds. Only conditions that read the object itself (no `missing`, `related`, `enteredWithin`, `judged`, …). It only shows or hides the action: every call the action then makes is still checked. |
| `whyNot` | Why it is not offered where `when` does not hold (up to 200 characters); shown when only some selected rows can take it. Only with `when`. |
| `placement` | `primary`: a button of the details bar, but only on kinds of the extension's own section ([`kinds`](#listed-kinds)); elsewhere it stays in the menu. `more` (default): the **Actions** menu. |
| `requiresKinds` | 1–5 kinds the cluster must serve for the action to be offered. |
| `patch` | A merge patch (at most 4 KiB) that Sextant sends itself to each selected object, without opening a frame: no extension code runs. Its only placeholder is a whole string value `{{now}}` (the time, RFC 3339); keys hold no placeholder and never name `sextant.dev/values-hidden`. It goes as one [`resources.patchMany`](#resourcespatchmany) per 50 objects in the extension's name, so the permissions decide it and the rules' `confirm` asks as for any patch. |
| `ask` | With `patch`: Sextant's own question before it is sent, listing the objects: `title`, `text` (up to 300 characters) and the button `confirm` (up to 40). They may hold `{{count}}`, and on an action that is not `multiple` also `{{kind}}`, `{{namespace}}` and `{{name}}` of the object. |
| `done` | With `patch`: the notice once every object got it (up to 200 characters). |
| `headless` | `true`: the action's frame runs out of sight, with the context and calls a window's frame has. It ends with `ui.close()` and tells the user with `ui.notify`; a run longer than 2 minutes is ended with a notice. Not with `patch`. |

![The window of the "Scale widget" action](images/extension-action.png)

### columns

A column in the table of one kind, read from each object; no extension code runs. Up to 100 (50 before Sextant 0.30). A column has a `jsonPath`, or, since Sextant 0.30, is [computed](#computed-columns) from field paths.

```json
"columns": [
  { "kind": { "group": "demo.sextant.dev", "kind": "Widget" }, "id": "generation", "title": "Generation", "jsonPath": ".metadata.generation", "after": "Replicas" },
  { "kind": { "group": "", "kind": "Pod" }, "id": "ready", "title": "Ready cond.", "jsonPath": ".status.conditions[?(@.type==\"Ready\")].status" }
]
```

- `jsonPath` (up to 500 characters) is the JSONPath subset of CRD printer columns: `.spec.size`, `.items[0].name`, `.items[*].name`, `.metadata.labels['app\.kubernetes\.io/name']`, `.status.conditions[?(@.type=="Ready")].status`; `{…}` and a leading `$` are accepted. A path that does not parse refuses the install; a path that finds nothing shows an empty cell; several values are joined.
- `after`: the title of the column it goes after (compared ignoring case); at the end when it is missing or not found.

![The "Generation" column](images/extension-column.png)

#### Computed columns

Since Sextant 0.30 (`sextantApi: 4`) a column may read [field paths](#problems) instead of a JSONPath, and say how the value is shown, sorted and filtered:

```json
{
  "kind": { "group": "source.toolkit.fluxcd.io", "kind": "GitRepository" },
  "id": "suspended", "title": "Suspended", "afterColumn": "namespace",
  "paths": [".spec.suspend"],
  "cases": [
    { "when": { "type": "equals", "path": ".spec.suspend", "value": true }, "text": "Yes", "tone": "warning" },
    { "when": { "type": "not", "of": { "type": "equals", "path": ".spec.suspend", "value": true } }, "text": "No", "tone": "neutral" }
  ]
}
```

| Field | Meaning |
|---|---|
| `paths` | 1–8 field paths; the first with a value gives the cell. Not with `jsonPath`. A path may end in `\|sum`, `\|count`, `\|min`, `\|max`, `\|quantity` or `\|daysLeft` to read a list's sum, a list's length, its smallest or largest value, a Kubernetes quantity, or the days until a time. |
| `format` | `text` (default), `number`, `age` (a time), `duration` (from the time to `endPaths`, else now), `ratio` (the value over `totalPaths`; with the whole there, a missing value is 0), `list` (a list's scalars, joined in the UI language), `firstPlus` (a list's first item and `+N`), `count`, `sum`, `entries` (a map's `key=value` pairs), `cpu`, `bytes` (quantities, sorted by amount), `dateTime`. |
| `endPaths`, `totalPaths` | 1–8 paths: the end of a `duration`, the whole of a `ratio`. |
| `tones` | A tone per shown value: `ok`, `warning`, `error`, `neutral` or `muted` (up to 20 values). |
| `tooltipPaths` | 1–8 paths; the first with a value is the cell's tooltip. |
| `cases` | Up to 20 `{when, text, …}`: the text of the first case whose [condition](#problems) holds is shown instead of the value. `text` (up to 200 characters, may be empty for a blank cell) may hold up to 5 `{{<field path>}}` placeholders; a case whose placeholder has no value does not hold, so cases can try several places in turn. Each case may have a `tone`, a `tooltip` (up to 300 characters, placeholders too, with `tooltipOr` as fallbacks), a `value` the column sorts and filters by while it holds, and `pluralBy` + `textForms` to pick the text by a number's CLDR plural form. |
| `lookup` | `{list, index, field}`: `field` of the item of `list` that the number at `index` names; with `nearestBefore: true`, else the nearest earlier item that has it; else `orElse`. Read before `paths`. |
| `valueText` | How a `text` or `number` value is written, with the one placeholder `{{value}}`, such as `{{value}}%`. |
| `items` | For a `list`/`firstPlus` column: each item written by the first of up to 10 `cases` that holds on the item (`{{.}}` is the item, `{{$.metadata.name}}` the object). |
| `separator`, `sorted`, `joinPaths`, `listTooltip` | For list columns: what joins the texts (1–5 characters), items in the UI language's order, every path's items instead of the first path's, no hover text of its own. |
| `filterBy`, `searchBy` | `"value"`: a text column with `cases` is filtered or searched by the cases' values, not the translated texts. |
| `afterColumn` | The id of the column it goes after: Sextant's `name`, `namespace`, `age`, or one of the extension's own column ids. Unlike `after` it is the same in every language. |
| `width` | `<n>px` (40–600) or `minmax(<n>px, <m>fr)` (`m` from 0.5 to 5). |

The texts of cases, tooltips and `valueText` are translated like other texts and keep exactly the English placeholders.

### dockActions

A button in the dock bar, after Sextant's own, that opens a dock tab with the extension's page (view `dock`); pressing it again brings the same tab forward, and `ui.close()` closes it. Up to 20.

```json
"dockActions": [{ "id": "console", "title": "Widget console", "icon": "logs" }]
```

Without `icon` the button shows its title. The context's `clusterId` is the cluster shown in the window.

### settings

A section of the extension in **Settings → Extensions**, under its row (view `settings`, contribution id `settings`). The frame is as tall as its content.

```json
"settings": { "title": "Widgets" }
```

`clusterId` in its context is the cluster shown in the window, or `null`.

### problems

Rules that put problems of the extension's kinds on the **Problems** page, into the sidebar counter and into notifications (since Sextant 0.28, `sextantApi: 2`). Sextant evaluates them itself, on the watches it keeps anyway: no code of the extension runs for them, in a frame or a backend (only a [problem judge](#problemjudges), when a rule asks for one). Up to 20 rules over at most 10 kinds; with `sextantApi: 4`, 60 rules over 30 kinds.

```json
"problems": [
  {
    "id": "health-error",
    "title": "Ceph health error",
    "kind": { "group": "ceph.rook.io", "kind": "CephCluster" },
    "when": { "type": "equals", "path": ".status.ceph.health", "value": "HEALTH_ERR" },
    "since": ".status.ceph.lastChanged",
    "graceMinutes": 0,
    "message": "Ceph reports {{.status.ceph.health}}: {{.status.message}}"
  }
]
```

| Field | Required | |
|---|---|---|
| `id` | yes | Unique among the rules. |
| `title` | yes | Shown as the problem's reason; unique among the rules. |
| `kind` | yes | One kind, `group` (`""` for the core group) and `kind`, no version. |
| `when` | yes | The condition, below. |
| `since` | no | A field holding an RFC 3339 time: when the state began. Without it, a `condition` gives its `lastTransitionTime`, otherwise the problem counts from when Sextant first saw it. |
| `graceMinutes` | no | The problem counts only this long after it began, 0–1440. Default `0`. |
| `notify` | no | `false` lists the problem without a notification. Default `true`. |
| `toldThroughOwner` | no | `true`: the problem is not told while the object's controller (its owner reference with `controller: true`) has a problem of this extension's rules, so a failing ReplicaSet's pods are told through it (since Sextant 0.29, `sextantApi: 3`). Default `false`. |
| `newestPer` | no | A label key: of the objects of one namespace with the same value of this label, only the newest (by `creationTimestamp`) can have the problem, as "only the latest failed Build of a BuildConfig". An object without the label is judged alone (since Sextant 0.29, `sextantApi: 3`). |
| `message` | yes | Up to 300 characters with at most 5 placeholders `{{<path>}}`, each replaced by the string, number or boolean at that path (clipped to 1000 characters, 100 before Sextant 0.30; anything else shows nothing). The filled message is cut at 1200 characters. URIs in it lose their credentials, query and fragment. See [placeholders](#placeholders) for what else a placeholder may hold. |

**Conditions**, by `type`:

| `type` | Holds when |
|---|---|
| `equals` (`path`, `value`) | the value at `path` is `value`: a string, number or boolean, compared by type (`"3"` is not `3`) |
| `in` (`path`, `values`) | the value is one of up to 20 `values` |
| `exists` / `absent` (`path`) | the path holds a value / holds nothing or `null` |
| `condition` (`conditionType`, `status`, optional `reason`) | an entry of `.status.conditions` of that type has `status` (`True`, `False`, `Unknown`) and `reason` |
| `above` / `below` (`path`, `value`) | the value is a number (or text that reads as one) above / below `value` |
| `olderThan` (`path`, `minutes`) | the time at `path` is more than `minutes` ago; the problem counts from that moment |
| `missing` (`path`, `kind`) | the text at `path` names no object of `kind` (`group` and `kind`): in the object's namespace, or in the cluster for a kind without namespaces. Since Sextant 0.29, `sextantApi: 3`; alone or inside `all`, never inside `any`; never a `Secret` (from `sextantApi: 4` a Secret is looked up by name only). With `sextantApi: 4`, `path` may read a list (`[*]`): `namePath` and `namespacePath` read each item's reference and `itemWhen` picks the items that count; the message's `{{missing}}` names what was not found. |
| `all` / `any` (`of`) | all / any of up to 10 conditions; nested at most 3 deep, 20 conditions per rule (6 deep and 40 conditions with `sextantApi: 4`) |

Since Sextant 0.30 (`sextantApi: 4`):

| `type` | Holds when |
|---|---|
| `not` (`of`) | `of` does not hold. Around a condition that holds only from a time on (`olderThan`), it holds until that time, so "failed in the last day" ends by itself. Never around `missing`. |
| `same` (`path`, `otherPath`) | both are the same scalar; a number and a text that reads as it (`3` and `"3"`) are the same; two missing values are not |
| `atLeast` (`path`, `otherPath`, optional `offset`, `addPaths`) | the number at `path` (plus up to 3 `addPaths`) is at least the one at `otherPath` plus `offset`; a list counts as its length |
| `contains` / `startsWith` / `endsWith` (`path`, `values`) | the text holds / begins with / ends with one of up to 20 values; `ignoreCase: true` compares in any case (also on `equals` and `in`) |
| `expiring` (`path`) | the time is not yet past and no further away than the user's certificate warning days (Settings → Notifications) |
| `enteredWithin` (`minutes`) | the object entered the rule's `source.labelSelector` less than `minutes` ago (1–10080), as Sextant saw it; never for objects already there when the list was first read. Only in rules with a `source.labelSelector`. |
| `related` (`path`, `kind`, `when`) | the text at `path` names an object of `kind` (looked up as `missing` does) for which `when` holds |
| `relatedBy` (`kind`, `pairs`, `when`) | an object of `kind` in the namespace has, for 1–4 `{theirs, ours}` pairs, the same text as this object, and `when` holds for it |
| `selectsNone` (`kind`, `selector`, optional `anyNamespacesPath`, `namespacesPath`) | the label selector at `selector` picks no object of `kind` in the namespaces it covers |
| `judged` (`judge`, `fact`, optional `each`) | the latest answer of the extension's [problem judge](#problemjudges) gives that fact for the object; `each: true` (as the rule's whole `when`) makes one problem per fact given |

`exists` takes `nonEmpty: true` (an empty text counts as nothing) and `olderThan` takes `orUnreadable: true` (a value that is no time holds at once). `related`, `relatedBy`, `selectsNone` and `judged` are never inside `any` or `not`, as `missing` (an `any` of only `missing` and `related` is allowed); their `when` reads no time. A compared path (`equals`, `in`, `above`, `below`, `same`, `atLeast`) may end in `|sum`, `|count`, `|min`, `|max`, `|quantity` or `|daysLeft`.

**Across objects.** `missing`, `toldThroughOwner` and `newestPer` look at other objects, which Sextant lists for the rule. What it cannot tell is never a problem: a list that is still loading, failed, was capped at 5000 objects, or is of a namespace or kind the extension may not read, means "cannot tell". So a `missing` problem appears only once the looked-up kind is read in full there. A looked-up kind counts among the rules' kinds (10, or 30 with `sextantApi: 4`) and is shown on the install screen: "Sextant also lists objects of these kinds".

```json
{
  "id": "queue-missing",
  "title": "ClusterQueue missing",
  "kind": { "group": "kueue.x-k8s.io", "kind": "LocalQueue" },
  "when": { "type": "missing", "path": ".spec.clusterQueue", "kind": { "group": "kueue.x-k8s.io", "kind": "ClusterQueue" } },
  "message": "{{.spec.clusterQueue}} does not exist"
}
```

**Paths** are field paths, not JSONPath: `.status.phase`, `.status.items[0].name`, `.metadata.labels["app.kubernetes.io/name"]`. Since Sextant 0.30 a step may also pick entries of a list, or values of a map in key order:

- `[type="Ready"]`: the first entry whose field `type` is the text `Ready`; several pairs, `[type="Suspend",phase="Running"]`, must all match (up to 12). A field may be nested (`connector.state`) and end in `!` for "not this value" (`[type!="Ready"]`). Values are compared as text, so `"true"` matches a boolean.
- `[<lastTransitionTime]`, or a last part `,<field` after the pairs: the matching entry with the smallest value there.
- `[*]`, or a last part `,*`: every (matching) entry, as a list.

The same grammar is read by columns, rules, conditions and placeholders alike. A path is refused when the manifest is read if it points into a Secret's `data` or `stringData`, or to secret material another kind carries inline (an OpenShift Route's `spec.tls.key`, a k3s HelmChart's values, …). This applies in `when`, `since` and placeholders alike.

**More rule fields** (since Sextant 0.30, `sextantApi: 4`):

```json
{
  "id": "failed",
  "title": "Workflow failed",
  "kind": { "group": "argoproj.io", "kind": "Workflow" },
  "source": { "labelSelector": "workflows.argoproj.io/phase in (Failed,Error)", "metadataOnly": true },
  "when": { "type": "all", "of": [
    { "type": "in", "path": ".metadata.labels[\"workflows.argoproj.io/phase\"]", "values": ["Failed", "Error"] },
    { "type": "enteredWithin", "minutes": 1440 }
  ] },
  "reason": "{{.metadata.labels[\"workflows.argoproj.io/phase\"]}}",
  "message": "The workflow ended {{.metadata.labels[\"workflows.argoproj.io/phase\"]}}.",
  "group": "failed",
  "notifyAs": ".metadata.labels[\"workflows.argoproj.io/cron-workflow\"]"
}
```

| Field | Meaning |
|---|---|
| `source` | Which objects of the kind the rules see: `labelSelector` (a Kubernetes label selector: `key`, `!key`, `=`, `==`, `!=`, `in`, `notin`), `fieldSelector` (fields the API server selects the kind by, such as `status.phase=Pending` on Pods), `metadataOnly: true` (only `metadata` is watched, so every path of the rule is under `.metadata` and `condition` is refused), `maxObjects` (1–20 000, default 5000). Every rule of a kind has the same source, so one watch serves them. |
| `reason` | The problem's reason, from the object: up to 200 characters with up to 5 placeholders, not translated (it is a code), cut to 100 characters; the title when it comes out empty (or `reasonOr`). |
| `group` | Rules with the same group notify once per object for all of them. |
| `notifyAs` | A path; when the object has a value there, notifications are about `<kind>/<namespace>/<value>` instead of the object, so the runs of one owner notify as one. |
| `category` | The id of one of [`problemCategories`](#problemcategories). |
| `kindsFrom` | Instead of `kind`: the kinds read at run time from up to 20 definition objects (`kind`, `groupPath`, `kindPaths`, `max`), such as the kinds a Crossplane XRD defines. |
| `toldThroughReferrer` | Not told while an object of the same kind that names this one in its list at `path` holds `when`. |
| `newestBy` | With `newestPer`: the number that ranks newest instead of the creation time. |
| `sinceOr`, `sinceUnit` | More paths tried when `since` gives no time; `seconds` when they hold seconds since 1970. |
| `stamp`, `notifyAgainOn` | 1–4 paths: when their values change, the problem counts as first seen now, or notifies again. |
| `about` | The object the problem is about when it is not the judged one: its kind (written out, or read with `apiVersionPath` and `kindPath`), `namePath`, `namespacePath` or `clusterScoped`. |
| `pluralBy`, `messageForms` | The message by the CLDR plural form of the number at `pluralBy`; `message` is the `other` form. |

`contributes.narrowLookups` (up to 20 kinds) lists kinds the rules only look up (with `missing`, `related`, `relatedBy`, `selectsNone`): Sextant then lists them only in the namespaces the judged objects' references name, not in every namespace.

#### Placeholders

A `{{…}}` in a message, a `reason` or a column's case text is a field path, filled from the object. Since Sextant 0.30 it may also be:

- several paths tried in turn, `{{.message ?? .reason}}`, the last one may be a number or a quoted text: `{{.status.updated ?? 0}}`;
- paths added before `|sum` or `|count` (`{{.a + .b|sum}}`), or multiplied with ` * ` before `|product`;
- a path with up to two filters: `lower`, `firstLine`, `lastSegment`, `list`, `join`, `count`, `sum`, `keys`, `unique`, `countAll`, `selector`, `product`, `cpu`, `bytes`, `daysLeft`, `ruleHosts`, `clip:<1–1000>`, `after:<marker>`, `fqdn:<namespace path>`;
- in a rule's message, `{{missing}}` (what a `missing` of a list did not find), `{{found}}` (what `related` or `relatedBy` found) and `{{fact:<name>}}` (a text a [problem judge](#problemjudges) gave).

**Where they run.** On the install (and update) screen the user sees which kinds the rules judge or look up and agrees to them; an update that judges or looks up another kind asks again. A rule runs only in clusters and namespaces where the extension's permissions allow `read` on its kind; a cluster-scoped kind runs only where it may be read in all namespaces. The problems form a category of their own, named after the extension, after Sextant's categories on the Problems page; the user can turn its notifications off in **Settings → Notifications**. AI agents get extension problems only when the user turns that on for the extension (Settings → AI agents (MCP) → "Problems of extensions for agents", since Sextant 0.29), and then only for objects they may read. Disabling or removing the extension removes them at once.

### metricQueries

Prometheus-compatible queries the extension may run by id with [`metrics.query`](#metricsquery) (since Sextant 0.28, `sextantApi: 2`). The extension never sends PromQL. The queries are fixed in the manifest, signed with the package and shown word for word on the install screen; a call names a query and gives a value for each of its parameters. Up to 20 queries.

```json
"metricQueries": [
  {
    "id": "write-rate",
    "title": "OSD write rate",
    "query": "sum by (ceph_daemon) (rate(ceph_osd_op_w_in_bytes{namespace=\"{{namespace}}\"}[{{window}}]))",
    "params": [
      { "name": "namespace", "type": "namespace" },
      { "name": "window", "type": "duration" }
    ],
    "range": { "maxHours": 24 }
  }
]
```

| Field | Required | |
|---|---|---|
| `id` | yes | Unique among the queries; what `metrics.query` names. |
| `title` | yes | What it reads; shown on the install screen. |
| `query` | yes | PromQL, up to 2000 characters, with `{{name}}` placeholders of `params` (no spaces inside the braces); no `#` comments. |
| `params` | no | Up to 5 `{name, type}`; every parameter is used in the query. |
| `range` | no | `{maxHours}`, 1–168: the query may also run over a range of up to that many hours back. Without it, instant queries only. |

**Parameter types.** Sextant checks every value and puts it in itself:

| `type` | Value | Where in the query |
|---|---|---|
| `namespace` | a namespace name (DNS-1123 label) | inside a `"…"` string |
| `name` | an object name (DNS-1123 subdomain) | inside a `"…"` string |
| `labelValue` | up to 256 characters without control characters | inside a `"…"` string |
| `duration` | `1m`, `2m`, `5m`, `10m`, `15m`, `30m`, `1h`, `2h`, `6h`, `12h`, `1d` or `7d` | outside strings (`[{{window}}]`) |

A value inside a string is escaped there, so a quote or backslash never ends the string; after `=~` or `!~` it is matched literally (`osd.0` matches only `osd.0`). When the manifest is read, Sextant refuses:
- a placeholder in the wrong place;
- a placeholder in a `'…'` or `` `…` `` string;
- a placeholder of no parameter;
- a parameter the query does not use.

**Where they run.** The user agrees to the queries on the install screen, which says that Prometheus may answer with data of any namespace — also of namespaces where the extension may not read objects. An update that adds or changes a query asks again. A query runs in the clusters the extension's `clusters` covers, against the cluster's Prometheus-compatible source: the Prometheus or VictoriaMetrics Sextant found, or the one set in the cluster's settings (**Metrics** tab). It is reached through the API server's service proxy. AI agents never get it.

### sectionBadges

A counter on a sidebar section of the extension's own: the number of objects with active problems of its [problem rules](#problems), shown on the section's header as Sextant's own sections show theirs (since Sextant 0.29, `sextantApi: 3`). Sextant counts them from the same rules, on the same watches, as the Problems page; no code of the extension runs for it.

```json
"pages": [
  { "id": "widgets", "title": "Widgets", "section": "demoWidgets", "sectionTitle": "Demo widgets" }
],
"problems": [ { "id": "scaled-to-zero", … } ],
"sectionBadges": [ { "section": "demoWidgets" } ]
```

| Field | Required | Meaning |
|---|---|---|
| `section` | yes | A section of the extension's own: one of its pages (or, since Sextant 0.30, [listed kinds](#listed-kinds)) with this `section` has a `sectionTitle`, or [`sections`](#sections) gives it a `title`. One counter per section. |
| `rules` | no | The ids of the problem rules it counts; left out, every rule. |
| `label` | no | The counter's tooltip and accessible label by CLDR plural form (`zero`, `one`, `two`, `few`, `many`, `other`; `other` required), each with `{{count}}` once: `{"one": "{{count}} certificate needs attention", "other": "{{count}} certificates need attention"}`. Since Sextant 0.30, `sextantApi: 4`. |
| `count` | no | `objects` (default): each object with an active problem once; `problems`: every active problem. Since Sextant 0.30, `sextantApi: 4`. |

Up to 10 counters, and only with `contributes.problems`. A counter on one of Sextant's own sections (`workloads`, `storage`, …) or on a section another extension already counts is not shown. The [crd-view example](#example-crd-view) has one.

### commands

Programs the extension may run in a container, by id, with `exec.run` (since Sextant 0.29, `sextantApi: 3`). The extension never sends a command line: the words are fixed here, signed with the package and shown word for word on the install screen, and a call gives only a value for each parameter. Up to 20 commands.

```json
"commands": [
  {
    "id": "osd-out",
    "title": "Mark an OSD out",
    "target": { "labelSelector": "app=rook-ceph-tools", "container": "rook-ceph-tools" },
    "argv": ["ceph", "osd", "out", "{{osd}}"],
    "params": [{ "name": "osd", "type": "int", "min": 0, "max": 9999 }],
    "changes": true
  }
]
```

| Field | Required | |
|---|---|---|
| `id`, `title` | yes | As other contributions; the title is shown at install and when Sextant asks. |
| `target` | yes | `labelSelector` (`key=value` pairs separated by commas) and `container`: the command runs in that container of the newest ready pod with those labels in the namespace the call names. |
| `argv` | yes | The program and its arguments, 1–32 words. The program is a word; any other word may be exactly `{{name}}` of a parameter, replaced by its value as one whole argument. There is no shell: `\|`, `;`, `$(…)` and spaces are never read. |
| `params` | no | Up to 5: `{ "name", "type": "int" }` (optional `min`, `max`), `{ "name", "type": "enum", "values": [...] }`, or `{ "name", "type": "name" }` (an object name). Each is used in `argv`. |
| `changes` | no | `true`: it changes something, and Sextant asks the user every time it runs, showing the filled words. Default `false`: it only reads and runs without asking. |
| `timeoutSeconds` | no | How long Sextant waits, 1–60. Default 30. |

The extension also needs `read` on Pods in the namespaces where it runs commands: that is how it finds the pod. Node shell pods and debug copies are never chosen. An update that adds or changes a command asks the user again. The activity log keeps each run (the command and its values), never its output.

### Listed kinds

`contributes.kinds`: kinds listed in a sidebar section of the extension's own, with Sextant's own tables, details panel, filters and actions, instead of under **Custom resources** (since Sextant 0.30, `sextantApi: 4`). No code of the extension runs for the table; add [columns](#columns) and [actions](#actions) to it. Up to 30.

```json
"kinds": [
  { "group": "argoproj.io", "kind": "Application", "section": "argocd", "sectionTitle": "Argo CD", "title": "Applications",
    "icon": "argoApplication", "order": 10, "printerColumns": false, "aliases": ["app", "apps"], "searchByDefault": true }
]
```

| Field | Required | Meaning |
|---|---|---|
| `group`, `kind` | yes | The kind. Not the core group, no wildcards; each kind once. |
| `section` | yes | A section of the extension's own: this entry, another listed kind or a page with this section has a `sectionTitle`, or [`sections`](#sections) gives it a `title`. |
| `sectionTitle` | no | The section's header. |
| `title` | no | The table's title in the sidebar; the kind's name without it. |
| `icon`, `order` | no | As for [pages](#pages). |
| `printerColumns` | no | `false`: the CRD's own printer columns are left out of the table. Default `true`. |
| `aliases` | no | Up to 5 short names (1–20 lowercase letters, digits and `-`) that the command palette takes as a kind prefix (`app web`); one Sextant already uses is ignored. |
| `searchByDefault` | no | `true`: the command palette searches the kind without a prefix, after Sextant's own kinds. |
| `problemWhen` | no | What **Only problems** shows for this kind: the objects this [condition](#problems) holds for, instead of those with an active problem of the rules. A condition that reads the object only. |

A kind the cluster does not serve is not listed, and the section's pages show only while one of its kinds is served. A kind Sextant describes itself keeps its own place; when several extensions list a kind, the one with the smallest id wins. Without `problemWhen`, **Only problems** shows the objects the extension's [rules](#problems) find.

### sections

Describes a sidebar section of the extension's own: a title, an icon on its header, and its place (since Sextant 0.30, `sextantApi: 4`). Up to 10.

```json
"sections": [{ "section": "acmeWidgets", "title": "Acme widgets", "icon": "customResource", "after": "workloads" }]
```

| Field | Required | Meaning |
|---|---|---|
| `section` | yes | The section's id, as pages and kinds name it; a `title` here makes it the extension's own. |
| `title` | no | Its header. |
| `icon` | no | An icon shown on its header. |
| `after` | no | The section it comes right after: one of Sextant's sections, or a section of Sextant's own extensions (`certManager`, `flux`, `argocd`, `crossplane`, …), behind the sections already placed there. Without it the section comes after Sextant's. |

A section of Sextant's is never described by an extension.

### menuItems

Items of Sextant's menus that open the extension's window (since Sextant 0.30, `sextantApi: 4`). Up to 10.

```json
"menuItems": [{ "id": "install", "title": "Install Widgets…", "icon": "download", "menu": "cluster" }]
```

`menu` is `cluster`, a cluster's context menu: the item comes after Sextant's own items there. A click opens the extension's page in a window (view `action`, the item's id as `contribution`), with that cluster as `clusterId` and no selection; `ui.close()` closes it. The install screen lists the items.

### clusterSettings

A tab of the extension's in a cluster's settings (since Sextant 0.30, `sextantApi: 4`).

```json
"clusterSettings": { "title": "Widgets" }
```

The tab shows the extension's page with view `settings` and contribution `clusterSettings`; `clusterId` in its context is that cluster. Keep what the user sets in [storage](#storage), under keys of your own per cluster.

### services

Services inside a cluster the extension may send HTTP requests to with [`service.request`](#service), through a port forward of Sextant's own (since Sextant 0.30, `sextantApi: 4`). The user agrees to each one word for word at install; an update that changes one asks again. Up to 10.

```json
"services": [
  {
    "id": "argocd-server",
    "title": "Argo CD API (argocd-server, HTTPS)",
    "labelSelector": "app.kubernetes.io/name=argocd-server",
    "port": "https",
    "scheme": "https",
    "secrets": [{ "name": "argocd-initial-admin-secret", "key": "password" }],
    "signIn": { "fields": [{ "id": "username", "label": "User" }, { "id": "password", "label": "Password", "secret": true }] }
  }
]
```

| Field | Required | Meaning |
|---|---|---|
| `id`, `title` | yes | As other contributions; the title is shown at install. |
| `name` or `labelSelector` | one of them | The Service's name, or a label selector that picks exactly one Service in the namespace a request names (none is `notFound`, several a `conflict`). |
| `port` | yes | The Service's port: a number (1–65535) or its name. |
| `scheme` | yes | `https` or `http`. For `https` Sextant skips the certificate check, which is safe only because the connection goes to its own forward on 127.0.0.1; it never falls back to plain HTTP. |
| `secrets` | no | Up to 5 Secret keys the service may receive, agreed to with it: `{name, key}`, or `{labelSelector, key}` for every Secret of the namespace the selector picks. A request uses them as a body value `{{secret:<name>/<key>}}` or as `auth: "secret:<name>/<key>"`; Sextant puts the value in, and the extension never sees it. |
| `signIn` | no | `{fields: [{id, label, secret?}]}` (1–5): what the user types to sign in, in Sextant's own dialog ([`ui.signIn`](#ui)); `secret: true` hides it while typed. A request uses a field as a body value `{{signIn:<field>}}` or as `auth: "signIn:<field>"`. |

Requests need `read` and `portForward` on Services in the namespace. Answers lose the values of any Kubernetes Secret inside them. The activity log keeps the method, the service and the path, never the query, body or answer.

### agentTools

Tools that AI agents get in Sextant's [MCP server](MCP-server), answered by the extension's [backend](#a-backend) (since Sextant 0.30, `sextantApi: 4`, needs a `backend`). Up to 10.

```json
"agentTools": [
  {
    "id": "sync",
    "title": "Sync",
    "description": "Starts a sync of an Argo CD Application, as `argocd app sync` does.",
    "readOnly": false,
    "inputSchema": {
      "type": "object",
      "additionalProperties": false,
      "required": ["cluster", "namespace", "name"],
      "properties": {
        "cluster": { "type": "string", "description": "The cluster id from list_clusters." },
        "namespace": { "type": "string", "maxLength": 253 },
        "name": { "type": "string", "maxLength": 253 }
      }
    }
  }
]
```

| Field | Required | Meaning |
|---|---|---|
| `id`, `title` | yes | The MCP name is `ext_<extension id, dots as _>__<id>` and must fit 64 characters. The title is translated. |
| `description` | yes | What the agent reads to choose the tool, up to 1000 characters; not translated. |
| `inputSchema` | yes | The arguments' JSON Schema: an object, at most 4 deep and 8 KiB, with only `type`, `description`, `properties`, `required`, `additionalProperties` (a boolean), `items`, `enum`, `minimum`, `maximum`, `minLength`, `maxLength`, `minItems`, `maxItems`. |
| `readOnly` | no | `true`: it only reads. Default `false`. |

The user agrees to the tools at install, then lets agents have them in **Settings → AI agents (MCP)**; nothing is offered by default. A call runs the backend's method `agentTool:<id>` with the agent's arguments, and what it returns is the answer. Every call the backend makes meanwhile is decided twice: against the extension's permissions and against the agent's own access rules in that cluster, so an agent never gets more through an extension. Sextant asks the user when either asks, naming the agent and the extension.

### problemJudges

Problems that the extension's backend decides, for what rules cannot say (since Sextant 0.30, `sextantApi: 4`, needs a `backend`). The manifest declares what a judge reads and which facts it may answer; a rule's [`judged`](#problems) condition turns a fact into a problem. See [problem judges](#problem-judges) for the backend's side. Up to 5.

```json
"problemJudges": [
  {
    "id": "same-selector",
    "reads": [{ "kind": { "group": "", "kind": "Service" }, "paths": [".spec.selector"] }],
    "facts": [{ "id": "shared", "values": ["other"] }]
  }
],
"problems": [
  {
    "id": "shared-selector",
    "title": "Same selector",
    "kind": { "group": "", "kind": "Service" },
    "when": { "type": "judged", "judge": "same-selector", "fact": "shared" },
    "message": "Selects the same pods as the Service {{fact:other}}."
  }
]
```

| Field | Required | Meaning |
|---|---|---|
| `id` | yes | What `judged` names. Some rule must use the judge, and its rules belong to one problem category. |
| `reads` | yes | 1–10 kinds, each with 1–40 `paths`: the only fields of its objects the backend gets, besides name, namespace, uid and creation time. Never a Secret; paths are refused as a rule's are. `optional: true`: a kind the cluster may not serve gives no objects instead of "cannot tell"; `partial: true`: a kind read in only some namespaces still goes, and the judge is told where it was not read. |
| `facts` | yes | 1–20 facts, each `{id, values?}`; `values` names up to 5 texts a message shows as `{{fact:<name>}}`. |

The kinds a judge reads are agreed to with the rules' kinds, and the install screen says that the extension's code runs for them. A rule's kind must be one its judge reads.

### problemCategories

By default an extension's problems form one category named after the extension. Since Sextant 0.30 (`sextantApi: 4`), with `contributes.problems`:

```json
"problemsTitle": "Certificates",
"problemCategories": [{ "id": "workloads", "title": "Workloads waiting", "optIn": true }]
```

- `problemsTitle`: the title of the main category, instead of the extension's name.
- `problemCategories`: up to 5 more categories, each with `id`, `title` and `optIn` (`true`: off until the user turns it on). A rule joins one with `category`. These categories are never given to AI agents.

## Translations

Sextant's interface is in 14 languages; since Sextant 0.28 (`sextantApi: 2`) an extension can be too. Its texts come in two kinds, translated in two places.

**The manifest's texts** — what Sextant itself shows: the sidebar, the details panel, tables, the Problems page, notifications and the consent screen. They are translated in the manifest's `translations`:

```json
"translations": {
  "de": { "name": "Widgets", "pages.board.title": "Widget-Übersicht", "problems.scaled-to-zero.message": "{{.metadata.name}} verlangt {{.spec.replicas}} Replikate" },
  "pt-BR": { "pages.board.title": "Painel de widgets" }
}
```

- A language is a tag such as `de`, `pt-BR`, `zh-CN`, `zh-TW`, `sr-Latn` or `es-419`; at most 30 languages, 300 texts each. English is the manifest itself, so `en` is not a translation.
- The keys name texts of the manifest:

  | Key | Text |
  |---|---|
  | `name`, `description` | The extension's name and description |
  | `pages.<id>.title`, `pages.<id>.sectionTitle` | A page's title and its own section's header |
  | `detailsSections.<id>.title` | A details section's or tab's title |
  | `actions.<id>.title`, `columns.<id>.title`, `dockActions.<id>.title` | An action's, column's or dock button's title |
  | `settings.title` | The settings section's title |
  | `problems.<id>.title`, `problems.<id>.message` | A problem rule's title and message |
  | `metricQueries.<id>.title`, `commands.<id>.title` | A metric query's or command's title (never the query or the words) |
  | `backend.credentials.<id>.label` | A backend credential's label |
  | `actions.<id>.whyNot`, `actions.<id>.ask.title`, `actions.<id>.ask.text`, `actions.<id>.ask.confirm`, `actions.<id>.done` | An action's reason, question and notice (since Sextant 0.30) |
  | `columns.<id>.cases.<n>.text`, `columns.<id>.cases.<n>.tooltip`, `columns.<id>.cases.<n>.tooltipOr.<k>`, `columns.<id>.cases.<n>.textForms.<form>`, `columns.<id>.items.<n>.text`, `columns.<id>.valueText` | A computed column's texts; `<n>` is the case's place in its list |
  | `kinds.<n>.title`, `kinds.<n>.sectionTitle` | A listed kind's titles; `<n>` is its place in `kinds` |
  | `sections.<section>.title`, `menuItems.<id>.title`, `clusterSettings.title` | A section's, menu item's or cluster settings tab's title |
  | `services.<id>.title`, `services.<id>.signIn.<field>.label` | A service's title and its sign-in labels |
  | `agentTools.<id>.title` | An agent tool's title (never its description) |
  | `sectionBadges.<section>.label.<form>`, `problems.<id>.messageForms.<form>` | A counter's label or a message by plural form: every form the language needs |
  | `problemsTitle`, `problemCategories.<id>.title` | Problem category titles |

- Each translation keeps its text's limits: 80 characters for titles and labels, 500 for the description, 300 for a message. A message (and since Sextant 0.30 every text with placeholders: a case text, a tooltip, a question) keeps exactly the English text's `{{…}}` placeholders, in any order, so a translation never reads a field the English one does not. Rule titles stay unique in every language.
- Sextant shows the translation for its UI language, chosen as it chooses its own language: the exact tag, else the same language; Chinese by script, never the other one; any Portuguese gives `pt-BR`. A text that is not translated is shown in English. Ids, kinds, paths, permissions and metric queries are never translated.

**The page's own texts** are translated by the page. A frame has no network, so the catalogs are bundled with it. The SDK's `createI18n` picks the catalog for `context.language`:

```ts
import { createI18n, connect } from "@sextant/extension-sdk";
import en from "./locales/en.json";
import de from "./locales/de.json";
import ru from "./locales/ru.json";

const sextant = await connect();
const i18n = createI18n({ en, de, ru }, sextant.context.language);
i18n.t("pods", { count: 3 });                         // "pods_one" / "pods_other" in English, "_few"/"_many" in Russian
i18n.t("hello", { name: "Ceph" });                    // "Hello, {{name}}" → "Hello, Ceph"
i18n.formatNumber(1234.5);                            // also formatDateTime, formatList
```

- A catalog maps keys to texts. A key with plural forms has one entry per CLDR category of the language (`_one`, `_few`, `_many`, `_other`, …), as Sextant's own catalogs do. `t` picks the form for a numeric `count`.
- `{{name}}` is replaced by the value, and numbers are formatted in the language. A missing text falls back to English, then to the key.
- `matchLanguage(tags, available)` is Sextant's own choice of language, for a page that needs it.
- The context changes when the user switches the language (`onContextChange`, `onThemeChange`). Draw the page again in the new language.

`catalogProblems(catalogs)` checks catalogs in a test, by Sextant's own rules: English's keys and no others, the same placeholders, exactly each language's plural forms, and no empty text. It returns one line per problem:

```ts
import { catalogProblems } from "@sextant/extension-sdk";
it("has every text in every language", () => expect(catalogProblems({ en, de, ru })).toEqual([]));
```

[Rook Ceph](#a-full-extension-rook-ceph) is translated both ways into every language Sextant has.

## Views and the context

One HTML page serves every view; the context tells it where it is. With the SDK it is `sextant.context` after `connect()`, and `onContextChange` follows it.

| Field | Meaning |
|---|---|
| `apiVersion` | `1` |
| `extensionId` | The extension's id |
| `view` | `page`, `details`, `action`, `dock` or `settings`. A [menu item](#menuitems) and a [headless](#actions) action open `action`, a [cluster settings](#clustersettings) tab opens `settings` |
| `contribution` | The manifest id of the contribution shown (`settings` for the settings section, `clusterSettings` for the cluster settings tab) |
| `clusterId` | The cluster the frame is about; pass it as `clusterId` (the SDK does). `null` when none is open |
| `namespaces` | The namespaces selected in Sextant's namespace filter for that cluster; `null` for all namespaces (and when no cluster is open). Read-only: an extension cannot change the filter |
| `theme` | `light` or `dark` |
| `language` | The UI language, such as `en` |
| `tokens` | Sextant's CSS variables and their values (see [Theme and language](#theme-and-language)) |
| `selection` | Details: the shown object; action: the objects it runs on; otherwise empty. `ObjectRef`s only: `{kind: {group, version, kind}, namespace, name}` |
| `resourceVersion` | Details: the shown object's `metadata.resourceVersion`; otherwise `null` |

Since Sextant 0.30 the context may also have these fields; your code should work without them:

| Field | Meaning |
|---|---|
| `uid` | Details: the shown object's `metadata.uid`, once it is read |
| `blocks` | Details: which of the frame's blocks are open (`true`) or closed, by id (`*` for all), as Sextant remembers them (see `ui.setBlockOpen`) |
| `certExpiryDays` | How many days before a certificate's end Sextant warns (1–365, 14 by default), so a page warns as the problems do |
| `kindsVersion` | A number that changes when the kinds the cluster serves change (a CRD installed or removed): call `kinds` again then |
| `columnWidths` | The widths the user gave the columns of the extension's own tables, by table id and column id (see `ui.setColumnWidth`) |
| `texts` | Sextant's words for the SDK's controls in the UI language |

Sextant sends the context when the page says it is ready, and again whenever any of it changes (theme, language, cluster, namespace filter, selection, a changed object). Sextant never sends object data on its own: read objects through the API, which checks the extension's permissions.

A typical `main.ts`:

```ts
import { connect } from "@sextant/extension-sdk";

const sextant = await connect();
const root = document.getElementById("app")!;
switch (sextant.context.view) {
  case "details": showSummary(sextant, root); break;
  case "action": showScale(sextant, root); break;
  case "settings": showSettings(sextant, root); break;
  default: root.textContent = `Nothing to show in the ${sextant.context.view} view.`;
}
```

## The API

`connect(options?)` connects the page to Sextant and resolves with a `Sextant` object once the first context arrives (it fails with `timeout` after 10 seconds, or `invalid` when the page is not inside a Sextant frame). Options: `theme` (apply Sextant's theme, default `true`), `reportErrors` (report uncaught errors, default `true`), `autoResize` (default `true` for `details` and `settings`), `logFailures` (write failed calls to the console, default `true`), `connectTimeoutMs`, `timeoutMs` (answer timeout of reads, default 60 000), `changeTimeoutMs` (of apply, patch and delete, which may wait for the user, default 180 000). Every call also takes `{timeoutMs}` as its last argument.

Every call on a cluster takes an optional `clusterId` (default: the context's cluster). It may be a cluster id from `clusters.list` or a context name (when only one cluster has it). A cluster that is not connected is connected first, as if the user pressed Connect.

Methods, the permission each needs, and what they return:

| SDK | Method | Needs | Returns |
|---|---|---|---|
| `clusters.list()` | `clusters.list` | nothing (lists the clusters in the extension's `clusters`) | `[{id, name, context, server, state}]` |
| `kinds({clusterId?})` | `kinds` | the cluster | `ResourceKind[]`: the kinds the cluster serves that some rule names |
| `resources.list(params)` | `resources.list` | Read | `{items, truncated, namespaces?}` |
| `resources.get({ref})` | `resources.get` | Read | the object |
| `resources.watch(params, handlers)` | `resources.watch` | Read | a `Watch` (see [Watching objects](#watching-objects)) |
| `resources.apply({yaml})` | `resources.apply` | Modify, for every object | the `ObjectRef`s applied |
| `resources.create({yaml})` | `resources.create` | Modify on the object | its `ObjectRef` |
| `resources.patch({ref, patch, patchType, subresource?})` | `resources.patch` | Modify (and Secret values, see below; `statusPatches` for a status) | the object as saved |
| `resources.patchMany({items})` | `resources.patchMany` | Modify, for every object | `{items, sent}` |
| `resources.delete({ref})` | `resources.delete` | Delete | nothing |
| `resources.instantiate({ref})` | `resources.instantiate` | Modify | the `ObjectRef` it made |
| `logs.tail(params)` | `logs.tail` | Logs on the Pod | the log text |
| `secret.value({namespace, name, key})` | `secret.value` | Secret values on the Secret | the decoded value |
| `metrics.query({id, params?, range?})` | `metrics.query` | the query agreed to, the cluster | `{resultType, series, truncated}` |
| `exec.run({id, namespace, params?})` | `exec.run` | the command agreed to, Read on Pods | `{pod, stdout, stderr, exitCode, truncated, timedOut}` |
| `portForward.start(params)` / `list()` / `stop(id)` | `portForward.*` | Port forward on the Pod or Service | the forward / its forwards / nothing |
| `service.request(params)` | `service.request` | the service agreed to, Read and Port forward on Services | `{status, body, notSent?}` |
| `service.forget` / `secrets` / `signInState` | `service.*` | the service agreed to (`secrets`, `signInState`: Read on Services) | nothing / Secret names / `saved`, `session` or `none` |
| `storage.get(key)` / `set(key, value)` / `remove(key)` | `storage.*` | nothing | the value or `null` / nothing |
| `backend.call(method, params)` | `backend.call` | a `backend` in the manifest | the backend's answer |
| `ui.openDetails(ref)` | `ui.openDetails` | nothing | nothing |
| `ui.navigate(page, {closeDetails?})` | `ui.navigate` | nothing | nothing |
| `ui.notify(text)` | `ui.notify` | nothing | nothing |
| `ui.close({failed?})` | `ui.close` | nothing | nothing |
| `ui.openLogs(params)` | `ui.openLogs` | Logs on the Pods | nothing |
| `ui.openUrl(url)` | `ui.openUrl` | the user's yes, every time | `true` when opened |
| `ui.openCluster({host, port, node?})` | `ui.openCluster` | the user's choice | `{opened, found?}` |
| `ui.signIn({namespace, service})` | `ui.signIn` | a service with `signIn` | `true` once signed in |
| `ui.setHidden(hidden)`, `ui.revealSection(id)`, `ui.setBlockOpen(id, open)`, `ui.setColumnWidth(table, column, width)`, `ui.icon(name)` | `ui.*` | nothing | nothing (`ui.icon`: SVG markup or `null`) |
| `refreshContext()` | `context.get` | nothing | the context |
| `call(method, params)` | any of the above, by name | | |

"Needs" is checked for the cluster, namespace and kind of each object. Every method also needs the extension to be installed, enabled and not paused; otherwise it fails with `denied`. Parameters are read strictly: an unknown field is `invalid` (the SDK leaves out `undefined` fields).

### Kinds and objects

A kind is `{group?, version?, kind}`: `group` defaults to `""` (the core group); without `version` the version the cluster serves is used. An object (`ref`) is `{kind, namespace?, name}`; `namespace` is required for a namespaced kind and ignored for others. `ObjectRef`s from the context fit as they are.

### clusters.list

```ts
const clusters = await sextant.clusters.list();
// [{ id: "57a83729d8067720", name: "kind-sextant-test", context: "kind-sextant-test",
//    server: "https://127.0.0.1:41871", state: { state: "connected" } }]
```

`name` is the display name the user gave the cluster (its context name otherwise); `state` is `{state: "disconnected" | "connecting" | "connected"}` or `{state: "error", code, message}`. In the activity log this call has no cluster.

### kinds

```ts
const kinds = await sextant.kinds();   // [{ kindRef: {group, version, kind}, plural, namespaced, verbs, printerColumns }]
```

Only kinds some rule of the extension covers (all of them with `"kinds": {"type": "all"}`). `printerColumns` is always empty.

### resources.list

```ts
const { items, truncated, namespaces } = await sextant.resources.list({
  kind: { group: "apps", kind: "Deployment" },
  namespace: "team-a",              // optional
  labelSelector: "app=web",         // optional
  fieldSelector: "metadata.name=web", // optional
  limit: 100,                        // optional: default 500, at most 5000
});
```

Without `namespace`, the extension gets every namespace it may read: all of them when a rule for all namespaces covers the kind, otherwise each namespace its rules name, one after another, and `namespaces` says which. `truncated` is `true` when there was more than `limit`. Secrets come without their values.

### resources.get

```ts
const widget = await sextant.resources.get<Widget>({
  ref: { kind: { group: "demo.sextant.dev", kind: "Widget" }, namespace: "sextant-demo", name: "demo-widget" },
});
```

A Secret comes without its values (every value is `""` and the annotation `sextant.dev/values-hidden` is set); use `secret.value` for one value.

### resources.getMany

Up to 50 named objects in one call, read 4 at a time (since Sextant 0.29). Use it for chains of references (a claim to its composite to its managed resources) instead of one `get` per object.

```ts
const { items } = await sextant.resources.getMany({ refs: [refA, refB, refC] });
for (const item of items) {
  if ("object" in item) show(item.object);
  else console.warn(item.error.code, item.error.message); // a missing object is notFound
}
```

Each item answers its ref, in order. The objects are checked for `read` together, before any is read: if the extension may not read one of them, the whole call is `denied`, as that `get` would be. Objects come as `resources.get` gives them.

### resources.apply

```ts
const applied = await sextant.resources.apply({ yaml: "apiVersion: v1\nkind: ConfigMap\nmetadata:\n  name: settings\n  namespace: team-a\ndata:\n  mode: fast\n" });
// [{ kind: { group: "", version: "v1", kind: "ConfigMap" }, namespace: "team-a", name: "settings" }]
```

Server-side apply (field manager `sextant`) of one or more YAML documents (`---`). Every document is read and every object checked (Modify) before anything is sent, and the user is asked once for all of them when a rule says so; documents are then applied in order, each within 30 seconds. A Secret read through the API (with the `sextant.dev/values-hidden` annotation) is refused; pods of a node shell are refused.

### resources.create

```ts
const ref = await sextant.resources.create({ yaml: backupYaml });
```

Creates the one object of `yaml` and never changes one that exists: a name already taken fails with `conflict` (since Sextant 0.30). It needs Modify on the object, decided on the document as sent, and is sent once. Use it for anything that must be new: a Velero Backup or Restore, a snapshot.

### resources.patch

```ts
await sextant.resources.patch({
  ref,
  patch: { spec: { replicas: 3 } },
  patchType: "merge",          // "merge" (an object, RFC 7386) or "json" (a list of operations, RFC 6902)
});
```

A JSON patch must be a list whose operations each have a `path` (and `from`, where used) starting with `/`. On a core `Secret`, a JSON patch with operations other than `add`, `replace` and `remove` (such as `copy`, `move`, `test`) also needs **Secret values**, because it could read them. Pods of a node shell are never patched. The change is limited to 30 seconds.

**A status** (since Sextant 0.30, `sextantApi: 4`): with `subresource: "status"` the patch goes to the object's `status` subresource, as a controller writes it:

```ts
await sextant.resources.patch({ ref: rolloutRef, patch: { status: { abort: false } }, patchType: "merge", subresource: "status" });
```

The kind must be one of the manifest's `permissions.statusPatches` (otherwise `denied`), and it is decided as Modify on the object, with the usual confirmation. A kind that has no status subresource is `notFound` before the user is asked; any other `subresource` is `invalid`.

### resources.patchMany

```ts
const { items, sent } = await sextant.resources.patchMany({
  items: selection.map((ref) => ({ ref, patch: { spec: { suspend: true } }, patchType: "merge" })),
});
```

1–50 patches under one decision and one confirmation (since Sextant 0.30). Every item is checked before anything is sent, and the user is asked once for all of them when a rule says so. They are sent in order, and the first failure stops the rest. Each item of the answer is `{object}` or the `{error}` that stopped the call; `sent` counts the items sent. Items take `subresource: "status"` as `resources.patch` does.

### resources.delete

```ts
await sextant.resources.delete({ ref });
```

Limited to 30 seconds. Pods of a node shell are never deleted.

### resources.instantiate

```ts
const build = await sextant.resources.instantiate({ ref: { kind: { group: "build.openshift.io", kind: "BuildConfig" }, namespace, name } });
```

OpenShift's `oc start-build` of a BuildConfig, or `oc rollout latest` of a DeploymentConfig (since Sextant 0.30). Sextant builds the request from the name alone, asks as for any change (Modify), and answers the Build or ReplicationController it made. Nothing else is posted to a subresource.

### logs.tail

```ts
const text = await sextant.logs.tail({ namespace: "team-a", pod: "web-1", container: "app", lines: 500, previous: false });
```

The last `lines` lines (default 200, at most 2000) of a container (`container` may be left out for a pod with one container); `previous: true` reads the previous run of the container.

### secret.value

```ts
const password = await sextant.secret.value({ namespace: "team-a", name: "db", key: "password" });
```

One key of one Secret, decoded; needs a rule with `secretValues` covering Secrets in that namespace. Use it only when the user expects it: the consent window warns about this permission.

### metrics.query

```ts
const now = await sextant.metrics.query({ id: "write-rate", params: { namespace: "rook-ceph", window: "5m" } });
const day = await sextant.metrics.query({
  id: "write-rate",
  params: { namespace: "rook-ceph", window: "5m" },
  range: { minutes: 24 * 60, step: "5m" },
});
for (const s of day.series) console.log(s.labels.ceph_daemon, s.points); // [[unixSeconds, value | null], …]
```

Runs one of the manifest's [metric queries](#metricqueries). Without `range` it is an instant query now. With `range` it covers the last `minutes` (up to the query's `range.maxHours`), one point every `step` (`15s`, `30s`, `1m`, `5m`, `15m`, `30m` or `1h`), at most 1500 points.

The answer has:
- `resultType`: `vector`, `matrix` or `scalar` (a scalar is one series without labels);
- `series`: `{labels, points}`, each point `[unix seconds, value]`, with `null` for `NaN` and `±Inf`;
- `truncated`: more than 500 series came, and the rest were left out.

An answer over 8 MiB is an error. The other errors:
- `denied`: a query the user did not agree to;
- `invalid`: a value of the wrong type, an unknown parameter, or a range the query does not allow;
- `notFound`: no Prometheus-compatible source (none found, or turned off).

The activity log keeps the query id and the values, never the answer.

### exec.run

```ts
const out = await sextant.exec.run({ id: "osd-out", namespace: "rook-ceph", params: { osd: "3" } });
// { pod, stdout, stderr, exitCode, truncated, timedOut }
```

Runs a [command](#commands) of the manifest by id (since Sextant 0.29). A value its type refuses is `invalid` and nothing runs; an id the user did not agree to is `denied`; no ready pod with the labels is `notFound`; a command with `changes: true` the user declines is `denied`. stdout and stderr are cut at 256 KiB each (`truncated`); after the timeout Sextant stops waiting (`timedOut`, `exitCode: null`), though the process may go on in the container. A backend calls it as `host.exec.run`.

### portForward

```ts
const forward = await sextant.portForward.start({ namespace: "monitoring", kind: "Service", name: "grafana", port: 3000 });
// { id, cluster, target, remotePort, localPort, status, source, address: "127.0.0.1:41234" }
await sextant.portForward.stop(forward.id);
```

Port forwards to a Pod or Service (since Sextant 0.30, `sextantApi: 4`), with the `portForward` action of a rule covering it. `localPort` may be left out for a free port on 127.0.0.1; one in use is `portInUse`. The forwards show on Sextant's port-forward page as the extension's, where the user can stop them. `list()` gives only the extension's own, and `stop` stops only those. At most 8 at once. Never to a node shell pod or a pod on the node's network. They end when the extension is disabled, removed or given other permissions.

### service

```ts
const answer = await sextant.service.request({
  namespace: "argocd",
  service: "argocd-server",
  method: "POST",
  path: "/api/v1/session",
  body: { username: "{{signIn:username}}", password: "{{signIn:password}}" },
  capture: ".token",
});
if (answer.status === 401) await sextant.ui.signIn({ namespace: "argocd", service: "argocd-server" });
const apps = await sextant.service.request({ namespace: "argocd", service: "argocd-server", method: "GET", path: "/api/v1/applications", auth: "session" });
```

`service.request` sends one HTTP request to a [service of the manifest](#services) in `namespace` (since Sextant 0.30, `sextantApi: 4`). Frames and the extension's backend may call it; agents never directly.

- `method`: `GET`, `POST`, `PUT`, `PATCH` or `DELETE`. `path`: a plain absolute path of up to 2048 characters, without query, `#`, `.` or `..` segments. `query`: up to 50 parameters, encoded by Sextant. `body`: JSON, at most 1 MiB.
- A body string value that is exactly `{{secret:<name>/<key>}}` or `{{signIn:<field>}}` is filled in by Sextant with a Secret key the service may receive, or a field the user typed in `ui.signIn`.
- `auth`: `session` (the token a `capture` kept), `signIn:<field>` or `secret:<name>/<key>`, sent as the bearer token.
- `capture`: a field path of a 2xx JSON answer that holds a token. Sextant keeps it in memory as the session of that service, and the answer shows `<hidden>` there. A 401 drops it.
- The answer is `{status, body}` with any status (a 401 is an answer, not an error), JSON or text, up to 8 MiB within 30 seconds; Secrets inside it come without their values. When the service already refused the same credentials in this run, Sextant does not send them again and answers `{status: 401, notSent: true}` until they change or the user signs in.

The extension never holds a session token, a Secret value or what the user typed: they stay in Sextant and never reach the frame, the backend, a log or the activity log.

| Method | Does |
|---|---|
| `service.forget({namespace, service, saved?})` | Signs out: drops the session token and the remembered sign-in; with `saved: true` only the sign-in kept in the keyring. |
| `service.secrets({namespace, service})` | The names of the Secrets the service's labelled `secrets` entries pick there and that hold the key: `[{name, key}]`, never a value. |
| `service.signInState({namespace, service})` | `saved` (in the keyring for this cluster), `session` (typed for this run) or `none`. |

### ui

```ts
await sextant.ui.openDetails({ kind: { group: "", version: "v1", kind: "Pod" }, namespace: "team-a", name: "web-1" });
await sextant.ui.navigate("report");          // an own page by its manifest id
await sextant.ui.navigate("kind:apps/Deployment"); // a table: kind:<group>/<Kind>, kind:/Pod for the core group
await sextant.ui.navigate("overview");        // a page of Sextant: overview, events, helm-releases, helm-charts, portforward, settings
await sextant.ui.notify("Scaled demo-widget to 3 replicas");
await sextant.ui.close();
```

- `openDetails` opens the details panel of the object in the cluster shown in the window; `version` may be left out for kinds Sextant knows itself, otherwise it is required.
- `navigate` opens a page in the cluster shown; an own page id comes first, never another extension's page; an unknown page is `notFound`.
- `notify` shows a short notice with the extension's name (at most 500 characters; it stays 8 seconds).
- `close` closes the action's window or the dock tab; elsewhere it does nothing.
- Without an open cluster, `openDetails` and `navigate` fail with `invalid`.

Since Sextant 0.30:

```ts
await sextant.ui.close({ failed: "The rollout changed meanwhile: nothing was sent." }); // Sextant's own failure dialog
await sextant.ui.openLogs({ namespace: "ray", labelSelector: "ray.io/cluster=demo", title: "raycluster/demo" });
const opened = await sextant.ui.openUrl("https://grafana.example.com/d/abc");
const signedIn = await sextant.ui.signIn({ namespace: "argocd", service: "argocd-server" });
await sextant.ui.setHidden(true);   // a details section with nothing to show
```

- `navigate(page, {closeDetails: true})` also closes the details panel.
- `close({failed})`: the action failed; Sextant shows its own failure dialog with the action's title and this text (up to 1000 characters).
- `openLogs` opens Sextant's logs tab of a pod (`{namespace, pod, container?}`), or the merged logs of the pods a label selector picks (`{namespace, labelSelector, title?}`), when the extension may read their logs. Nothing of the log goes back to the page.
- `openUrl` asks the user, every time, in Sextant's own dialog that shows the whole address, and opens it in the browser on yes: an `http` or `https` address of up to 2048 characters without a user or password. One question per extension at a time.
- `openCluster({host, port, node?})` offers the clusters Sextant has with that API server address (a Cluster API workload cluster's `controlPlaneEndpoint`) and connects the one the user picks, with `node` that Node's details. The page learns only `opened`, or `found: 0` when Sextant has none (then nothing is asked).
- `signIn` shows Sextant's sign-in dialog for a [service](#services) with `signIn`. What the user types goes to Sextant, never to the page; "Remember" keeps it in the keyring for that cluster.
- `setHidden(hidden)` hides a details section, title included, while it has nothing to show (tabs ignore it); `revealSection(id)` opens and scrolls to a section of the same details panel, Sextant's by its id or the extension's own.
- `setBlockOpen(id, open)` and `setColumnWidth(table, column, width)` keep a block's open state and a column's width in Sextant's memory, as the context's `blocks` and `columnWidths` tell next time; the [UI kit](#the-ui-kit) calls them for you. `icon(name)` gives one of Sextant's icons as SVG markup, or `null`.

## Watching objects

```ts
import { trackObjects } from "@sextant/extension-sdk";

const watch = sextant.resources.watch(
  { kind: { group: "", kind: "Pod" }, namespaces: ["team-a"], labelSelector: "app=web" },
  {
    onUpdate: trackObjects<Pod>((pods) => render(pods), (other) => console.log(other.type)),
    onError: (err) => showError(err.message),
  },
);
await watch.started;   // rejects when the watch is refused
// … later
await watch.unwatch();
```

Parameters: `kind`, `namespaces` (a list; without it, every namespace the extension may read), `labelSelector`, `fieldSelector`, `metadataOnly` (only `{apiVersion, kind, metadata}` of each object), and since Sextant 0.30 `maxObjects` (keep at most 1 to 20 000 objects; the others are only counted, and the handler `onCapped(total)` and `watch.capped` say how many match in all). The updates (`WatchUpdate`) are:

| `type` | Fields | Meaning |
|---|---|---|
| `snapshot` | `items` | All current objects; comes first and again after a reconnect |
| `delta` | `upserted`, `deleted` | Objects added or changed; uids of objects deleted |
| `reconnecting` | | The connection to the cluster dropped; a new snapshot follows |
| `error` | `code`, `message` | The watch failed |
| `forbidden` | `namespaces` | The cluster refused the listed namespaces (Kubernetes RBAC) |

Updates come in batches at most every 250 ms. `trackObjects(onChange, onOther?)` keeps the current objects for you (by `metadata.uid`) and calls `onChange` with them sorted by namespace and name. A `Watch` is also an async iterable (`for await (const update of watch)`; leaving the loop stops it). A page may keep **32** watches open at once; a watch stops when the page reloads or goes away, when the cluster is disconnected, and when the extension is disabled, removed or given other permissions. Pages that watch the same list (the same kind, namespaces and selectors, of one extension or of several) share one watch in Sextant (since 0.29). A page that joins a list already watched gets it as it stands as its first `snapshot`, then the same updates as the others, so nothing changes for your code.

## Errors

A failed call rejects with a `SextantError` (`code`, `message`, `method`); `isSextantError(err, "denied")` tests for one. The SDK writes failed calls to the console as `[sextant] <method> failed: <code>: <message>`. The codes:

| Code | When |
|---|---|
| `denied` | Outside the extension's permissions, the user pressed **Deny** or did not answer in 2 minutes, the extension is disabled, paused or removed, or the object is a node shell pod. The message says what was refused and where the user can allow it. Since Sextant 0.30 the error has `reason: "declined"` when the user said no in Sextant's confirmation, so a page can stay quiet then; `isDeclined(err)` tests for it. |
| `invalid` | Bad parameters (an unknown field, a missing namespace or name, a malformed patch), an unknown method, a 33rd watch, storage over 1 MB, YAML without objects or with a Secret read without its values |
| `notFound` | No such cluster, kind (the cluster does not serve it), object or page |
| `forbidden` | The cluster's own access control (RBAC) refused the user's credentials |
| `unauthorized` | The cluster rejected the user's credentials |
| `conflict` | The cluster reported a conflict (for example a field another manager owns, in an apply) |
| `timeout` | No answer in time: Sextant's limit (30 seconds for a read or a change) or the SDK's (60 seconds for reads, 180 for changes) |
| `unreachable` | The cluster cannot be reached |
| `portInUse` | The local port of a `portForward.start` is taken |
| `authPlugin`, `kubeconfig` | The user's kubeconfig or its credential plugin failed |
| `other` | Anything else |

## Theme and language

`connect()` applies Sextant's look to your page and follows its changes: it sets the context's `tokens` as CSS variables on `<html>`, `data-theme` (`light` or `dark`) and the matching `color-scheme` (so native controls and scrollbars follow the theme), `data-view` (the view) and `lang`, and adds a few base styles (body font and colour, buttons, inputs, tables, links; classes `primary`, `danger`, `muted`, `error`) first in `<head>`, so your own styles win. `connect({theme: false})` turns it off; `applyTheme(context, options)` and `addBaseStyles()` do it by hand; `sextant.onThemeChange(listener)` is called when the theme, language or tokens change.

The variables: `--color-bg`, `--color-rail`, `--color-sidebar`, `--color-main`, `--color-panel`, `--color-dock`, `--color-dock-header`, `--color-text`, `--color-text-muted`, `--color-border`, `--color-hover`, `--color-selected`, `--color-accent`, `--color-accent-text`, `--color-danger`, `--color-warning`, `--color-success`, `--color-focus`, `--color-on-status`, `--shadow-panel`, `--control-height`, `--control-height-compact`, `--control-font-size`, `--icon-size`, `--font-family`, `--font-mono`.

```css
.card { background: var(--color-panel); border: 1px solid var(--color-border); color: var(--color-text); }
.card .hint { color: var(--color-text-muted); }
```

Give the page a background (the base styles do: `--color-main` for a page, `--color-panel` for details, action and settings, `--color-dock` for the dock); a transparent page shows white. The UI language is `context.language`, one of Sextant's 14 (such as `de` or `pt-BR`); see [Translations](#translations).

## The UI kit

Since Sextant 0.30 the SDK's `ui` builds the pieces of Sextant's details panel as plain DOM, in its classes and theme tokens, keyboard and screen readers included, so a page looks like Sextant's own views without styles of its own:

```ts
import { connect, ui } from "@sextant/extension-sdk";

const sextant = await connect();
root.replaceChildren(
  ui.block("Status", ui.fields([["Phase", ui.status("Ready", "success")], ["Hosts", ui.chips(hosts)]]), { collapsible: true }),
  ui.block("Pods", ui.table(["Name", "Node"], pods.map((p) => [ui.objectLink(sextant, refOf(p)), p.spec.nodeName]), { id: "pods", sextant })),
);
```

- Blocks: `block` (a titled block, collapsible, with `actions` in its head; `blockOpen(context.blocks, id)` reads what Sextant remembers), `fields`, `table` (with `id` and `sextant`, resizable columns whose widths Sextant keeps), `status`, `chips`, `muted`, `pre`, `inline`, `objectLink` (opens the object's details).
- States: `empty`, `errorState`, `loading`.
- Controls: `button` (with one of Sextant's icons), `checkbox`, `searchInput`, `tabs`, and `namespaceSelect` (the cluster's namespaces when the extension may list them, else those of Sextant's filter).

Texts are yours, so pass them translated. [Sextant's own extensions](#sextants-own-extensions) use the kit.

## Storage

Each extension has a small store of its own JSON values on the user's computer, kept by Sextant (`extensions-data/<id>.json` in the data folder):

```ts
await sextant.storage.set("scale", { step: 2, maxReplicas: 20 });
const settings = await sextant.storage.get<{ step: number; maxReplicas: number }>("scale"); // null when not set
await sextant.storage.remove("scale");
```

- keys are 1–256 characters; values are any JSON;
- the whole store, as JSON, holds at most **1 MB**; a `set` that would make it larger fails with `invalid` and changes nothing;
- it needs no permission, works without a cluster, and is not in the activity log;
- it is deleted when the extension is removed, and kept across updates.

Do not keep secrets there: it is a plain file.

Since Sextant 0.30, `{session: true}` (`storage.set(key, value, {session: true})`, and the same on `get` and `remove`) uses a second store of this run only: kept in memory apart from the stored data, also at most 1 MB, and gone when Sextant quits.

## A backend

A frame has no network. When an extension needs to talk to a system around the cluster (a paging service, a ticket system, a cloud API), give it a **backend**: a WebAssembly component that Sextant runs outside the window, in a sandbox, when the extension's own frames call it. Declare it in the manifest:

```json
"backend": {
  "module": "backend.wasm",
  "network": { "hosts": ["api.pager.example.com"] },
  "credentials": [{ "id": "token", "label": "Pager API token" }]
}
```

- `module`: the component's path in the package (`.wasm`). `sextant-ext build` writes it there.
- `network.hosts`: at most 20 lower-case host names the backend may call over HTTPS on port 443. No wildcards, IP addresses, ports or `localhost`.
- `credentials`: at most 10 secrets the user enters in Sextant (**Credentials** in the extension's row). The backend reads them with `credentials.get`; nobody else does.

Users see all of it in the consent window, and a new host or credential in an update brings the consent window back.

**What a backend can do.** Its frames call it with `sextant.backend.call(method, params)` (JSON in, JSON out, 10 seconds, 1 MB each way). Inside, it has:

- the extension API itself (`clusters.list`, `kinds`, `resources.*` except `watch`, `logs.tail`, `secret.value`, `metrics.query`, `exec.run`, `storage.*`, and since Sextant 0.30 `portForward.*` and `service.*`), with the extension's permissions, confirmations and activity log; `host.call(method, params)` reaches any of them by name;
- `credentials.get`;
- HTTPS to the declared hosts (TypeScript's `fetch`, Rust's `wasi:http` clients);
- a log (**Backend log** in the extension's row), where stdout and stderr go too;
- clocks and random numbers.

It has no files, no environment variables, no sockets and nothing that survives a call but `storage`; a call is limited to 10 seconds and 64 MB of memory, at most 4 run at once, and three failures in a row pause it until the user reloads the extension.

Besides the frames, Sextant itself calls a backend for two things (since Sextant 0.30): the [agent tools](#agenttools) of the manifest, as the method `agentTool:<id>` with the agent's arguments, and its [problem judges](#problem-judges), as `problemJudge:<id>`.

The contract is the WIT world `backend` in [`sdk/wit/sextant-extension.wit`](https://github.com/FriendsOfKubernetes/sextant/blob/main/sdk/wit/sextant-extension.wit): the component exports `handle(method, params) -> result<string, string>` and imports `sextant:extension/host` (`call`, `log`).

### In TypeScript

Put the backend in `backend/main.ts` next to the frame's sources ([`sdk/examples/backend-ts`](https://github.com/FriendsOfKubernetes/sextant/tree/main/sdk/examples/backend-ts) is a complete project):

```ts
import { defineBackend, host } from "@sextant/extension-sdk/backend";

export const handle = defineBackend({
  async summary() {
    const clusters = host.clusters.list().length;
    const token = host.credentials.get("token");
    const answer = await fetch("https://api.pager.example.com/v1/oncall", {
      headers: token ? { authorization: `Bearer ${token}` } : {},
    });
    return { clusters, oncall: await answer.json() };
  },
});
```

`defineBackend` reads the parameters and writes the answer as JSON, and turns any error into the message the frame's call fails with. `host` calls are synchronous and throw a `SextantError` with the API's code. `sextant-ext build` bundles `backend/main.ts` and makes it a component with [componentize-js](https://github.com/bytecodealliance/ComponentizeJS) (`npm install -D @bytecodealliance/componentize-js@0.23.0` in a project of your own). The JavaScript engine travels in the component, so it is about 12 MB.

### In Rust

Put a crate in `backend/` ([`sdk/examples/backend-rust`](https://github.com/FriendsOfKubernetes/sextant/tree/main/sdk/examples/backend-rust)): a `cdylib` using [wit-bindgen](https://crates.io/crates/wit-bindgen) with the WIT above, and [wstd](https://crates.io/crates/wstd) for HTTP. `sextant-ext build` runs `cargo build --release --target wasm32-wasip2` (install the target with `rustup target add wasm32-wasip2`). The component is a few hundred KB.

Go (through TinyGo) and other languages that build WebAssembly components can use the same WIT, but the SDK does not check them.

### Trying it

```sh
cargo run -p sextant-ext-runtime --example run -- dist/backend.wasm summary '{}'
```

runs one call in Sextant's own runtime with a stand-in host (one cluster called `demo`, every HTTP request refused) and prints the answer; the backend's log goes to stderr. In Sextant, **Load unpacked folder…** on `dist/` runs it for real.

### Problem judges

A judge decides problems that rules cannot express, such as an Istio route to a host no Service has (since Sextant 0.30, `sextantApi: 4`). The manifest declares it in [`problemJudges`](#problemjudges); the backend answers it as a pure function:

```ts
import { defineBackend, type JudgedFact, type JudgedObject } from "@sextant/extension-sdk/backend";

function sameSelector(services: JudgedObject[]): JudgedFact[] {
  // services[i] = { apiVersion, kind, metadata: { name, namespace, uid, creationTimestamp }, values: { ".spec.selector": … } }
  const facts: JudgedFact[] = [];
  // … group by namespace and selector …
  facts.push({ uid: service.metadata.uid, fact: "shared", values: { other: other.metadata.name } });
  return facts;
}

export const handle = defineBackend({ /* the frames' methods */ }, { problemJudges: { "same-selector": sameSelector } });
```

- **What it gets.** Sextant reads the objects on its own watches and sends, for each object of a declared kind, only its name, namespace, uid, creation time and `values` at the declared paths (a path that leads nowhere is left out). Only namespaces the extension may read, at most 5000 objects a kind and 8 MiB. The second argument's `partial` says where a `partial` read was not read; `isRead(input, kind, namespace)` answers it.
- **What it answers.** A list of `{uid, fact, values?}`: a uid among those sent, a declared fact, only the fact's declared value names (texts are cleaned and clipped to 1000 characters). An answer with more than 10 000 facts is refused whole. A fact may add `needs` (up to 20): the objects or lists it rests on, so an agent that may read those is told the problem. Anything else is left out and counted in the backend's log.
- **Pure.** While it runs every `host` call, `credentials.get` included, and every `fetch` fails; a call is limited to 10 seconds. It is not in the activity log, and failures are logged by code only, never with object content.
- **When it runs.** When the objects it would get change, at most once every 5 seconds, never two calls at once; a failed call is tried again after a minute. While a read list is not read in full, is too large, or the last call failed or timed out, the judge "cannot tell" and its rules give no problem: an earlier answer is never kept past a failure.

[`sdk/examples/backend-ts`](https://github.com/FriendsOfKubernetes/sextant/tree/main/sdk/examples/backend-ts) has this judge; Sextant's [service mesh extension](https://github.com/FriendsOfKubernetes/sextant/tree/main/extensions/mesh) judges Istio's configuration with it.

## Permissions and confirmations

From the author's side:

- **Ask for what you use.** The user sees every rule before installing, in plain words; a narrow request is easier to accept. Name kinds (`{"type": "only", ...}`) and namespaces when you can.
- **Objects without a namespace** (Nodes, Namespaces, CRDs, PersistentVolumes, …) need a rule with `"namespaces": {"type": "all"}`.
- **Secret values** is its own action that nothing else implies; the consent window warns about it. Without it, Secrets come without values everywhere.
- **Changes ask by default.** With `confirm` left out (or `true`), every `apply`, `patch` and `delete` waits for the user's **Allow** in Sextant's window (up to 2 minutes). Your promise stays pending meanwhile: show that something is waiting, and handle `denied` (the user said no). `"confirm": false` runs without asking, and the consent window shows the rule as **Runs without asking**.
- **A YAML with several objects** is checked whole and confirmed once.
- **Granted, not requested.** Calls are checked against what the user granted. A development folder whose manifest asks for more is paused until the user agrees; one that asks for less keeps what was granted until it is loaded again.
- **A batch is confirmed once.** `resources.patchMany` and an action's fixed `patch` list every object in one question.
- **Agents get no more through you.** While your backend answers an [agent tool](#agenttools), each of its calls must also be allowed by the agent's own access rules.
- **Never available:** shells, Helm, changing or deleting node shell pods, the status of Kubernetes' own kinds, `service.request` to a Service not named in `services`, and commands or port forwards beyond what the manifest declares ([`commands`](#commands), the `portForward` action).

## Development mode and debugging

- Build your project into a folder and load it with **Load unpacked folder…**; it runs from the folder, marked **Development**.
- Sextant looks at the folder every second: a changed file reloads every frame of the extension; a changed manifest also registers its contributions again. Rebuild (`npm run build`) and look; **Reload** in its row forces it.
- When the manifest asks for more permissions than were granted, the extension pauses and Sextant offers **Review permissions**. Loading the same folder again grants exactly what the manifest asks for now.
- An uncaught error or unhandled rejection in your page (reported by the SDK), or a page that fails to load, replaces the frame with **Extension failed: <message>** and a **Reload** button. Report your own with `sextant.reportError(err)`.
- Failed calls are logged to the console by the SDK. In a development build of Sextant (`npm run tauri dev`) the web inspector is available (right-click → **Inspect Element**); your frame is a separate frame in it. Release builds have no inspector.
- The **Activity** of your extension (in its row) shows every cluster call with its decision and result.
- Your page cannot be opened in a normal browser: `connect()` fails outside Sextant. Test the logic with the test host instead.

## Testing

`@sextant/extension-sdk/testing` has a stand-in for Sextant's window that the real client talks to (in a DOM environment such as jsdom):

```ts
import { startTestHost, type TestHost } from "@sextant/extension-sdk/testing";
import { afterEach, expect, it } from "vitest";
import { startScale } from "./scale";

let host: TestHost;
afterEach(() => host.close());

it("patches the replicas", async () => {
  const widget = { metadata: { name: "demo-widget", namespace: "sextant-demo" }, spec: { replicas: 2 } };
  host = await startTestHost({
    context: { view: "action", selection: [{ kind: { group: "demo.sextant.dev", version: "v1", kind: "Widget" }, namespace: "sextant-demo", name: "demo-widget" }] },
    handlers: {
      "resources.get": () => widget,
      "resources.patch": ({ patch }) => ({ ...widget, ...patch }),
    },
  });
  // … drive the page …
  expect(host.calls.at(-1)).toMatchObject({ method: "resources.patch" });
});
```

`startTestHost({context, handlers})` answers each method from `handlers` (throw a `SextantError` or `{code, message}` to refuse; a method without a handler fails with `notFound`; storage, ui and watch have defaults). The host records `calls`, `watches` (with `emit(update)` to send updates), `storage`, `notices`, `closedByFrame`, `errors` and `heights`; `setContext(patch)` sends a new context. The template and the examples have tests to copy, and `catalogProblems` checks [translations](#translations).

## Packaging and publishing

```sh
npm run pack                                           # in a project from the template
npx sextant-ext pack dist --out releases               # the same, another output folder
npm run sdk:pack -- path/to/dist                       # from the Sextant checkout
npm run sdk:pack -- path/to/dist --dry-run             # check and list only
```

`sextant-ext pack <folder>` checks the folder as Sextant checks a package (manifest, entry, paths, links, file count and size) and writes `<id>-<version>.sextant-ext` next to the folder (or into `--out`). The command line of the SDK:

| Command | Does |
|---|---|
| `sextant-ext build <project> [--out <dir>] [--no-inline]` | Checks the manifest, bundles the project's `entry` page and what it imports (TypeScript included) with Vite into `<project>/dist`, builds its [backend](#a-backend) if the manifest declares one, puts scripts and styles inside the HTML (unless `--no-inline`, which keeps them as separate files), turns small assets into `data:` URLs, copies `public/` and the manifest |
| `sextant-ext pack <folder> [--out <dir>] [--dry-run]` | Checks and packs a folder |
| `sextant-ext check <folder or manifest>` | Checks a manifest as Sextant does |
| `sextant-ext keygen <name> [--out <dir>] [--password-env <VAR>]` | Makes a minisign key pair for signing releases |
| `sextant-ext sign <file> (--key <file.key> \| --key-env <VAR>)` | Writes `<file>.minisig` |
| `sextant-ext verify <file> --key <file.pub or base64>` | Checks `<file>.minisig` |

In the Sextant checkout the same commands are `npm run sdk:build -- …`, `npm run sdk:pack -- …` and `node sdk/scripts/cli.mjs check …`.

To publish, attach the `.sextant-ext` file to a GitHub release of a public repository (Sextant downloads without credentials), for example:

```sh
gh release create v1.2.0 acme.widgets-1.2.0.sextant-ext --title "Widgets 1.2.0"
```

Users install it with **Install from URL…** and the asset's link, `https://github.com/<owner>/<repo>/releases/download/v1.2.0/acme.widgets-1.2.0.sextant-ext` (at most 20 MB), or download the file and use **Install from file…**. A new version is a new release with the same `id` and a higher `version`; if it asks for more permissions, users see **New permissions** before they update.

## Publishing to the catalog

The [catalog](Extensions#the-catalog) lists extensions whose releases are signed by their publisher. To be listed:

1. Make a signing key once: `npm run sdk:keygen -- my-extension --out ~/keys` (in a Sextant checkout). It writes `my-extension.pub` and `my-extension.key` and prints the line for your catalog entry. `minisign -G` works too.
2. For each release, sign the package: `npm run sdk:sign -- acme.widgets-1.2.0.sextant-ext --key ~/keys/my-extension.key` writes `acme.widgets-1.2.0.sextant-ext.minisig`. Attach both files to the GitHub release, which must be neither a draft nor a pre-release, and use a plain `X.Y.Z` version.
3. Once, open a pull request to [FriendsOfKubernetes/sextant-extensions](https://github.com/FriendsOfKubernetes/sextant-extensions) with `extensions/<id>.json`, as its [CONTRIBUTING.md](https://github.com/FriendsOfKubernetes/sextant-extensions/blob/main/CONTRIBUTING.md) describes.

After the review, the catalog picks up your newest signed release automatically, once a day. Keep the key safe: an entry with a new key needs a reviewed pull request, and your users must install the extension again to trust it.


**Older Sextants (since 0.29).** When a release needs a newer extension API (`sextantApi`), the catalog also keeps the newest earlier release for each older API. A Sextant that cannot run the newest release installs the newest one it can, and its card says the newer one needs a newer Sextant. Keep your earlier releases published, signed and not marked as pre-releases. Sextant 0.26–0.28 still show only "needs a newer Sextant".
## What API 5 adds

Sextant 0.30.1 (`"sextantApi": 5`). Sextant's own extensions needed these to show everything their former built-in views showed. Everything here is evaluated by Sextant, never by extension code, and "cannot tell" is never a problem.

### Columns

- **`problem` in a computed column's case.** `{"type": "problem", "state": "found"}` holds when one of the extension's own rules has a problem on the row's object. `"unknown"` holds when the rules cannot tell, and `"checking"` while they are still listing. Only in a column's `cases[].when`, on a kind the extension's rules judge. While such a column is shown, Sextant keeps the rules' sources open, even with their category turned off. The column does not sort and is not searched.
- **`{{value}}` in a case's `text`.** It is the text the cell would show with no case, so a case can tone the cell's own text: `{"when": …, "text": "{{value}}", "tone": "danger"}`.
- **A map's entries as items.** An `entries` column may have `items`: each entry of the map, in key order, is the item `{key, value}`, written by its cases like a list column's items. `items.with` (1 to 3 names) adds more maps of the object, read at the same key: `{"with": {"used": ".status.resources"}}` gives `{{.used}}`.
- **A kind's "Only problems" from some rules.** A listed kind's `problemRules` (1 to 100 rule ids, not with `problemWhen`) makes its "Only problems" filter show only the problems of those rules.

### Paths and placeholders

- **`[field~="value"]`**: a match step compared with white space trimmed. A missing field or `null` reads as `""`, so `[match~=""]` finds a blank or missing field.
- **Three lists in a path** (was two).
- **`|positions`**: the 1-based places of what the last `[…,*]` step matched, such as `1, 3`.
- **`|uniqueKey`**: a list's texts each once, sorted by code point, joined with `,`. Use it as a sort key.
- **`|quantity`** in a text: a Kubernetes quantity as a number (`1k` → `1000`, `1500m` → `1.50`).
- **`|cut:<n>`**: the first 1 to 1000 characters, without "…".
- **`{{selectsNone:namespaces}}`** in a rule's message: the namespaces its `selectsNone` looked in.
- **`{{related:<path> ?? <path>}}`** in a rule's message: a field of the object its first `related` or `relatedBy` found.
- **`{{missing}}`** also names a single name a `missing` did not find, with its namespace when it is not the object's own.

### Problem rules

- **Up to 100 rules** (still on at most 30 kinds).
- **`missing.alsoKinds`**: 1 to 3 more kinds to look the name up in. The name is missing only when none of the served kinds has it. A kind the cluster does not serve has no objects.
- **`missing` over a list, with namespaces.** `namespaceWhen` says when an item's `namespacePath` counts. `enclosingNamespacePath` with `enclosingNamespaceWhen` takes the namespace from the object that holds the list when the item names none.
- **`selectedByNone`** `{kind, alsoKinds?, selector, namespaceSelector}`: no object of those kinds selects the judged object. Selection means a label selector at `selector` that matches its labels, and a namespace selector at `namespaceSelector` that covers its namespace. Selectors read as Kubernetes reads them: null selects nothing, `{}` selects everything, and a null namespace selector covers the selecting object's own namespace. With no object of those kinds at all it does not hold.
- **`selectsNone.selectedBy`** and **`selectsNone.namedOnly`**. `selectedBy` narrows where a selector looks to what the objects selecting the judged one allow; its `ownNamespaceWhen` limits them to their own namespace. With `namedOnly`, a selector that still looks in every namespace is not judged.
- **`atLeast` with `eachKey: true`**: `path` and `otherPath` name two maps. It holds when, for any key that both maps have, the value at `path` is at least the one at `otherPath` (plus `offset`).
- **`relatedBy` with `newest: true`**: of the objects its `pairs` find, only one counts. That is the one the first `prefer` alternative names (a path or a text like `helm-install-{{.metadata.name}}`), else the newest.
- **`optional: true`** on a `related` or `relatedBy`. Such a lookup never decides whether the rule holds and is never "cannot tell". When it finds an object whose `when` holds, it gives the problem that object's fields and times.
  - Its `when` may read `olderThan`, and the problem counts only within that window.
  - With `givesSince: true` the problem's time is that of the condition the `when` matched.
- **`served`** `{kind}`: the cluster serves the kind (from discovery; no list is read).
- **`fits`** `{path, patterns}`: the text fits one of 1 to 20 patterns. In a pattern, `*` is any text, `#` is one or more digits, and any other character is itself. It is no regular expression.
- **`exists`/`absent` of an inline secret field**, by its name only (such as a k3s node's `node-args` annotation): whether it is there, never what it holds.
- **`contributes.lookupSources`** (1 to 20): a `labelSelector` and/or `maxObjects` for a kind the rules only look up. Only the objects it picks are looked up, and an object outside it counts as not there.

### Masked copies of inline secrets

Some kinds keep secrets outside a Secret: the arguments of a k3s or RKE2 node, the values of a HelmChart. Extensions get those fields as empty texts. With `permissions.maskedSecrets` (Node, HelmChart, HelmChartConfig) the extension gets a masked copy computed by Sextant instead, in every object it reads. The user agrees to this on the consent screen.

- In a node's `node-args`, every secret value is `********`.
- In a chart's `valuesContent` and `set`, every value under a secret-looking key is `<hidden>`.

Credentials in URIs are removed from every other value. Anything Sextant cannot read safely stays blank. `sextant.dev/values-masked` names the masked fields, and a node's `node-env` is always blank. An agent never gets the copies, not even through the extension's own agent tools.

## What API 6 adds

Sextant 0.30.5 (`"sextantApi": 6`). The last things Sextant's own extensions needed to show everything their former built-in views showed (#417). As in API 5, Sextant evaluates all of it; only a [problem judge](#problemjudges) runs extension code.

### Columns

- **`|sumOf:`** in a text: `{{.spec.groups[suspend!="true",*]|sumOf:.replicas ?? .minReplicas ?? 0 * .numOfHosts>0 ?? 1}}`.
  - Each item of the list adds the product of its factors: 1 to 4 factors joined by ` * `.
  - A factor's alternatives (1 to 4, joined by ` ?? `) are item paths or numbers; the first that reads a number counts. `>0` after a path counts only a positive number.
  - An item that has no number for a factor adds nothing. A missing list gives nothing; an empty one gives `0`.
- **An item case's `value`**: what a list item gives the column's value (its sort, and with `filterBy` or `searchBy: "value"` its filter and search). The `text` is still what shows: `{"text": "latest {{.percent}}%", "value": " {{.percent}}%"}`.
- **`judged` in a column's case**, with `{{fact:<name>}}` in its `text` and `tooltip`: the cell shows what the extension's [problem judge](#problemjudges) answered for the row.
  - A judge only columns ask runs with the extension's main problem category, which needs at least one rule.
  - The cell is blank until the judge has answered, and a case whose judge gives no fact does not hold.
- **`sortAs: "time"`** on an `age` column: it sorts by the time itself, the oldest first, and still shows and filters the age.
- **`blank: true`** on a case (with `"text": ""`): while it holds, the cell has no value. It shows nothing, sorts last and filters as nothing, also in a `number` or `sum` column.

### Paths

- **One of several values**: `[status=("DEPLOY_FAILED","UNHEALTHY")]` matches any of 1 to 12 values, `[status!=("A","B")]` none of them. `~` compares trimmed, as for one value.
- **`^`** as a match step's last part: `[status="UNHEALTHY",^]` takes, of a map's matching values, the first in the UI language's order of its keys. A list keeps its order.

### Problem rules

- **A compared path's default**: the path of `equals`, `in`, `above`, `below`, `same` or `atLeast` may end in ` ?? 0` or ` ?? "text"`. The condition reads that value where the path holds nothing: `{"type": "atLeast", "path": ".status.count ?? 0", "otherPath": ".spec.max ?? 7"}`.
- **`isTime`** `{path}`: the text at the path reads as a time.
- **`unless: true`** on a `related` or `relatedBy`: the rule holds unless the named object is found and its `when` holds. It also holds while that object is not there, its list cannot be read, or nothing is named. Not with `optional`, `givesSince` or `newest`.
- **`each: true`** on a `relatedBy`: one problem for each object it finds, each named alone by `{{found}}` and notified apart. Not with `optional`, `givesSince`, `newest` or `unless`.

## API versions and compatibility

- `sextantApi` in the manifest is the major version of the extension API the extension is written for. Sextant 0.30.5 supports `1` to `6` and refuses anything else ("extension API N is not supported; this Sextant supports 1 to 6"); Sextant 0.30.1 to 0.30.4 support `1` to `5`, 0.30.0 `1` to `4`, 0.29 `1` to `3`, 0.28 `1` and `2`.
- `2` adds [problem rules](#problems), [metric queries](#metricqueries) and [translations](#translations): a manifest with any of them needs `"sextantApi": 2`, so an older Sextant refuses it with that message rather than an unknown field. `3` adds [section counters](#sectionbadges), rules across objects and [commands](#commands) the same way.
- `4` (Sextant 0.30) adds [listed kinds](#listed-kinds), [sections](#sections), [computed columns](#computed-columns), action conditions, fixed patches and headless actions, more problem rule fields and conditions (`not`, `same`, `atLeast`, `enteredWithin`, `related`, `judged`, …), rule sources, [menu items](#menuitems), [cluster settings](#clustersettings), [services](#services), [agent tools](#agenttools), [problem judges](#problemjudges), problem categories, `readGroups`, `statusPatches` and the `portForward` action. A manifest of `4` also gets larger limits: 60 rules over 30 kinds, conditions 6 deep and 40 to a rule, 20 cases a column. Older manifests keep the older limits, since an older Sextant reads only those.
- `5` (Sextant 0.30.1) adds what is listed in [What API 5 adds](#what-api-5-adds), and up to 100 rules. Every field, condition, path step and placeholder there is refused below `5` with "needs sextantApi 5 or later", and every API-4 field and path step is refused below `4` the same way (0.30.0 accepted some of them in an older manifest, which 0.29 then refused).
- `6` (Sextant 0.30.5) adds what is listed in [What API 6 adds](#what-api-6-adds). Every field, condition, path step and placeholder there is refused below `6` with "needs sextantApi 6 or later".
- The [path steps](#problems) `[field="value"]`, `[<field]` and `[*]` and the new [placeholder](#placeholders) forms came with Sextant 0.30. Since 0.30.1 they need `"sextantApi": 4`, so an older Sextant and the catalog say the extension needs a newer Sextant.
- Everything else works the same in every version.
- Every message carries `sextant: 1`, and the context has `apiVersion: 1`.
- A method Sextant does not know fails with `invalid`, and so does a parameter it does not know; an extension that wants to use something newer can try the call and fall back.
- The SDK in the repository speaks the API of the Sextant next to it; build your extension with the SDK of the Sextant version you target.

**What stays stable (since Sextant 0.29, ADR-0142).** An extension that works today keeps working in every later Sextant, unchanged, without a rebuild:

- **API versions.** A newer Sextant keeps reading every `sextantApi` it once read. Retiring one would take a release that warns first, in the extension manager and on its catalog card. None is planned.
- **The protocol.** It only grows. Messages keep `sextant: 1` and the context keeps `apiVersion: 1`. Later versions may add:
  - methods;
  - context fields;
  - answer fields;
  - error codes.

  Nothing is removed, renamed or given another type. The limits (500-character notices, 32 watches per document, 8 documents per frame, 5000-pixel frames) are only raised. A watch gives you a snapshot, then deltas, as it does now. Your code should ignore fields and error codes it does not know.
- **New manifest fields** come with a new `sextantApi`. An older Sextant then refuses the extension at install, and the catalog card says it needs a newer Sextant. It never fails half-way.
- **Backends.** The WIT `sextant:extension@1.0.0` never changes. Additions go into a compatible `@1.x` that a backend built against 1.0.0 still links with.
- **Grants.** An update asks for consent again only when it asks for more than the installed version was granted.
- **Old projects.** A newer SDK builds a project written for an older one, as it is.

Sextant's CI runs extensions released by earlier SDKs against every change to prove this:
- the 0.6.0 examples;
- the 0.26.0 Rust backend;
- the catalog's examples;
- Rook Ceph 1.0.0, 1.1.1 and 1.2.0;
- the crd-view example 1.1.0 built by the 0.29 SDK (`sextantApi` 3);
- Argo Rollouts 1.4.0 and cert-manager 1.0.0, released with Sextant 0.30 (`sextantApi` 4);
- Karpenter 1.1.0 and k3s / RKE2 1.1.0, built by the 0.30.1 SDK (`sextantApi` 5).

## The wire protocol

The SDK hides this; read it if you write the frame side yourself. The frame talks to `window.parent` with `postMessage(message, "*")`; Sextant answers with messages to the frame. Every message has `sextant: 1` and `doc`: an id the page makes up once per document (16–128 characters of letters, digits, `_` and `-`; the SDK uses 128 random bits in hex). Sextant ignores messages without them and messages from any window but the frame's own; the page should ignore messages that are not from `window.parent` or carry another `doc`.

| Direction | Message | Meaning |
|---|---|---|
| frame → Sextant | `{sextant: 1, doc, type: "ready"}` | The page listens. Send it first, as early as possible; Sextant answers with the context. The SDK repeats it (after 100, 250, 500, 1000 ms, then every 2 s) until a context comes. |
| frame → Sextant | `{sextant: 1, doc, id, method, params?}` | A call; `id` is a string (1–128 characters) or a number chosen by the page. |
| Sextant → frame | `{sextant: 1, doc, id, result}` | Its answer. |
| Sextant → frame | `{sextant: 1, doc, id, error: {code, message}}` | Or its failure. |
| Sextant → frame | `{sextant: 1, doc, stream, event}` | An update (`WatchUpdate`) of a `resources.watch`; `stream` is the `id` of the watch call, so listen before you send it. The call itself answers `{stream: id}`; stop it with `resources.unwatch` and `{stream: id}`. |
| Sextant → frame | `{sextant: 1, doc, type: "context", context}` | The context, on `ready`, on every load of the frame and whenever it changes. |
| frame → Sextant | `{sextant: 1, doc, type: "resize", height}` | The content's height in CSS pixels (details sections and the settings section; at most 5000). |
| frame → Sextant | `{sextant: 1, doc, type: "error", message}` | An uncaught error: Sextant shows "Extension failed". |

The method names and parameters are those of [The API](#the-api) (`clusterId` is required on the wire for cluster methods). A new document in the frame (a reload, another page of the package) has its own calls and watches; Sextant closes those of a document that is gone. A frame may have 8 documents going at once; a ninth ends the oldest one that is neither the current document nor the one the last load kept.

`doc` keeps well-behaved documents apart; it is not a secret between the documents of one frame. Answers and watch updates still on their way to a document that unloads can reach the next document in the same frame until the frame's next `load` ends the old one. Ignore messages for another `doc` (the SDK does) and do not rely on `doc` for anything else.

A page without the SDK, with its script inline:

```html
<!doctype html>
<html lang="en">
  <head><meta charset="utf-8" /><title>Clusters</title></head>
  <body>
    <pre id="out">Connecting…</pre>
    <script>
      const doc = Array.from(crypto.getRandomValues(new Uint8Array(16)), (b) => b.toString(16).padStart(2, "0")).join("");
      const send = (message) => parent.postMessage({ sextant: 1, doc, ...message }, "*");
      const pending = new Map();
      let context = null;
      let nextId = 1;
      const call = (method, params) =>
        new Promise((resolve, reject) => {
          const id = nextId++;
          pending.set(id, { resolve, reject });
          send(params === undefined ? { id, method } : { id, method, params });
        });
      addEventListener("message", (event) => {
        const m = event.data;
        if (event.source !== parent || !m || m.sextant !== 1 || m.doc !== doc) return;
        if (m.type === "context") {
          const first = context === null;
          context = m.context;
          if (first) start();
          return;
        }
        const waiting = pending.get(m.id);
        if (!waiting) return;
        pending.delete(m.id);
        if ("error" in m) waiting.reject(m.error);
        else waiting.resolve(m.result);
      });
      send({ type: "ready" });
      async function start() {
        const clusters = await call("clusters.list");
        document.getElementById("out").textContent = JSON.stringify(clusters, null, 2);
      }
    </script>
  </body>
</html>
```

## Example: hello-page

[`sdk/examples/hello-page`](https://github.com/FriendsOfKubernetes/sextant/tree/main/sdk/examples/hello-page) adds a page **Hello pods** to the **Workloads** section: pods of the namespaces selected in Sextant's namespace filter (or of one namespace picked on the page), kept live by a watch, in Sextant's theme.

![The "Hello pods" page](images/extension-page.png)

Its manifest asks to read Pods and Namespaces everywhere and adds one page:

```json
"permissions": {
  "clusters": { "type": "all" },
  "rules": [
    {
      "namespaces": { "type": "all" },
      "kinds": { "type": "only", "kinds": [{ "group": "", "kind": "Pod" }, { "group": "", "kind": "Namespace" }] },
      "actions": ["read"]
    }
  ]
},
"contributes": {
  "pages": [{ "id": "pods", "title": "Hello pods", "section": "workloads", "icon": "pod", "order": 100 }]
}
```

`src/pods.ts`, step by step:

1. By default it shows the namespaces of Sextant's filter, `context.namespaces` (`null`: every namespace). A namespace picked on the page overrides the filter; it is read back from `storage` (`storage.get("namespace")`).
2. Opens `resources.watch({kind: {group: "", kind: "Pod"}, namespaces})` (without `namespaces` for all of them) and draws the table with `trackObjects`; `reconnecting`, `error` and `forbidden` updates become a status line.
3. Lists namespaces with `resources.list({kind: {group: "", kind: "Namespace"}})` for the selector, whose first entry is "Sextant's filter"; picking a namespace saves it with `storage.set`, picking "Sextant's filter" forgets it with `storage.remove`, and either starts a new watch (after `unwatch()` of the old one).
4. A pod's name is a button: `ui.openDetails({kind: {group: "", version: "v1", kind: "Pod"}, namespace, name})`.
5. `onContextChange` restarts the watch when the user switches to another cluster, and when the namespace filter changes while no namespace is picked on the page.

`src/pods.test.ts` drives it with the test host. Build and load it:

```sh
npm run sdk:build -- sdk/examples/hello-page    # → sdk/examples/hello-page/dist, then Load unpacked folder…
```

## Example: crd-view

[`sdk/examples/crd-view`](https://github.com/FriendsOfKubernetes/sextant/tree/main/sdk/examples/crd-view) ("Widgets") works with the `Widget` custom resource of the test cluster (`demo.sextant.dev/v1`, the object `demo-widget` in `sextant-demo`, created by `scripts/test-cluster.sh up`). It adds a page in a section of its own with a problem counter, a column, a details section, an action, a settings section and a problem rule, its views served by one `index.html` that switches on `context.view` (`src/main.ts`).

```json
"permissions": {
  "clusters": { "type": "all" },
  "rules": [
    { "namespaces": { "type": "all" }, "kinds": { "type": "only", "kinds": [{ "group": "demo.sextant.dev", "kind": "Widget" }] }, "actions": ["read"] },
    { "namespaces": { "type": "all" }, "kinds": { "type": "only", "kinds": [{ "group": "demo.sextant.dev", "kind": "Widget" }] }, "actions": ["modify"], "confirm": true }
  ]
},
"contributes": {
  "pages": [{ "id": "widgets", "title": "Widgets", "section": "demoWidgets", "sectionTitle": "Demo widgets", "icon": "customResource" }],
  "sectionBadges": [{ "section": "demoWidgets" }],
  "columns": [{ "kind": { "group": "demo.sextant.dev", "kind": "Widget" }, "id": "generation", "title": "Generation", "jsonPath": ".metadata.generation", "after": "Replicas" }],
  "detailsSections": [{ "id": "summary", "title": "Widget summary", "kinds": [{ "group": "demo.sextant.dev", "kind": "Widget" }], "placement": "section" }],
  "actions": [{ "id": "scale", "title": "Scale widget", "icon": "scale", "kinds": [{ "group": "demo.sextant.dev", "kind": "Widget" }] }],
  "settings": { "title": "Widgets" },
  "problems": [{
    "id": "scaled-to-zero", "title": "Widget scaled to zero",
    "kind": { "group": "demo.sextant.dev", "kind": "Widget" },
    "when": { "type": "below", "path": ".spec.replicas", "value": 1 },
    "graceMinutes": 2, "message": "{{.metadata.name}} asks for {{.spec.replicas}} replicas"
  }]
}
```

It sets `"sextantApi": 3` for the section counter (the problem rule alone would need `2`).

- **Page** "Widgets" (`src/list.ts`) in the section "Demo widgets": every widget of the namespaces Sextant's filter selects, live, with a link to its details. The section's counter is Sextant's: the widgets the problem rule finds. No code counts them.
- **Column** "Generation": `.metadata.generation`, after the CRD's own "Replicas" column. No code.
- **Details section** (`src/summary.ts`): reads the widget with `resources.get({ref: context.selection[0]})` and shows its size, replicas and generation; it reads again whenever `context.resourceVersion` changes, so it follows edits made anywhere.
- **Action** "Scale widget" (`src/scale.ts`): reads the widget, lets the user pick a number of replicas (step and maximum from `storage`), and sends a merge patch `{"spec": {"replicas": n}}`. Because the Modify rule has `confirm: true`, Sextant asks the user first:

  ![Sextant asks the user to allow the patch](images/extension-confirm.png)

  On **Allow** the page calls `ui.notify("Scaled demo-widget to 3 replicas")` and `ui.close()`; on **Deny** the `denied` error is shown in the window, which stays open.
- **Settings section** (`src/settings.ts`): the step and maximum of the action, saved with `storage.set("scale", …)` and reset with `storage.remove("scale")`.
- **Problem rule** "Widget scaled to zero": a widget asking for fewer than one replica for 2 minutes is on the Problems page, in a category named after the extension. No code.

`src/widgets.test.ts` tests every view with the test host. Build it with `npm run sdk:build -- sdk/examples/crd-view`.

## Sextant's own extensions

The 32 extensions in [`extensions/`](https://github.com/FriendsOfKubernetes/sextant/tree/main/extensions) of the Sextant repository are complete examples of API 4, 5 and 6. They are built only on what any extension gets, released through the catalog, and each has a `README.md` that lists what it adds and every permission it asks for. Places to look:

- **Flux** (`extensions/flux`): listed kinds in an own section, computed columns with `cases` and `tones`, actions with `when`, `whyNot`, `placement` and fixed patches with `ask`, a headless action, and agent tools.
- **Argo CD** (`extensions/argo-cd`): `services` with `signIn` and `secrets`, `service.request` with `capture` and `auth`, `ui.signIn`, and agent tools answered by its backend.
- **Argo Rollouts** (`extensions/argo-rollouts`): `statusPatches` and `subresource: "status"`, primary actions, `resources.patchMany`.
- **Argo Workflows** (`extensions/argo-workflows`): rules with a label-selected, metadata-only `source`, `enteredWithin`, `group` and `notifyAs`.
- **cert-manager** (`extensions/cert-manager`): `problemsTitle`, a counter with a plural `label` and the `expiring` condition. **Traefik** (`extensions/traefik`) has a `certificate` details section.
- **Service mesh** (`extensions/mesh`): Istio and Linkerd in two sections, with problem judges in its backend.
- **Traefik** 1.1.0 (`extensions/traefik`, API 5): a `problem` column case, `|positions`, `[field~="…"]`, `missing` with `alsoKinds`, `namespaceWhen` and `enclosingNamespacePath`, 72 rules.
- **Prometheus Operator** 1.1.0 (`extensions/prometheus-operator`, API 5): `selectedByNone`, `selectsNone.selectedBy` and `namedOnly`, `{{selectsNone:namespaces}}`, `problemRules`, `|uniqueKey`.
- **Karpenter** 1.1.0 (`extensions/karpenter`, API 5): an `entries` column with `items` and `with`, `{{value}}` in a case, `atLeast` with `eachKey`, `|quantity`.
- **k3s / RKE2** 1.1.0 (`extensions/k3s`, API 5): `maskedSecrets`, `relatedBy` with `newest`, `prefer`, `optional` and `givesSince`, `{{related:…}}`, `served`, `fits`, `|cut`, `lookupSources`.
- **KubeRay** 1.1.0 (`extensions/kuberay`, API 6): `|sumOf:`, a match of several values and `^`.
- **Knative** 1.2.0 (`extensions/knative`, API 6): a column case `judged` by its backend, an item case's `value`.
- **External Secrets** 1.1.0, **KServe** 1.1.0 (API 6): `sortAs: "time"`; a `blank` case in a `sum` column.
- **Strimzi** 1.1.0 (API 6): compared paths' defaults and `isTime`. **VPA** 1.1.0: `relatedBy` with `each`. **Cluster API** 1.1.0: `related` with `unless`.

Every one of them is type-checked, tested and built by `npm run sdk:check`, and its manifest is parsed by Sextant's own tests.

## A full extension: Rook Ceph

[`extensions/rook-ceph`](https://github.com/FriendsOfKubernetes/sextant/tree/main/extensions/rook-ceph) (id `sextant.rook-ceph`) is one of Sextant's own extensions, installed from the catalog. It is written only with what any extension gets ([ADR-0139](https://github.com/FriendsOfKubernetes/sextant/blob/main/docs/adr/0139-rook-ceph-is-a-first-party-extension-built-only-on-the-public-extension-api.md)): watches, gets and lists, changes through Rook's own objects (since 1.1.0), problem rules, metric queries, commands and a section counter (since 1.2.0, `sextantApi` 3), `ui.openDetails` and translations. It is a worked example of an operator view. What it does for its users, permission by permission, is in [its own documentation](https://github.com/FriendsOfKubernetes/sextant/blob/main/extensions/rook-ceph/README.md); every one of Sextant's own extensions has one of [the same structure](https://github.com/FriendsOfKubernetes/sextant/blob/main/extensions/README.md).

- **Kinds only where served.** `kinds()` says which Rook kinds the cluster serves. A watch opens only for those, so a cluster without Rook shows "Rook is not installed here", with no failed watches.
- **The operator's own words.** Status fields are read by the names in Rook's `types.go`. Pods are matched by Rook's labels (`app` with `rook_cluster`, `ceph-osd-id`) and by ceph-csi-operator's names. StorageClasses are matched to pools and filesystems by the parameters of Rook's examples (`clusterID`, `pool`, `fsName`, `objectStoreName`). Each of these is cited in the code.
- **A page, sections, tabs.**
  - a page in a sidebar section of its own, "Rook Ceph", covering every CephCluster, with a counter of the objects its rules find (`sectionBadges`);
  - on a CephCluster, a "Ceph status" section and the "Daemons", "CRUSH and OSDs", "Ceph commands" and "Metrics" tabs;
  - on pools, filesystems and object stores, a "Storage classes and claims" section;
  - on Nodes, a "Rook Ceph" tab with the CRUSH labels Rook reads.

  One `index.html` serves them all and switches on `context.view` and `context.contribution` (`src/main.ts`).
- **Problems as rules.** The rules cover:
  - HEALTH_ERR and phase `Failure`, at once;
  - HEALTH_WARN after 15 minutes;
  - a status Rook has not refreshed for 15 minutes (`olderThan` on `.status.ceph.lastChecked`);
  - pools, filesystems and object stores not ready, or without a status, for 10 minutes;
  - a failed OSD prepare or purge Job;
  - a daemon's Deployment with unavailable replicas, `toldThroughOwner` so that its CephCluster tells it when the cluster has a problem;
  - a user, subvolume group or RADOS namespace naming a store, filesystem or pool that is not there (`missing`).

  A test keeps the views' "Stale" mark at the same 15 minutes.
- **Charts from fixed queries.** `metrics.query` reads health, raw capacity, OSDs and placement groups for the cluster's namespace. Each query takes the largest value per daemon or pool first, so a second scrape counts once. `fixtures/queries.promtool.json` runs them in `promtool` over synthetic series. The tab says when there is no source or no Ceph series.
- **Commands in Rook's toolbox.** `exec.run` runs `ceph` commands of the manifest in the toolbox's container: reading ones, the six OSD maintenance flags, out/in/reweight of an OSD, crash archiving. Parameters are typed: the OSD an `int`, the weight and the flag `enum`s, so the extension can never pass words of its own. Before Rook's own steps it asks Ceph: `ok-to-stop` before an OSD is stopped, `safe-to-destroy` before it is removed; when Ceph cannot be asked (no toolbox), the view says so and goes on as Rook's guide does.
- **Every language.** The manifest's `translations` and `src/locales/<lang>.json` cover all 14 of Sextant's languages, through `createI18n`; the page starts over when the language changes. `src/locales.test.ts` runs `catalogProblems` and checks that every key the code asks for exists. Ceph's OSD and PG state names stay English, as `ceph status` shows them.
- **Fixtures checked against the CRDs.** `fixtures/dry-run.mjs` creates the fixtures on a test cluster and sends their status as a server-side dry run. It also walks every field against the CRD's schema: Rook's statuses keep unknown fields, so the API server alone would not catch a misspelt one.
- **Released from the catalog repository.** The catalog repository's **Release a Sextant extension** workflow builds it at a Sextant commit, signs it with the key of Sextant's own extensions and publishes the release that its catalog entry points to.
