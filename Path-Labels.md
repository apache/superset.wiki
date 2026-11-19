This page is read by CI. When a pull request changes a file matching one of the paths below, the [wiki labeler workflow](https://github.com/apache/superset/blob/master/.github/workflows/wiki-labeler.yml) adds the label for that section. These labels are informational: they help with filtering and review, and they do not block merging. The label drops off by itself if the PR stops touching those paths.

Edits here take effect within a few minutes, with no pull request needed. The page history is the audit trail. See [Labeling Automation](https://github.com/apache/superset/wiki/Labeling-Automation) for the other pages that drive labels.

## How to edit this page

* Each `## heading` below the line is a label name, exactly as it appears on GitHub.
* Each list item under a heading is a path pattern, relative to the repository root. `**` matches any number of folders, `*` matches within one folder, and `{a,b}` matches either `a` or `b`. Wrap patterns in backticks so the wiki does not turn the asterisks into bold text.
* A section can also have a `Reviewers:` line followed by a list of `@handles`. CI requests a review from each of them when a PR gets the label, once the PR is out of draft. Keep a `Paths:` line above the patterns in that case so the two lists stay apart. No section here names reviewers yet.
* Everything else is ignored by CI, so a note on what the label means is welcome.
* This page can use any label name, with three exceptions: a name containing `hold` (those block merging, and belong on [Audit Hold Paths](https://github.com/apache/superset/wiki/Audit-Hold-Paths)), the showtime labels (the ones starting with the circus tent emoji), and a label another page assigns. CI ignores a section named for one of those.
* CI owns every label listed here: on each push it removes the label from a PR whose files no longer match. So do not list a label that people also apply by hand, or CI will take it off again.
* A label that does not exist in the repository yet is created the first time it is applied. It starts plain grey with no description; set those on the [labels page](https://github.com/apache/superset/labels).
* Every edit is checked by CI. If the page stops reading cleanly, the check fails and GitHub emails you what to fix.

---

# Risk

## risk:db-migration

The PR adds or changes a database migration.

- `superset/migrations/**`

## risk:ci-script

The PR changes a script that CI runs.

- `scripts/**`

## risk:chart-metadata

A chart's `controlPanel` defines the form data keys saved with every chart that uses it, and its `transformProps` reads those keys back when the chart renders. Changing either can break charts and dashboards saved against the previous shape. This covers chart plugins, native filters and chart customizations, wherever they live in the frontend.

- `superset-frontend/**/{controlPanel,transformProps}.{ts,tsx}`
- `superset-frontend/**/config/{controlPanel,transformProps}/index.ts`
- `superset-frontend/src/explore/controlPanels/**`

# Dependencies

## dependencies:python

Python requirements files, `pyproject.toml` files and the `uv` lock file.

- `pyproject.toml`
- `superset-core/pyproject.toml`
- `superset-extensions-cli/pyproject.toml`
- `requirements/**`
- `superset/translations/requirements.txt`
- `RELEASING/requirements.txt`

## dependencies:npm

npm manifests and lock files.

- `superset-frontend/package.json`
- `superset-frontend/package-lock.json`
- `superset-embedded-sdk/package.json`
- `superset-embedded-sdk/package-lock.json`
- `superset-websocket/package.json`
- `superset-websocket/package-lock.json`
- `superset-frontend/packages/**/package.json`
- `superset-frontend/plugins/**/package.json`

# Areas of the codebase

## doc

The documentation site.

- `docs/**`

## api

REST API modules.

- `superset/**/api.py`
- `superset/views/core.py`

# Translations

## i18n

Any translation file. Each language also has its own label below.

- `superset/translations/**`

## i18n:arabic

- `superset/translations/ar/**`

## i18n:brazilian

- `superset/translations/pt_BR/**`

## i18n:catalan

- `superset/translations/ca/**`

## i18n:chinese

- `superset/translations/zh/**`

## i18n:czech

- `superset/translations/cs/**`

## i18n:dutch

- `superset/translations/nl/**`

## i18n:finnish

- `superset/translations/fi/**`

## i18n:french

- `superset/translations/fr/**`

## i18n:german

- `superset/translations/de/**`

## i18n:italian

- `superset/translations/it/**`

## i18n:japanese

- `superset/translations/ja/**`

## i18n:korean

- `superset/translations/ko/**`

## i18n:latvian

- `superset/translations/lv/**`

## i18n:maori

- `superset/translations/mi/**`

## i18n:persian

- `superset/translations/fa/**`

## i18n:polish

- `superset/translations/pl/**`

## i18n:portuguese

- `superset/translations/pt/**`

## i18n:romanian

- `superset/translations/ro/**`

## i18n:russian

- `superset/translations/ru/**`

## i18n:serbian

- `superset/translations/sr/**`

## i18n:serbian-latin

- `superset/translations/sr_Latn/**`

## i18n:slovak

- `superset/translations/sk/**`

## i18n:slovenian

- `superset/translations/sl/**`

## i18n:spanish

- `superset/translations/es/**`

## i18n:tamil

- `superset/translations/ta/**`

## i18n:thai

- `superset/translations/th/**`

## i18n:traditional-chinese

- `superset/translations/zh_TW/**`

## i18n:turkish

- `superset/translations/tr/**`

## i18n:ukrainian

- `superset/translations/uk/**`

# Sub-projects and monorepo packages

## plugins

Chart plugins in the frontend monorepo.

- `superset-frontend/plugins/**`

## packages

Shared packages in the frontend monorepo.

- `superset-frontend/packages/**`

## embedded

The embedded SDK.

- `superset-embedded-sdk/**`

## github_actions

GitHub Actions workflows and local actions.

- `.github/actions/**`
- `.github/workflows/**`

## docker

Docker images and Compose files.

- `docker/**`
- `**/Dockerfile*`
- `docker-compose*.yml`
