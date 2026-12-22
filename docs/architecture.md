# dfe-deploy architecture

hyperi-io/dfe-deploy is the template for a deployment's git repo, and no deployment runs from it directly. A deployment starts by copying it once, either with GitHub's "Use this template" or by cloning a release tag and pushing it to the deployment's remote. From then on the copy belongs to the deployment: operators and dfe-engine commit to it, and Argo CD in the deployment's cluster reads that copy, never dfe-deploy. The template is never merged in afterwards, and a stack upgrade arrives when `dfe-ops upgrade apply` bumps `base.dfe-infra` in the copy's `pins.yaml`.

```mermaid
---
config:
  theme: base
  look: neo
  fontFamily: Inter, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif
  flowchart:
    curve: linear
    nodeSpacing: 40
    rankSpacing: 64
    padding: 18
    wrappingWidth: 280
    htmlLabels: true
  elk:
    preset: modelOrder
    nodePlacementStrategy: BRANDES_KOEPF
    nodePlacementAlignment: BALANCED
  themeVariables:
    fontSize: 15px
    lineColor: "#64748B"
    primaryTextColor: "#0F172A"
    nodeBorder: "#334155"
    clusterBorder: "#0072B2"
    edgeLabelBackground: "#FFFFFF"
  themeCSS: >-
    p{margin:0}
    .node[data-look] rect,.node[data-look] path,.node[data-look] polygon,.node[data-look] .outer-path{filter:drop-shadow(0 1px 2px rgba(15,23,42,.10)) drop-shadow(0 6px 14px rgba(15,23,42,.10))}
    .node rect{rx:10px;ry:10px}
    .cluster rect{rx:16px;ry:16px}
    .node .label div{min-width:150px}
    .node.decision .label div{min-width:0}
    .cluster[data-look] rect{filter:none}
    .nodeLabel{line-height:1.35}
    .nodeLabel b{font-weight:600;font-size:15px;letter-spacing:-0.01em}
    .nodeLabel span{font-size:12.5px;font-weight:400;color:#334155}
    .cluster-label span.nodeLabel{display:inline-block;background:#FFFFFF;color:#0B2A3F;border:1.5px solid #0072B2;border-radius:999px;padding:2px 12px;font-size:11.5px;font-weight:700;letter-spacing:.09em;text-transform:uppercase}
    .flowchart-link{stroke-width:1.75px}
    .labelBkg{background:transparent!important}
    span.edgeLabel{display:inline-block;background:#FFFFFF!important;color:#1E293B;border:1px solid #94A3B8;border-radius:999px;padding:2px 10px;font-size:12px;font-weight:500}
    span.edgeLabel p{background:transparent!important}
    span.edgeLabel:empty{display:none}
    .label-icon{width:20px;height:20px;vertical-align:-4px;margin-right:6px}
    .icon-shape path[stroke-width="0"][fill="none"]{fill:#FFFFFF;stroke:#FFFFFF;stroke-width:12px;stroke-linejoin:round}
    .icon-shape p{background:transparent!important;color:#0F172A}
    .ingest .label-icon{color:#0E8A7D}
    .xform .label-icon{color:#7B4FB0}
    .load .label-icon{color:#0072B2}
    .bus .label-icon{color:#A8517F}
    .store .label-icon{color:#00785A}
    .ui .label-icon{color:#D9480F}
    .ext .label-icon{color:#64748B}
---
flowchart LR
  accTitle: L4 Detail -- Template to deployment repo
  accDescr: The dfe-deploy template is copied once into a deployment's own repo. Operators and dfe-engine commit to that repo, and Argo CD in the deployment's cluster reads the deployment's values from it.
  template("<b>dfe-deploy template</b>")
  people("<b>Operators, analysts</b>")
  engine("<b>dfe-engine</b>")
  repo[("<b>Deployment repo</b><br/><span>one per deployment</span>")]
  argo("<b>Argo CD</b><br/><span>in the deployment's cluster</span>")
  template -->|copied once| repo
  people -->|pull requests| repo
  engine -->|commits| repo
  repo -->|overlays| argo
  class repo store
  class people ext
  class engine,argo control
  class template part
  classDef ingest fill:#FFFFFF,stroke:#0E8A7D,stroke-width:3px,color:#0F172A
  classDef xform fill:#FFFFFF,stroke:#7B4FB0,stroke-width:3px,color:#0F172A
  classDef load fill:#FFFFFF,stroke:#0072B2,stroke-width:3px,color:#0F172A
  classDef bus fill:#FFFFFF,stroke:#A8517F,stroke-width:3px,color:#0F172A
  classDef store fill:#FFFFFF,stroke:#00785A,stroke-width:3px,color:#0F172A
  classDef ui fill:#FFFFFF,stroke:#D9480F,stroke-width:3px,color:#0F172A
  classDef ext fill:#F4F6F8,stroke:#94A3B8,stroke-width:1.5px,stroke-dasharray:5 4,color:#0F172A
  classDef decision fill:#FFFFFF,stroke:#9A6700,stroke-width:3px,color:#0F172A
  classDef error fill:#FFFFFF,stroke:#C2410C,stroke-width:3px,color:#0F172A
  classDef control fill:#FFFFFF,stroke:#334155,stroke-width:3px,color:#0F172A
  classDef part fill:#FFFFFF,stroke:#94A3B8,stroke-width:1.5px,color:#0F172A
```

