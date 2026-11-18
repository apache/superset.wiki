Some of the labels on Apache Superset pull requests and issues are applied automatically. The settings for that automation live on wiki pages, so committers can update them without opening a pull request, and every change is kept in the page history.

## Pages that drive labels

| Page | What it controls | Workflow |
|---|---|---|
| [Label Rosters](https://github.com/apache/superset/wiki/Label-Rosters) | Labels applied to PRs and issues based on who opened them, for example `utsc2026` for students in the UTSC 2026 course | [author-labeler.yml](https://github.com/apache/superset/blob/master/.github/workflows/author-labeler.yml) |
| [Audit Hold Paths](https://github.com/apache/superset/wiki/Audit-Hold-Paths) | `hold:audit-*` labels applied to PRs that change sensitive paths (CI workflows, CI scripts, `.asf.yaml`, maps, the extensions API, default config). These block merging until a reviewer removes them. | [wiki-labeler.yml](https://github.com/apache/superset/blob/master/.github/workflows/wiki-labeler.yml) |

## Good to know

* CI reads these pages as written. Each page starts with its own editing rules, so read those before changing anything.
* Changes take effect within a few minutes of saving.
* For what the labels themselves mean, see [Understanding Labels](https://github.com/apache/superset/wiki/Understanding-and-Using-Labels).