*Figure 1. L4 Detail -- Template to deployment repo.* Up: [L1 Context -- Deployment repo](README.md).

The in-cluster Forgejo repo that dfe-infra stands up when no external repo is set is not yet a copy: it starts with `sizing/` and a values file per app, and [dfe-infra#13](https://github.com/hyperi-io/dfe-infra/issues/13) tracks seeding it from the template at the stack's tag.

A deployment keeps its state in git and reads dfe-infra's charts by reference, and the layout below follows from that split. Each directory's README has the detail for its tree, and [the figure in the docs overview](README.md) shows who reads and writes the repo.

A DFE deployment holds two kinds of state that change on different clocks.

HyperI ships one kind: charts, ApplicationSets, images, operators, tier defaults. The deployment creates the other: which apps run and how many, how big each one is, which sources feed it, which rules and hunts analysts wrote, which OIDC providers authenticate people.

Put both in one repository and a base upgrade either overwrites the deployment's choices or has to be hand-merged forever. Copy the base into the deployment's repository and every upgrade is a merge conflict against files nobody in that deployment wrote.

Every operational change has to be auditable as well, and the deployment has to stay manageable when the engine and the UI are both down. That rules out a database as the authority and it rules out the API as the one way in.

## Git holds the deployment's half

Split the two kinds of state, and make git the authority for the second.

- The base is REFERENCED, never copied in and never a submodule. Argo CD renders dfe-infra's charts at the cluster secret's `dfe.hyperi.io/target_revision`, and each app's chart over OCI by a digest that revision's ApplicationSet pins.
- `pins.yaml` records which stack that revision is. `dfe-ops upgrade apply --push` bumps `base.dfe-infra`, pushes it and moves `target_revision` in step, and dfe-engine reports the stack on `GET /api/v1/system/version`. A hand edit of the pin alone leaves the charts where they were.
- The deployment's state is OWNED outright, in a read-write repository per environment.
- Every mutation is a commit, whoever makes it. dfe-engine commits, operators commit by pull request, and the git history is the audit trail either way. Editing the files directly still works, which keeps a deployment manageable with the control plane down.

This repository is the seed for the second half. Never fork: a fork of a public repo cannot be private, and fork lineage invites merging template history, which the pin model exists to avoid.

## Why `values/` and `infra/` are separate trees

The dfe-infra ApplicationSet's git files generator globs `values/*-values.yaml`, and Argo passes that glob to `git ls-files` as a pathspec. A pathspec without `:(glob)` magic lets `*` match `/`. So `values/infra/kafka-values.yaml` matches the glob and becomes an Argo application.

That single fact drives the layout. `values/` holds app instances and nothing else, not even in a subdirectory, because a subdirectory does not hide a file from the generator. `infra/` therefore sits at the repository root, where a pathspec anchored on `values/` cannot reach it, and takes the values for everything that is not an app instance: ClickHouse, Kafka, DocumentDB, the OTel collector, the network policies, the gateway config.

## The values cascade

Helm applies `-f` files in order and the last wins. Each ApplicationSet stacks dfe-infra's defaults first and this repo's files last:

| Layer | Repo | Read by |
|---|---|---|
| `argocd/values/common.yaml` | dfe-infra | every appset below |
| `argocd/values/<cloud>.yaml` | dfe-infra | every appset below |
| `argocd/values/profile-<profile>.yaml` | dfe-infra | every appset below |
| `argocd/values/apps/...` | dfe-infra | apps and the edge tunnel: `_common.yaml`, then the app's `values.yaml`, `<cloud>.yaml` and `profile-<profile>.yaml` |
| `sizing/<profile>.data-charts.values.yaml`, `sizing/<app>.values.yaml` | here | data and platform |
| `infra/common.yaml` | here | apps, data, platform and edge |
| `infra/<app>.yaml` | here | data, platform and the edge gateway |
| `values/<svc>-<inst>-values.yaml` | here | apps, and the edge tunnel for `values/culvert-*-values.yaml` |

Both edge ApplicationSets add `argocd/values/edge-<flavour>.yaml` after the cloud file. Facts the cluster secret holds, such as the domain and the registry, arrive as Helm parameters and beat every file.

A profile file is a tier DEFAULT, not a lock, so a deployment can declare `clickhouse.mode: external` in `infra/common.yaml` and beat `profile-scale.yaml`. A fact more than one chart consumes belongs in `infra/common.yaml` once, so the network policy, the ClickHouse chart and the loader cannot disagree about it.

## Governed ops

`governance/` is the content behind the engine's governed-operations API, and it is built so that a curated dial cannot become a general-purpose write.

- An action is a bundle of var changes, invoked by name and applied atomically in one commit. An operator granted `action:invoke:<name>` can pull that one lever without holding raw `helmvars:write`, and every invoke supports a dry run that returns the diff and commits nothing.
- Params are closed by construction. An enum lists every value, a numeric has both bounds, and there is no free-string param type. Values substitute whole-value, never into `cls`, `name` or `path`.
- An action may never change a governance class. That is a privilege-escalation guard, enforced at both validate and invoke, and independently by `tools/validate_governance.py`.
- A policy is a list of `cls:name:path` fnmatch patterns that locks matching vars against Tier-1 edits and against actions, unless the caller holds `helmvars:override`. The shipped `baseline` policy locks `image.*`, because image references move through stack pins rather than dials.

A policy governs the API, not the repository. A direct git commit still lands, which is deliberate: git is the authority and the API is a window over it.

## Invariants

These are the ones reading the files will not tell you.

1. Any `values/*-values.yaml` file IS an application. Creating one enables the app, deleting one removes it, and a scratch file spawns a phantom app.
2. An instance file without a `deploy:` block produces no application. The ApplicationSet names the Argo Application from `deploy.service` and `deploy.instance` and renders with `missingkey=error`, so a missing key is a render error and no Application appears.
3. `config/schemas/` is ADDITIVE. An object whose definition sits under a core directory, or whose id the core manifest declares, is rejected by name. A rejection does not stop the core apply: the rest converges and the rejection is reported on `GET /api/v1/system/schema`.
4. There is no DDL Job. dfe-engine applies every ClickHouse object and every bootstrap Kafka topic at its startup, from the `dfe-schemas` wheel inside its image. That is why there is no `dfe-schemas` pin.
5. The data-store mode and storage model are chosen at deploy and rejected by the engine's API afterwards, and node and broker counts can rise but not fall. Changing either on a live deployment is a data migration, not a values edit.
6. Object-store credentials never appear in these files. Both data charts read them from the environment, wired from a Secret the secrets store materialises.
7. Validation here is structural. A chart renaming a dial var is caught by dfe-infra's chart validation, which owns the charts these paths point into.
8. Zero governance files is a FAILURE, not a pass. An empty result means the tree moved or the path is wrong, and a validator reporting success having checked nothing is the fault it exists to catch.

Some state is deliberately not here. Per-user UI state (saved searches, dashboards, preferences) lives in the app databases, dfe-hyperdx's in DocumentDB, never in git. Secrets live in the secrets store. Nothing in `config/` is a Kubernetes manifest, and Argo never applies it as one: dfe-engine reads the tree from its clone, and its hunt runner reads `hunts/` and `rules/` from a git-sync volume.
