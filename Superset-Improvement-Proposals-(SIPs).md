This page collects short abstracts of every [Superset Improvement Proposal (SIP)](https://github.com/apache/superset/issues/5602) that has passed a `[VOTE]` on the dev@ mailing list. Each ratified SIP records an architectural decision, policy, or pattern that the project has agreed on, so this page is a quick frame of reference for contributors, reviewers, and AI agents opening or reviewing pull requests: before proposing a different approach in one of these areas, read the SIP.

Status comes from the [SIP project board](https://github.com/orgs/apache/projects/170). Only SIPs in the **[RESULT][VOTE] Approved**, **In Development**, and **Implemented / Done** columns are listed; proposals still under discussion, in a vote, or denied/closed/discarded are not. Each abstract is a summary only; the linked issue (and its vote thread) is authoritative.

The SIP process itself is defined in [SIP-0](https://github.com/apache/superset/issues/5602), and status tracking in [SIP-100](https://github.com/apache/superset/issues/25218). To propose a new SIP, open an issue using the SIP template.

**Contents**

* [Approved, awaiting implementation](#approved-awaiting-implementation) (10)
* [In development](#in-development) (29)
* [Implemented](#implemented) (76)

## Approved, awaiting implementation

_Passed a vote; implementation has not substantially started._

### SIP-127: User Preferences
**Stage:** [RESULT][VOTE] Approved · **Proposed:** 2024 · [#28047](https://github.com/apache/superset/issues/28047)

Introduces per-user preferences that override deployment-wide defaults, enabling settings such as timezone, light/dark mode, and decal patterns for accessibility. A new config defines the defaults, and a User Preferences page lets each user override them. Preferences are stored as a versioned, typed JSON document (a `TypedDict` in the backend) in the `key_value` table, served by a CRUD API at `/api/v1/user_preferences/`, and loaded into Redux at page start, moving away from bootstrap data. Updates are guarded with `KeyValueDistributedLock`. The feature sits behind a feature flag until stable, with later experimental preferences behind their own flag. Global configuration for such settings was rejected.

### SIP-143: Global Async Task Framework
**Stage:** [RESULT][VOTE] Approved · **Proposed:** 2024 · [#29839](https://github.com/apache/superset/issues/29839)

Replaces SIP-39 and SIP-141 with a single Global Async Task Framework for Celery-based work such as SQL Lab queries, async chart queries, thumbnails, alerts and reports, and scheduled jobs, which lacked deduplication, cancellation, and visibility and duplicated code. A new ephemeral `AsyncTask` model keyed by a string identifier provides locking to deduplicate tasks, and a UI lets admins see and cancel all tasks and users see their own. Tasks use a shared decorator that supports cancellation. WebSockets become the only notification mechanism, so long polling is deprecated for both chart and SQL Lab queries and the WebSocket server becomes mandatory for them. Migration proceeds in phases: thumbnails, then async chart queries, then remaining tasks.

### SIP-145: Proposal for Embeddable Charts using the same mechanism as #17187
**Stage:** [RESULT][VOTE] Approved · **Proposed:** 2024 · [#30075](https://github.com/apache/superset/issues/30075)

Extends the guest-token embedding approach of SIP-75 (embedded dashboards) to individual charts, so charts can be embedded without the viewer logging in to Superset or having an account. It adds `GET`/`POST`/`DELETE` endpoints at `/api/v1/chart/{pk}/embedded`, a new `embedded_charts` table referencing `slices`, and views at `/embedded/chart/{uuid}` and `/embedded/dashboard/{uuid}`. The older `/embedded/{uuid}` dashboard route behaves like the new dashboard route and is to be deprecated and removed in a later version.

### SIP-181: API Semantic Versioning Policy
**Stage:** [RESULT][VOTE] Approved · **Proposed:** 2025 · [#34506](https://github.com/apache/superset/issues/34506)

This SIP set the policy for versioning Superset's REST API independently of the application. Versions are sequential and appear in the URL (`/api/v1`, `/api/v2`). No breaking change may be pushed to an existing API version; breaking changes go only into a new version. Deprecation applies to whole API versions rather than individual endpoints, and the `@deprecated` marker refers to API versions, not app versions. A new API version may ship in any release, but an old version is removed only in a major Superset release, and at most two API versions are supported at once. The Superset frontend should run against a single API version rather than mixing versions.

### SIP-184: Proposal for migrating from react-dnd and react-sortable-hoc to dnd-kit
**Stage:** [RESULT][VOTE] Approved · **Proposed:** 2025 · [#35157](https://github.com/apache/superset/issues/35157)

The React 18 upgrade required rewriting all `react-dnd` usages anyway, and `react-dnd` and `react-sortable-hoc` were unmaintained. The SIP decided to replace `react-dnd`, `react-dnd-html5-backend` and `react-sortable-hoc` entirely with `dnd-kit` (`@dnd-kit/core`, `sortable`, `modifiers`, `utilities`) for dashboards, filters and other drag-and-drop UI, citing smaller bundles, active maintenance and built-in accessibility. Alternatives including `react-beautiful-dnd`, `@hello-pangea/dnd`, Atlassian's pragmatic-drag-and-drop and an in-house abstraction were rejected. New drag-and-drop code should use `dnd-kit`, not the removed libraries.

### SIP-202: Proposal for API Key Authentication
**Stage:** [RESULT][VOTE] Approved · **Proposed:** 2026 · [#37971](https://github.com/apache/superset/issues/37971)

Session cookies and short-lived FAB JWTs did not suit long-running programmatic access such as MCP clients and CI pipelines. The SIP adds user-managed API keys implemented in Flask-AppBuilder rather than Superset, so `@protect()` and `@has_access` accept `Authorization: Bearer sst_...` headers everywhere and the MCP service inherits validation through `SupersetSecurityManager`. Keys carry an `sst_` prefix, are stored only as hashes and shown once, can expire and be revoked, and expose a UUID externally alongside an integer primary key. A `scopes` column exists from the start for later scoped permissions aligned with SIP-131. Keys are intended to become the single long-lived programmatic auth mechanism, eventually displacing FAB's short-lived JWTs.

### SIP-226: Integrating Superset client tools for AI agent applications
**Stage:** [RESULT][VOTE] Approved · **Proposed:** 2026 · [#43488](https://github.com/apache/superset/issues/43488)

SIP-187's MCP tools were backend-only, which made live, on-screen edits awkward. This SIP defines frontend "client tools": plain objects with a name, description, JSON Schema input and handler, registered through `chat.registerClientTool(s)` on `@apache-superset/core` and read fresh by a chat extension via `chat.getTools()`. The host automatically prefixes tool names with the extension id (core tools use `core.`), and names follow a `surface__name` convention. The governing rule: client tools only manipulate what is currently on screen or prepare payloads, while anything persistent, server-side or data-fetching must use a backend MCP tool and must not be duplicated as a client tool. Core tools reach Redux only through `@apache-superset/core` namespace functions.

### SIP-228: SQL Lab LeftBar Extension Panel
**Stage:** [RESULT][VOTE] Approved · **Proposed:** 2026 · [#44353](https://github.com/apache/superset/issues/44353)

SQL Lab's left sidebar was a single hardcoded panel that extensions could not add to. The SIP turns it into an icon rail with one active panel at a time, built on a generic primitive in the `views` module rather than a SQL Lab-specific API: `views.registerViewContainer(location, { id, name, icon, order })` registers a rail slot, and the existing `views.registerView` can target that container's id, mirroring VS Code's viewsContainers and views. The built-in Explorer and Settings register through the same public API, and users can reorder or hide items. Registering a view at an unknown location, or a duplicate container id, is rejected with a warning and an inert `Disposable` rather than thrown. With no extensions the layout is unchanged.

### SIP-230: Proposal for an optional download reason on data exports
**Stage:** [RESULT][VOTE] Approved · **Proposed:** 2026 · [#44512](https://github.com/apache/superset/issues/44512)

Adds an opt-in `REQUIRE_DOWNLOAD_REASON` config setting (default `False`) that asks users why they're downloading data before a CSV or XLSX export from Explore, a dashboard, or SQL Lab, so the reason lands in the Action Log next to the export event. With it on, the CSV/XLSX export endpoints reject a request without a non-blank `download_reason` parameter with a SIP-40 `400` error, and scheduled reports fill in `Scheduled report: <name> (id=<id>)` themselves so they keep working. JSON, image, and PDF exports aren't affected. It's a regular config key rather than a feature flag, since it's a long-lived deployment policy and the flag list should stay short, and nothing new is stored: no new table, because the event logger already records the parameter. API clients calling the export endpoints have to pass the reason once an operator turns the setting on. Reference implementation: #44499.

### SIP-246: Proposal for separating what a data source is from how it is explored
**Stage:** [RESULT][VOTE] Approved · **Proposed:** 2026 · [#46736](https://github.com/apache/superset/issues/46736)

Agrees that each explorable source (saved datasets, SQL Lab queries, semantic views) declares once what it supports, and every screen reads that declaration instead of checking what kind of source it is. No source, datasets included, is the template for the others. So new code shouldn't decide what to show or send with checks like `is_semantic_view` or `type === 'query'`; it should read the source's declared operations. The only code approved so far is step 1: an optional, additive `operations` list on the datasource-info endpoint (draft [#46592](https://github.com/apache/superset/pull/46592)), with no migration, SDK, permission, or behavior change. The proposed operations are `RAW_ROWS`, `ADHOC_METRICS`, `ROW_SAMPLE`, `FILTERED_ROWS`, and `SQL_HANDOFF`, each named for what the source does rather than the screen that uses it, and a missing list means unknown, not supported. Operations say what a source can do, not who may do it, so row-level security stays separate. Splitting `Explorable` into smaller roles, shared request validation, and other sources are left to later proposals.

## In development

_Passed a vote; implementation is under way. New work in these areas should follow the SIP._

### SIP-36: Proposal for standardizing use of TypeScript
**Stage:** In Development · **Proposed:** 2020 · [#9101](https://github.com/apache/superset/issues/9101)

Following the gains from requiring Python type hints, this SIP made TypeScript the preferred frontend language. New frontend files must be written in TypeScript, and migrating existing code when modifying it is encouraged but not required, with CONTRIBUTING.md updated accordingly. Flow was rejected because of its much smaller adoption, and leaving JavaScript untyped was rejected for the bug and productivity reasons that motivated the change. Don't add new `.js`/`.jsx` files to the frontend.

### SIP-50: Proposal for using ECharts as our main charting library
**Stage:** In Development · **Proposed:** 2020 · [#10418](https://github.com/apache/superset/issues/10418)

Superset's core charts relied on `nvd3`, which was unmaintained and had been forked, plus a patchwork of other libraries that produced visual and API inconsistency. This SIP standardized on Apache ECharts as the primary library for core visualizations shipped with Superset, chosen for its breadth, active community, Apache governance, canvas rendering, theming and i18n support. New ECharts-based chart plugins progressively replace legacy charts through the plugin interface, with feature flags and database migrations to move users over. New core chart types should be built on ECharts; other libraries remain acceptable only for community or third-party plugins outside the core set.

### SIP-56: Adopt React Testing Library for testing React components
**Stage:** In Development · **Proposed:** 2020 · [#11688](https://github.com/apache/superset/issues/11688)

Enzyme lagged behind React (incomplete hook support, no React 17 support) and encouraged tests coupled to component internals. This SIP adopted React Testing Library (RTL), which tests what users see rather than implementation details, and added `@testing-library/react` and `@testing-library/jest-dom` to the frontend. Enzyme and RTL were allowed to coexist during a gradual migration. New React component tests should be written with RTL, not Enzyme.

### SIP-61: Improve the organization of front-end folders
**Stage:** In Development · **Proposed:** 2021 · [#13632](https://github.com/apache/superset/issues/13632)

The frontend `src` folder mixed organization by page, feature and technical layer, used inconsistent naming, and kept tests in a separate `spec` tree that drifted from the source. This SIP adopted a feature-based, modular structure: shared components in `components`, shared hooks in `hooks`, pages and features each owning their own components, actions and reducers, plus `assets`, `setup`, `types` and `utils` folders. Tests, stories and mocks are colocated with the code they cover rather than in `spec`, and folder names use camelCase. Components used by a single page belong inside that page's folder. The restructure was planned as incremental small PRs, with end-to-end tests kept outside `src`.

### SIP-82: Improving Superset Theming
**Stage:** In Development · **Proposed:** 2022 · [#20159](https://github.com/apache/superset/issues/20159)

A proof of concept showed that many parts of Superset ignored theme changes. This SIP laid out the work needed for a themeable UI: standardize access to the theme instead of importing the theme object directly, remove the remaining LESS and plain CSS files in favor of Emotion, eliminate hard-coded colors and typography, add lint rules flagging non-themed styles, migrate server-rendered pages to the React client, and restructure the theme (background categories, simplified text and functional colors, typography presets). It also weighed how to apply the theme to Ant Design, noting that Ant Design 5's CSS-in-JS support would reduce custom overrides. Styles should use theme tokens rather than hard-coded values.

### SIP-92: Proposal for restructuring the Python code base
**Stage:** In Development · **Proposed:** 2022 · [#20630](https://github.com/apache/superset/issues/20630)

The backend `superset` package had grown organically into many feature-oriented top-level folders, scattering APIs, commands and DAOs and obscuring the layering adopted in SIP-35. This SIP proposed reorganizing the Python code by function rather than by business feature: APIs (v1 REST and legacy) under blueprints, commands in `commands/`, DAOs in `daos/`, thin SQLAlchemy models in `models/`, and the SQL engine (engine specs, query execution, validators, result sets) under a single engine package. The layering is that APIs and the CLI call commands, commands use DAOs, and DAOs interact with models; views should contain only non-API HTML endpoints. The restructure is piecemeal, component by component.

### SIP-97: Import Option to Overwrite Cascading Assets of Existing Item
**Stage:** In Development · **Proposed:** 2023 · [#24660](https://github.com/apache/superset/issues/24660)

When importing a dashboard or chart, dependent assets such as charts, datasets and databases were not overwritten, forcing manual updates to keep them consistent. This SIP proposed an import option to overwrite cascading items, with additional toggles to overwrite each dependent group individually (for example, charts or datasets when importing a dashboard), presented in the import confirmation prompt.

### SIP-99: Proposal for correctly handling business logic
**Stage:** In Development · **Proposed:** 2023 · [#25048](https://github.com/apache/superset/issues/25048)

An umbrella SIP for backend best practices around SQLAlchemy sessions, atomic units of work, and model and business validation. Restructuring work under SIP-92 showed that these were often misunderstood, which produced redundant or overly complex DAOs, Commands, event handlers, and tests. The details live in four sub-proposals: SIP-99A (managing SQLAlchemy sessions), SIP-99B (defining the "unit of work"), SIP-99C (where model and business validation belongs), and SIP-99D (consolidating create, update, and upsert operations). Together they aim to simplify code and tests, make the business layer the atomic unit of work, follow DRY, and give contributors clear guidance and examples of accepted code standards.

### SIP-99A: Primer on managing SQLAlchemy sessions
**Stage:** In Development · **Proposed:** 2023 · [#25107](https://github.com/apache/superset/issues/25107)

Part of the SIP-99 series, this primer sets out how to use SQLAlchemy sessions correctly, since they were frequently mismanaged. The rule is to use the Flask-SQLAlchemy scoped session (`db.session`) for the lifetime of a request so there is a single transaction and the unit of work stays atomic. Developers should not commit unnecessarily: read-only code needs no commit, objects already persistent in the session do not need to be re-merged, and pending or flushed objects can be queried without committing. Tests should not commit data merely to make it visible to code sharing the same session. The plan was a wiki page of rules, follow-up PRs fixing violations, and new PRs adhering to them.

### SIP-99B: Proposal for (re)defining a "unit of work"
**Stage:** In Development · **Proposed:** 2023 · [#25108](https://github.com/apache/superset/issues/25108)

Part of the SIP-99 series, this decides that Commands, not DAOs, own the database transaction and represent the "unit of work", reaffirming SIP-35. DAOs must not commit or roll back; Commands frame their work with `db.session.begin_nested()` so operations commit or roll back atomically and Commands can be chained. Where no Command exists, the REST endpoint serves as the atomic unit. SQLAlchemy event handlers are discouraged; when used, they must share the mapped instance's session rather than opening their own, and business logic in them should move to the database or Command layer. Tests should run inside a nested transaction that is rolled back on teardown. Flask-AppBuilder's own explicit commits need to be neutralized or changed upstream.

### SIP-99C: Proposal for model and business validation
**Stage:** In Development · **Proposed:** 2023 · [#25828](https://github.com/apache/superset/issues/25828)

Part of the SIP-99 series, this sets where validation belongs. Validation should happen at the lowest possible level, in order of preference: database constraints (UNIQUE, FOREIGN KEY, CHECK), then SQLAlchemy `validates()`, then DAOs, then Commands. DAOs and Commands should mainly validate business rules such as ownership and access control. Code should "ask for forgiveness, not permission": attempt the write inside `try`/`except` and rely on constraints, rather than checking first, which is redundant and racy. `BaseCommand.validate()` is to be removed in favor of validating in place during `run()`, and validation must not mutate Command state. The plan includes a wiki page of rules and PRs fixing existing violations.

### SIP-99D: Proposal for consolidating Command/DAO create, update, and upsert operations
**Stage:** In Development · **Proposed:** 2023 · [#25830](https://github.com/apache/superset/issues/25830)

Part of the SIP-99 series, this decides to merge separate create and update Commands and DAOs into a single upsert operation. Create and update logic differed mainly by the presence of a primary key, yet existed as near-duplicate classes (for example the RLS rule and chart Commands) that had drifted into subtle, unexplained inconsistencies. The upsert should use SQLAlchemy's `session.merge()` to distinguish inserts from updates, and Commands and DAOs should support bulk upserts, following the earlier consolidation of `BaseDAO.delete` and `bulk_delete`. As with the rest of SIP-99, the plan was a wiki page of rules, PRs fixing existing code, and new code following the pattern.

### SIP-110: Proposal for Alert & Report Modal with Dashboard Filters and Tabs
**Stage:** In Development · **Proposed:** 2023 · [#26183](https://github.com/apache/superset/issues/26183)

Extends the alert and report modal so dashboard reports can apply the dashboard's native filters and target specific tabs, and reorganizes the modal's fields for clarity. Filters and tabs are pulled from the selected dashboard: a searchable dropdown lists only that dashboard's native filters, and a tab selector is built from the dashboard's position data. The chosen filter state and active tabs are saved in the report schedule's `extra` JSON field and used to generate a permalink when the report runs. The feature ships behind a feature flag because dashboards with many complex filters or tabs may not benefit. Adding controls to the existing UI and pasting a dashboard permalink into the modal were rejected.

### SIP-111: Proposal for improved database, schema, and table selection UI in SQL Lab sidebar
**Stage:** In Development · **Proposed:** 2024 · [#26395](https://github.com/apache/superset/issues/26395)

Redesigns the SQL Lab left sidebar around a tree view. Collapsing the sidebar hid the database and schema selectors, the table dropdown was hard to navigate, and table metadata was shown apart from table selection. The database selector stays, with a catalog selector beneath it for databases that support catalogs, while schemas and tables move into a tree. Table metadata, including column schema and preview, is merged into the tree, and a search box highlights matches across fetched catalog, schema, and table metadata. Action buttons appear on hover and a force-refresh is included. A tree rooted at the full database list was dropped for performance and catalog complexity. No new dependencies or migrations are needed.

### SIP-114: Proposal for Google Sheets Export
**Stage:** In Development · **Proposed:** 2024 · [#26390](https://github.com/apache/superset/issues/26390)

Adds Google Sheets as an export target for SQL Lab results and chart reports, and introduces a small framework for future export methods. In SQL Lab, "Download to CSV" becomes an "Export" dropdown; a new frontend page performs the export and opens the sheet, and reports gain a "Send as Google Sheets link" option. New endpoints are added under `/api/v1/sqllab/export/<client_id>/`, with a format-specific CSV route alongside the existing one. The feature is gated by the `GOOGLE_SHEETS_EXPORT` flag, configured with a service account, and installed through an optional `superset[gsheets-export]` extra that adds the MIT-licensed `gspread` package. No migrations are required.

### SIP-149: Proposal for Kubernetes Operator for Apache Superset
**Stage:** In Development · **Proposed:** 2024 · [#31408](https://github.com/apache/superset/issues/31408)

Introduces a Kubernetes Operator for Superset, built with the Go-based Operator SDK and kept in a separate Apache repository (preferably `apache/superset-kubernetes-operator`). Helm's static templates, duplication, and weak testing and lifecycle support made the chart hard to maintain. A main Superset custom resource, similar to the Helm `values.yaml`, is reconciled into per-component resources (web, async worker, scheduler), adding garbage collection, metrics, and better testing. It does not manage PostgreSQL or Redis. The Helm chart is to be deprecated once the Operator is stable. The SIP template gains a section for Operator impact, and Operator releases must cover all supported Superset versions with version bound checks.

### SIP-151: The vision for a new Superset Plugins Architecture
**Stage:** In Development · **Proposed:** 2025 · [#31932](https://github.com/apache/superset/issues/31932)

Sets the direction of moving feature-specific logic out of Superset's core and into a modular extension architecture, inspired by VS Code, so organizations can extend Superset without forking or editing core files. The SIP-6 chart plugin system still required forking and was largely undocumented. The vision includes an SDK with defined interfaces, a developer portal as first-class documentation, and governance for new plugin types. Follow-up SIPs, tagged `plugin-architecture`, cover the developer portal, SQL Lab tools, chart visualizations, dashboard components, Explore controls, database connectors, and the security model, plus cross-cutting concerns such as security of untrusted code, SemVer-versioned interfaces, packaging, and inter-plugin communication. Naming conventions were left open.

### SIP-152: User Groups for Simplified User and Role Management
**Stage:** In Development · **Proposed:** 2025 · [#32116](https://github.com/apache/superset/issues/32116)

Adds user groups: a group contains users and roles, and users inherit every role of every group they belong to, while direct role assignment remains for backward compatibility. Groups are implemented in Flask-AppBuilder (new `ab_group`, `ab_group_user`, `ab_group_role` tables, a model view with permissions, and REST endpoints under `/api/v1/security/groups/`), since FAB owns the user and role models and permission checks. Superset adds migrations, grants the new permissions to admins, and updates data-access checks to account for group-inherited roles. Later phases, tied to SIP-126, replace owner references with a subject model (user, group, or role), add viewers to dashboards and charts, and remove datasource access permissions and dashboard draft status.

### SIP-160: Proposal for Customizable Drill-to-Detail Chart
**Stage:** In Development · **Proposed:** 2025 · [#32793](https://github.com/apache/superset/issues/32793)

Drill-to-Detail showed the full dataset with raw column names and no export, which was unhelpful when one dataset backs many charts. The SIP proposed making the drill-to-detail view configurable per chart: a new "Drilldown Options" section in the chart control panel lets authors pick which dataset columns appear, the view reuses the custom labels already defined at the dataset level, and an optional button exports the displayed rows to CSV. Unconfigured charts keep the existing behavior. Embedding an arbitrary chart inside the drill-to-detail view was considered and rejected as too complex.

### SIP-161: Translating Superset asset metadata
**Stage:** In Development · **Proposed:** 2025 · [#32854](https://github.com/apache/superset/issues/32854)

Proposed by the Open edX community, this SIP adds translation of user-authored asset metadata (dashboard and chart titles, axis and metric labels, and similar fields). Translations are stored in a single `i18n_translations` table keyed by asset UUID, default text and language, rather than per-field `_i18n` columns (the SIP-60 approach) or build-time language packs (SIP-153, rejected). Models declare "templated fields" that are rendered through an `i18n` Jinja filter, falling back to the default text. The feature sits behind a feature flag and only activates with more than one configured language, so single-language deployments pay no cost. Translations travel with asset export/import bundles, and translations of Superset's built-in UI remain separate and user-managed. The first implementation landed in [#40679](https://github.com/apache/superset/pull/40679) (asset metadata translated through a configurable hook); native filter names, search on translated text, and axis labels and other free-form chart text are tracked as follow-ups in [#46652](https://github.com/apache/superset/issues/46652).

### SIP-165: Filters on Datasets and Explore
**Stage:** In Development · **Proposed:** 2025 · [#33148](https://github.com/apache/superset/issues/33148)

Metrics could be saved on a dataset and reused, but filters had to be rebuilt in every chart. This SIP adds saved filters at the dataset level, modeled directly on saved metrics: a new `SqlFilter` model and `sql_filters` table related to `SqlaTable`, exposure through the Dataset REST API and its commands and schemas, a Filters tab in the dataset editor, and a Filters section in Explore where saved filters can be dragged or selected. Permissions to edit filters follow the same dataset permissions that govern metrics and columns. Existing charts and datasets are unaffected.

### SIP-174: Proposal for Guest User Attributes in Embedded Dashboards
**Stage:** In Development · **Proposed:** 2025 · [#33922](https://github.com/apache/superset/issues/33922)

Embedded dashboards using guest tokens could not pass per-user context into dataset queries beyond static RLS rules. The SIP adds an optional `attributes` dictionary to the guest token user payload, stored on the `GuestUser`, and a Jinja macro `get_guest_user_attribute(name, default=None)` for use in dataset SQL. Attributes are carried in the signed, stateless JWT and are included in query cache keys. Extending RLS rules, HTTP headers, database-stored attributes and config-based attributes were all rejected. The change is backward compatible and needs no database migration.

### SIP-177: Proposal for SQL Lab Extensions
**Stage:** In Development · **Proposed:** 2025 · [#34162](https://github.com/apache/superset/issues/34162)

Following SIP-151, this SIP made SQL Lab the first host for Superset's extension architecture, modeled on VS Code extensions, and adopted the term "extensions" in place of "plugins." Its guiding principles: a lean core where built-in features use the same APIs as extensions, explicit and documented contribution points declared in an `extension.json` manifest, versioned semver APIs, lazy activation, and reuse of the same patterns across other modules. Shared building blocks live in `@apache-superset/core` (frontend) and `apache-superset-core` (backend), and a `apache-superset-extensions-cli` scaffolds, builds and bundles extensions into `.supx` packages loaded via Webpack Module Federation. Extensions should depend on these core packages and contribution points, not on Superset internals.

### SIP-182: Semantic Layer Support in Apache Superset
**Stage:** In Development · **Proposed:** 2025 · [#35003](https://github.com/apache/superset/issues/35003)

Semantic layers had been integrated as pseudo-databases and pseudo-datasets, stacking a second semantic layer on top of Superset's dataset and forcing query generation through SQLAlchemy and SQL re-parsing. The SIP introduces an `Explorable` Python protocol that is concerned only with chart building and returns a DataFrame from a `QueryObject`, decoupling Explore from datasets and SQLAlchemy and replacing the tightly coupled `ExploreMixin`. It also adds a new class of semantic layer connections, separate from database connections, with an explicit implementation mapping (no SQLAlchemy URI inference), delivered as extensions, plus a lightweight model for semantic views. Explore adapts so semantic models disable ad hoc metrics and custom SQL where unsupported.

### SIP-187: Proposal for Model Context Protocol (MCP) Service - Revised Architecture
**Stage:** In Development · **Proposed:** 2025 · [#35498](https://github.com/apache/superset/issues/35498)

Revising SIP-171's ASGI-inside-Flask plan, this SIP adopts a standalone FastMCP service (`superset/mcp_service`) that imports Superset as a library, letting LLM agents list, create and edit charts, dashboards, datasets and SQL Lab queries over MCP. Its core rule: MCP tools must reuse Superset's existing commands and DAOs for business logic and security (RBAC, RLS) rather than reimplementing them; `BaseDAO` gained generic `list()` and `count()` methods to make this possible without Flask-AppBuilder. Tool schemas use Pydantic, with the explicit note that this does not imply a Superset-wide move away from Marshmallow. Tools follow a preview-first workflow, extensions can register their own tools, and logging and audit are built in.

### SIP-208: Soft Delete for Charts, Dashboards, and Datasets
**Stage:** In Development · **Proposed:** 2026 · [#39464](https://github.com/apache/superset/issues/39464)

Deleting a chart, dashboard or dataset removed it permanently. The SIP replaces hard deletes with soft deletes: a `SoftDeleteMixin` adds a `deleted_at` column, a global `do_orm_execute` listener hides soft-deleted rows from every ORM SELECT, and `BaseDAO.delete()` routes to soft delete for models with the mixin. Restore commands and `/restore` endpoints keyed by UUID bring objects back, labeled Archive and Unarchive in the UI, and list endpoints gain an opt-in filter to show archived rows. Deletes do not cascade to dependent charts. Developers must delete through ORM-level `BaseDAO.delete()` rather than Core bulk `delete()` statements, and avoid `session.get()` for these models, since both bypass the filter; `skip_visibility_filter` is the sanctioned way to see deleted rows.

### SIP-210: Entity Version History for Dashboards, Charts, and Datasets
**Stage:** In Development · **Proposed:** 2026 · [#39492](https://github.com/apache/superset/issues/39492)

Every save to a dashboard, chart or dataset overwrote its previous state. This backend-only SIP adds automatic version history using SQLAlchemy-Continuum shadow tables for `Dashboard`, `Slice`, `SqlaTable` and their child columns, metrics and chart memberships. Saves that change only excluded metadata (owners, roles, tags, audit columns) or produce content-identical values create no version. A diff-on-flush listener records structured per-field changes, restore is non-destructive and creates a new version, and a Celery task prunes history after a configurable retention period (default 30 days). New `/versions/` list and restore endpoints are keyed by UUID, and save responses carry an informational `ETag` for later optimistic locking. Restore reverts only the asset itself, not its dependencies.

### SIP-232: Proposal for Canvas, the document that places widgets
**Stage:** In Development · **Proposed:** 2026 · [#44989](https://github.com/apache/superset/issues/44989)

Canvas is proposed as the next generation of dashboards, companion to SIP-231's widgets. Dashboards stored as whole `position_json` blobs with frontend-only nesting rules and last-write-wins saves proved hard for agents to edit safely. A canvas is a flat map of placements keyed by readable slug ids, changed through small, server-validated operations; invalid writes are rejected with a JSON-pointer path. Edits happen in private drafts published as versioned revisions that can be restored. Containers such as tabs, groups and the filter bar are themselves widgets, and filter scope follows the layout by default with explicit per-placement overrides. Content widgets are always standalone entities placed by reference. Readable ids were chosen after agent evaluations showed lower cost. Existing dashboards keep working, with conversion phased.

### SIP-235: Proposal for navbar extension points and extension-owned pages
**Stage:** In Development · **Proposed:** 2026 · [#45248](https://github.com/apache/superset/issues/45248)

Extensions had no way to own a standalone, deep-linkable page or a navbar entry short of `FLASK_APP_MUTATOR` config. Consolidating #44101 and #45522, this SIP adds `global.navbar` and `global.settingsMenu` locations read from the existing `menus` registry, and a host route `/extensions/pages/:pageId` rendering views registered at `global.page`, with no new registry or registration API. `MenuItem` becomes a union requiring exactly one of `page` or `command`, and `navigation.navigateTo` plus location events enable SPA navigation. Contributed items follow the built-ins and cannot displace them. Page ids must be prefixed with the owning extension's id, pages may declare an existing permission to gate visibility, and extension-registered permissions become admin-only by default in role sync.

## Implemented

_Passed a vote and shipped. These describe how Superset works today._

### SIP-0: Superset Improvement Proposals
**Stage:** Implemented / Done · **Proposed:** 2018 · [#5602](https://github.com/apache/superset/issues/5602)

This SIP defined the SIP process itself. Any major new feature or subsystem, or any change to a public interface, requires a SIP. Public interfaces are listed as visualization types, saved chart and dashboard form data, REST endpoints, data passed between backend and frontend, configuration, and CLI tools and arguments. A SIP is a GitHub issue prefixed "[SIP]" with sections for motivation, proposed change, interface changes, new dependencies (with Apache-compatible licenses), migration plan, and rejected alternatives. It is announced on the dev@ list with a [DISCUSS] thread, and acceptance requires a one-week [VOTE] thread on the mailing list with three binding committer votes and no vetoes, after which an implementing PR references the issue.

### SIP-1: Split the Table visualization into two visualizations
**Stage:** Implemented / Done · **Proposed:** 2018 · [#5528](https://github.com/apache/superset/issues/5528)

The Table chart offered two mutually exclusive control sections, `GROUP BY` and `NOT GROUPED BY`, and raised an error when both were filled in, which confused users. This SIP proposed splitting the chart into two entry points, a raw "samples" table and an aggregated table, each with a single Query section. Existing charts using the non-grouped mode were to be reassigned to the new type through a database migration. It was also the first SIP filed under the newly adopted SIP template.

### SIP-2: Deprecate support for python <3.6
**Stage:** Implemented / Done · **Proposed:** 2018 · [#5565](https://github.com/apache/superset/issues/5565)

Supporting both Python 2.7 and 3.x lengthened CI, caused subtle bugs, and blocked use of modern language features. This SIP dropped support for Python versions below 3.6: the old environments were removed from the build matrix, compatibility code such as `from __future__` imports was deleted, and installation docs and the updating notes were revised. It also set a coding convention: prefer f-strings over `str.format()`. Supporting Python 2.7 indefinitely was the rejected alternative.

### SIP-3: Scheduled email reports for Slices / Dashboards
**Stage:** Implemented / Done · **Proposed:** 2018 · [#5294](https://github.com/apache/superset/pull/5294)

This SIP, submitted as a pull request, added scheduled email delivery of dashboards and charts, a long-requested feature. Users define a crontab schedule per dashboard or chart, with a recipient list and an optional mandatory BCC for auditing; charts can be sent as images or as CSV data. Scheduling runs through Celery beat, and each Celery task renders the real dashboard in a headless browser through Selenium webdriver and mails the result. PhantomJS was rejected because Selenium was deprecating it and it could not screenshot individual elements, and linking to hosted image URLs was rejected because of VPN-hosted deployments. Rendering relies on Celery workers plus a Selenium-driven browser.

### SIP-4: [Embeddable Charts] Create Superset JS Client
**Stage:** Implemented / Done · **Proposed:** 2018 · [#5667](https://github.com/apache/superset/issues/5667)

The first of the embeddable-charts SIPs, this proposal created a single JavaScript `SupersetClient` class to handle all asynchronous requests to the backend, including CSRF token handling, authentication checks, and GET/POST/PUT/DELETE calls with configurable headers. It replaced jQuery ajax with `fetch`, and the plan was to refactor existing requests onto the client and later build React data-provider components on top of it, so that other web applications could request Superset data using CORS and forwarded credentials. Frontend code should make backend requests through `SupersetClient` rather than ad hoc ajax or fetch calls. The SIP also raised whether shared `@superset-ui` packages should live in a separate repository, leaning toward yes.

### SIP-5: [Embeddable Charts] Decouple charts from slice and formData
**Stage:** Implemented / Done · **Proposed:** 2018 · [#5680](https://github.com/apache/superset/issues/5680)

As a step toward a chart plugin system, this SIP decoupled every visualization from the `slice` object and the large `formData` blob. Each chart was rewritten to take a DOM element plus an explicit, PropTypes-checked props object, and to raise events to its parent instead of calling `slice` utilities or `setControlValue` directly. A separate adaptor function translates `slice` and `formData` into those props. The rule it established is one-way data flow: chart components receive declared props and emit callbacks, and do not reach into the host application's state. The refactor was completed across essentially all chart types, including NVD3 and deck.gl.

### SIP-6: [Embeddable Charts] Migrate visualization-specific code to js plugin
**Stage:** Implemented / Done · **Proposed:** 2018 · [#5692](https://github.com/apache/superset/issues/5692)

Following SIP-5, this SIP set the direction that visualization plugins should be defined entirely in JavaScript, which meant moving visualization-specific backend code out of `viz.py` over time. It proposed that a plugin export an object containing the adaptor, a query generator that turns form data into a query object, and a description of the post-query dataframe operations to apply. The body is mostly an open discussion of how to separate querying (connector-specific) from dataframe transformations (connector-agnostic) on the backend, including exposing generic pandas-style operations to the frontend. It laid the conceptual basis for the chart data API and the frontend plugin framework.

### SIP-8: Add UI component for user to select and persist category color from Dashboard
**Stage:** Implemented / Done · **Proposed:** 2018 · [#5887](https://github.com/apache/superset/issues/5887)

Category colors in dashboard charts changed between page refreshes, so the same category could appear in different colors. This SIP proposed refactoring color assignment so it is stable, and adding a color picker in the dashboard builder for assigning specific colors to chart categories. The chosen colors are stored in dashboard metadata using the existing dashboard save API rather than a new storage mechanism.

### SIP-9: Remove filter box from chart types and create a filter panel
**Stage:** Implemented / Done · **Proposed:** 2018 · [#5925](https://github.com/apache/superset/issues/5925)

The first of a series on redesigning scoped filters, this SIP established that filters are their own concept rather than a chart type, both in the code architecture and in the UI. It proposed removing Filter Box from the chart types and creating a unified filter-creation UI that combines ad hoc query filters and time filters. It also set the stretch goal of writing new filter code in TypeScript.

### SIP-11: Proposal for deprecating the native Druid NoSQL connector
**Stage:** Implemented / Done · **Proposed:** 2018 · [#6032](https://github.com/apache/superset/issues/6032)

Superset maintained two query connectors, SQLAlchemy and a native Druid REST API connector, each with its own models, tables, views, and frontend logic. That duplication made the data model denormalized, since charts could not have a true foreign key to a datasource. Because Druid gained a SQL interface with a SQLAlchemy dialect through pydruid, this SIP deprecated the native Druid connector so that all engines connect through SQLAlchemy. Any new database engine must be supported through a SQLAlchemy dialect, not a bespoke connector. The plan required migrating Druid records and charts to the SQLAlchemy models and renormalizing the slices table.

### SIP-14: remove dependency on "Yarn" package in favor of `npm`
**Stage:** Implemented / Done · **Proposed:** 2018 · [#6217](https://github.com/apache/superset/issues/6217)

This SIP removed Yarn from the JavaScript build pipeline and standardized on `npm`, on the grounds that npm had addressed its earlier speed and determinism problems and that Yarn added complexity, a non-standard workflow, and a larger dependency tree. Frontend tooling should use `npm` (and npm-compatible packages) rather than Yarn.

### SIP-15: Transparent and Consistent Time Intervals
**Stage:** Implemented / Done · **Proposed:** 2018 · [#6360](https://github.com/apache/superset/issues/6360)

Time range filters behaved inconsistently: Druid used `[start, end)` while SQLAlchemy engines used `[start, end]`, and comparing date strings against timestamp strings lexicographically could silently drop the first day, so "Last week" might cover six days. This SIP adopted a single interval definition for all connectors: start inclusive, end exclusive (`[start, end)`), which captures full periods at any time resolution and keeps adjacent periods from overlapping. Time columns are to be cast to timestamps rather than compared as strings. It also called for the UI to state the interval semantics and the reference time for relative ranges. The change was accepted as breaking.

### SIP-17: Proposal for using new FAB REST API
**Stage:** Implemented / Done · **Proposed:** 2019 · [#7259](https://github.com/apache/superset/issues/7259)

This SIP adopted Flask-AppBuilder's REST API framework (`BaseApi` and `ModelRestApi`, available from FAB 1.13) as the basis for Superset's API, anchored at `/api/v1/<resource>/`. It brought JWT or cookie authentication, Rison-encoded query arguments with schema validation, marshmallow schemas, built-in error handling, and automatic OpenAPI spec generation. The first migration moved the form-data endpoint to a read-only chart resource with filtering, pagination, and ordering, alongside a deprecation path for the old routes. New REST endpoints should be built on FAB's `BaseApi`/`ModelRestApi` under `/api/v1/`, not on the older `ModelView` API methods.

### SIP-18: Scheduling queries from SQL Lab
**Stage:** Implemented / Done · **Proposed:** 2019 · [#7425](https://github.com/apache/superset/issues/7425)

This SIP let users schedule saved queries from SQL Lab so dashboards could be fed by cheap, periodic, incremental queries. The key decision was that Superset does not run the schedule itself: it only stores scheduling metadata in the saved query's `extra` JSON, and an external scheduler such as Airflow or Luigi reads it through the API. The form that collects that metadata is defined by the operator in configuration as a JSON Schema plus UI schema under the `SCHEDULED_QUERIES` feature flag and rendered with react-jsonschema-form. Running the queries on Celery workers was rejected because backfills and alerting would add too much complexity.

### SIP-22: Proposal for changes to time filter to allow for more flexible time range selections
**Stage:** Implemented / Done · **Proposed:** 2019 · [#7604](https://github.com/apache/superset/issues/7604)

The time range picker could only express ranges relative to today, converted units such as months into fixed day counts, and did not show the range actually being applied. This SIP redesigned the picker: defaults are organized by unit of time, months are interpreted as calendar months, a week start date is added, custom ranges can be anchored to a specific date rather than only today, natural-language start and end values are kept, and the resolved time range is always displayed to the user.

### SIP-23: Move SQL Lab storage out of browser localStorage
**Stage:** Implemented / Done · **Proposed:** 2019 · [#7748](https://github.com/apache/superset/issues/7748)

SQL Lab persisted its tabs, queries, and results in browser `localStorage`, so state was lost across browsers, could become corrupted after upgrades, and was capped at about 5 MB, which large result sets exceeded. This SIP moved SQL Lab state to the metadata database through new tab-state and table-schema models. The frontend loads the active tab asynchronously and saves state (with debouncing) on edits, executions, and result loads. Because results are fetched from the server, synchronous queries also need a results backend. Existing `localStorage` state is migrated to the backend when detected.

### SIP-24: Proposal to introduce Flask app factory pattern
**Stage:** Implemented / Done · **Proposed:** 2019 · [#8318](https://github.com/apache/superset/issues/8318)

Superset configured its singletons in `superset/__init__.py`, so importing any part of the package loaded the entire app and the app could not be composed or overridden, for instance in tests or the CLI. This SIP adopted the Flask application factory pattern. Singletons such as the Flask app and AppBuilder are declared in an `extensions` module, a `create_app()` function in `app.py` initializes them and registers views, and the global `superset.app` is removed. Code should reference the running app through `flask.current_app` rather than importing a global app object.

### SIP-29: Add support for row-level security
**Stage:** Implemented / Done · **Proposed:** 2019 · [#8644](https://github.com/apache/superset/issues/8644)

This SIP added row-level security, the ability to show different subsets of a table's rows to different users, which is needed in multi-tenant deployments and had been requested repeatedly. The original proposal attached a key-value "attributes" store to roles and exposed those attributes to query filters, for example through template macros in WHERE clauses. Pre-processing data into per-tenant tables or views was rejected because it does not scale and duplicates dashboards, and a reverse proxy was rejected because it cannot reliably identify the querying user.

### SIP-32: Proposal for moving frontend assets to the base of the repo
**Stage:** Implemented / Done · **Proposed:** 2019 · [#8805](https://github.com/apache/superset/issues/8805)

Frontend code lived inside the Python package at `superset/assets/`, with a Unix symlink that broke on Windows and workarounds in `MANIFEST.in` and the Dockerfile to strip unneeded files. This SIP moved the frontend source to a top-level directory (`superset-frontend/`), removed the symlinks, and configured webpack to emit only the built assets into the Python package. Frontend source belongs in the top-level frontend directory, and only build output is shipped inside the `superset` Python package.

### SIP-34: Proposal to establish a new design direction, system, and process for Superset
**Stage:** Implemented / Done · **Proposed:** 2020 · [#8976](https://github.com/apache/superset/issues/8976)

To address accumulated design debt and inconsistency, this SIP adopted a new holistic design direction and design system for Superset, produced by a community design group with Preset and the design firm Cartel. It set a style guide based on an 8-pixel grid, the Inter UI and Fira Code fonts, and new accessible default color palettes, along with redesigned global navigation, a new home page, list and card views for dashboards and charts, a reworked Explore and SQL Lab, a Data section for datasets and databases, and global search. The work is organized around Superset's core objects: datasets, queries, charts, and dashboards. UI work should follow this design system rather than ad hoc styling.

### SIP-35: Proposal for Improving Superset's Python Code Organization
**Stage:** Implemented / Done · **Proposed:** 2020 · [#9077](https://github.com/apache/superset/issues/9077)

Large catch-all modules, business logic mixed into views and models, circular imports, and deep inheritance made the backend hard to change. This SIP set the backend structure principles: small, focused modules; empty `__init__.py` files; composition over inheritance; and packages organized by resource (dashboards, charts, databases) rather than by product area (SQL Lab, Explore). It introduced two patterns. Commands encapsulate a single business operation, succeed or fail as a unit, and own the database transaction. DAOs hold query logic for a model and must not depend on other DAOs. Views and APIs should stay thin and delegate to commands, and models should stay thin SQLAlchemy objects. Each resource package holds `api.py`, `schemas.py`, `dao.py`, and `commands/`.

### SIP-37: Proposal to implement CSS-in-JS using Emotion
**Stage:** Implemented / Done · **Proposed:** 2020 · [#9123](https://github.com/apache/superset/issues/9123)

Styling was spread across LESS files layered over Bootstrap 3, Bootswatch, and a Cosmo theme, which made changes risky, hard to trace, and blocked upgrades. This SIP adopted Emotion for CSS-in-JS. Theme variables move from LESS into a JS theme supplied through Emotion's `ThemeProvider`, and new components are styled with Emotion's `css` prop, `styled`, or `useTheme`. Existing React-Bootstrap components were to be wrapped in Superset-owned styled components so LESS and Bootswatch could eventually be removed. New styles should use Emotion and theme values rather than new LESS or global CSS. Styled Components, JSS, and Glamorous were rejected, with Styled Components noted as an easy fallback.

### SIP-38: Visualization plugin refactoring
**Stage:** Implemented / Done · **Proposed:** 2020 · [#9187](https://github.com/apache/superset/issues/9187)

Adding a visualization was hard because plugin code was split between the plugin repos and core Superset. This SIP set the goal of moving each plugin's control panel configuration into the plugin itself and deprecating `viz.py` and the `explore_json` endpoint in favor of the visualization-agnostic chart data API, extended with backend post-processing operations and given tests and docs. It also proposed loading plugins dynamically from configuration rather than hardcoding them in a preset, and scripting local plugin development. Data transformation stays on the backend with pandas, since moving it to JavaScript was slower and prevented caching. New charts should use the chart data API, not `viz.py`.

### SIP-39: Global Async Query Support
**Stage:** Implemented / Done · **Proposed:** 2020 · [#9190](https://github.com/apache/superset/issues/9190)

Dashboards with many charts loaded slowly because synchronous chart requests held open connections against the browser's six-per-host limit. This SIP added an optional, configuration-enabled async mode for charts and SQL Lab. Requests enqueue a Celery job and return a job ID, and completion events reach the browser over a persistent WebSocket served by a separate Node.js/TypeScript sidecar, backed by Redis Streams so clients can reconnect and catch up. Result data is still fetched through the Flask app so authorization checks apply, and the sidecar only sends notifications. Async mode stays optional, and the client uses a transport abstraction so polling remains possible. Server-sent events and long polling were rejected.

### SIP-40: Proposal for Custom Error Messages
**Stage:** Implemented / Done · **Proposed:** 2020 · [#9194](https://github.com/apache/superset/issues/9194)

Error messages were often raw backend text with nothing actionable for users, and deployments could not customize them. This SIP standardized error handling across all API endpoints. Every 4xx and 5xx response returns an `errors` array whose entries carry a `message`, an `error_type` from an enum shared by server and client, a `level`, and an `extra` dictionary. The frontend renders errors through a single alert component whose renderers can be overridden per deployment through the `@superset-ui/core` registry. Server-side error rendering was rejected because templates were being phased out in favor of client rendering. API errors should use the standard payload and a typed error enum.

### SIP-46: Proposal for strict Pylint enforcement
**Stage:** Implemented / Done · **Proposed:** 2020 · [#9953](https://github.com/apache/superset/issues/9953)

Pylint ran in CI, but many checks were disabled globally or by blanket `# pylint: disable=C,R,W` comments, which limited its value. Following the earlier strict enforcement of flake8 and mypy, this SIP committed to strict Pylint enforcement across the whole codebase: upgrade Pylint, then remove the global disables and the per-file blanket suppressions through a series of small PRs. The `useless-suppression` check is enabled so unnecessary disables are flagged. Python code should pass Pylint without blanket suppressions, and any targeted disable must be justified and narrow.

### SIP-47: modernize/facelift superset.apache.org
**Stage:** Implemented / Done · **Proposed:** 2020 · [#10088](https://github.com/apache/superset/issues/10088)

The project website at superset.apache.org looked dated, was built from reStructuredText with Sphinx, could not host rich or interactive content, and was hosted on Read the Docs. This SIP moved the docs to a modern static site generator (Gatsby with DocZ, with the option of Ant Design theming), converted content from RST to Markdown, and moved hosting to GitHub Pages or similar, keeping the source under `docs/` in the main repository. Theming Read the Docs and other doc builders were rejected.

### SIP-48: Using Ant Design as our primary component library
**Stage:** Implemented / Done · **Proposed:** 2020 · [#10254](https://github.com/apache/superset/issues/10254)

Implementing the SIP-34 redesign required replacing outdated view-layer dependencies. This SIP adopted Ant Design as Superset's primary React component library, replacing React-Bootstrap and many single-purpose UI packages so the codebase has one standard way to build interfaces. Adoption is incremental: new components use Ant Design right away, and old ones are rewritten as SIP-34 designs land. Styling is adjusted first through Ant Design theme variables, with Emotion used only for finer overrides, and a Storybook catalogs the sanctioned Superset components. Material UI, Semantic UI, Fluent UI, and building an in-house library were rejected. UI should be built from Ant Design based components, not new third-party widget libraries.

### SIP-49: Dashboard Filter Component
**Stage:** Implemented / Done · **Proposed:** 2020 · [#10285](https://github.com/apache/superset/issues/10285)

Dashboard filters were implemented as `filter_box` charts, each field a separate query, which limited interactions compared with other BI tools. This SIP decided that dashboards should have a built-in filter component instead of using a slice, carrying over filter_box features (indicators, scopes, shareable filter state, cross-filtering from charts) and persisting all filter properties in dashboard metadata rather than the slices table. It catalogued candidate capabilities such as range filters, cascading filters, metric filters and static options, and planned a database migration converting filter_box configuration into dashboard filter properties. This is the origin of dashboard native filters; new filtering features belong in the native filter component, not in chart-based filters.

### SIP-51: Dashboard Level Access
**Stage:** Implemented / Done · **Proposed:** 2020 · [#10408](https://github.com/apache/superset/issues/10408)

Dashboard access was governed only by dataset permissions, so organizations with many dashboards on the same dataset could not restrict individual dashboards, and anyone could open a dashboard by URL. This SIP added role-based access at the dashboard level: roles linked directly to a dashboard grant access on top of the existing dataset-based mechanism, while remaining fully backward compatible with dataset-based security. A follow-up milestone allowed chart data endpoints to be read through dashboard access for read-only use. A global switch choosing between dashboard-level and dataset-level modes was rejected because the two models need to coexist.

### SIP-53: Proposal to create a Superset public roadmap
**Stage:** Implemented / Done · **Proposed:** 2020 · [#10894](https://github.com/apache/superset/issues/10894)

Newcomers had no easy way to see what features were planned or in flight without digging through PRs and SIPs. This SIP established a public, community-maintained roadmap hosted as a GitHub Project board, editable by committers and PMC members, who can also act as proxies for other contributors. Roadmap items should have an outcome-focused scope, a loose timeline, a committer owner, and a commitment to keep status updated. Contributing to the roadmap is explicitly not a prerequisite for contributing code. Markdown files, spreadsheets and Trello were rejected in favor of GitHub-native tooling.

### SIP-54: Proposal to improve export/import of objects
**Stage:** Implemented / Done · **Proposed:** 2020 · [#11167](https://github.com/apache/superset/issues/11167)

Export/import was inconsistent and buggy: formats differed by object type, only dashboards could be imported, and imports assumed identical databases. This SIP defined a versioned interchange format: each object (database, dataset, chart, dashboard) is serialized to its own YAML file, grouped by type in directories and bundled into a ZIP, with relationships expressed by UUID rather than integer ID. Imports match existing objects by UUID, and sensitive database credentials are omitted from exports. It added UUID columns to importable models, deprecated the legacy `/import_dashboards` endpoint in favor of a generic `/api/v1/import` endpoint and a React UI. Import/export code should rely on UUIDs and the versioned YAML bundle format, not primary keys.

### SIP-57: Proposal for Semantic Versioning
**Stage:** Implemented / Done · **Proposed:** 2021 · [#12566](https://github.com/apache/superset/issues/12566)

Starting with 1.0, Superset adopted Semantic Versioning for public releases, with breaking changes allowed only in major versions. The SIP defined what counts as breaking across the CLI, APIs, config and feature flags, database migrations, UI, the `ChartPlugin` interface, permissions, Python and SQLAlchemy versions, and database connectors, along with backward-compatible alternatives: add new routes or commands instead of changing old ones, default new feature flags to preserve existing behavior, and add new columns rather than renaming or altering existing ones. Breaking PRs are marked with `!` in the conventional-commit title and a `risk:breaking-change` label, deprecated code carries a greppable `TODO: DEPRECATION` comment, and deprecations and breaking changes are recorded in `UPDATING.md`.

### SIP-58: Proposal to move superset-ui to this repo
**Stage:** Implemented / Done · **Proposed:** 2021 · [#13013](https://github.com/apache/superset/issues/13013)

Developing plugins and packages in the separate `superset-ui` repository required manual `npm link` steps and let tooling drift from `superset-frontend`. This SIP moved `superset-ui` into the main repository as a monorepo under `superset-frontend`, managed with lerna and workspaces, with `superset-frontend` itself as a private package and the separate repo archived. Package names were kept unchanged, releases run from the main repo via GitHub Actions, there is a single Storybook, and tooling (TypeScript, Babel, Jest, RTL) is aligned across packages. Shared frontend packages and plugins live in the main repository's frontend monorepo, not in a separate repo.

### SIP-59: Proposal for Database migration standards
**Stage:** Implemented / Done · **Proposed:** 2021 · [#13351](https://github.com/apache/superset/issues/13351)

Building on SIP-57, this SIP set standards for metadata database migrations to reduce upgrade pain. Every migration must have a working `downgrade`; data changes that cannot easily be undone must be non-breaking and idempotent. Migrations should be atomic, ideally in a single transaction, and any added constraint must have an explicit name. PRs with migrations must state runtime and downtime estimates, avoid expensive DDL on large tables (Postgres indexes should be created and dropped concurrently), and hold breaking cleanup migrations in `superset/migrations/next/` for the next major release. Migration PRs need code-owner review, two approvals from committers at different organizations, and a minimum two-business-day review window.

### SIP-62: Explore control panel Drag & Drop Interaction patterns and new design
**Stage:** Implemented / Done · **Proposed:** 2021 · [#14114](https://github.com/apache/superset/issues/14114)

To make no-code query building in Explore faster and closer to BI industry norms, this SIP established drag and drop as an interaction pattern for the Explore control panel: columns and metrics from the datasource sidebar are dragged into control drop zones instead of being selected through popovers. It defined the visual states for draggable items and valid or invalid drop zones, reordering, moving items between zones, and popover behavior after dropping, while keeping click-to-select available for accessibility. The work rolled out behind a feature flag, starting with parity with the click-based controls.

### SIP-64: Migrate filter_box to Dashboard Native Filter Component
**Stage:** Implemented / Done · **Proposed:** 2021 · [#14383](https://github.com/apache/superset/issues/14383)

As the final step of SIP-49, this SIP decided to retire the `filter_box` chart type in favor of dashboard native filters stored in `native_filter_configuration` dashboard metadata. Preconditions were feature parity (sort metric, adhoc filters, required filters, time range limits) and no performance regression. A transition mode converted filter_box configuration to native filters on the fly in the frontend for dashboard owners to review and save, followed by a database migration converting the remaining dashboards and removing filter_box charts. The `filter_box` viz type is deprecated and removed; dashboard filtering belongs to native filters.

### SIP-67: Gallery modal redesign and enhancement
**Stage:** Implemented / Done · **Proposed:** 2021 · [#14474](https://github.com/apache/superset/issues/14474)

One of three related visualization SIPs (with SIP-65 and SIP-66) aimed at reducing time to a useful chart, this SIP redesigned the cluttered chart gallery modal. After community polls it organized charts into abstract categories (Distribution, Ranking, Correlation, Part of a Whole, Evolution, Flow, Maps), allowing a chart to appear in more than one, and gave discrete, common chart variations (such as pie and donut, or horizontal and vertical bar) their own gallery entries. It also added richer chart metadata to support selection: descriptions, tags, thumbnail examples, an "All charts" category, and search across that metadata.

### SIP-74: Superset 2.0 Breaking Changes
**Stage:** Implemented / Done · **Proposed:** 2021 · [#17081](https://github.com/apache/superset/issues/17081)

To shed accumulated backward-compatibility complexity, this SIP planned the breaking changes for Superset 2.0. These were mostly removals of deprecated code and flags, and flipping matured feature flags on: removing `PUBLIC_ROLE_LIKE_GAMMA`, legacy alerts, legacy import/export (enabling versioned export), SIP-15 logic and old React CRUD view flags, enabling SQL Lab backend persistence and drag-and-drop by default, and raising the minimum Python to 3.8. The guiding policy is that large breaking changes should first mature behind a feature flag so the major release only removes the flag; changes that cannot be flagged should stay backward compatible. A `lts-v1` branch carried critical fixes for 1.x.

### SIP-75: Proposal for Embeddable Dashboards
**Stage:** Implemented / Done · **Proposed:** 2021 · [#17187](https://github.com/apache/superset/issues/17187)

Embedding dashboards in third-party applications required either public dashboards or users logging in to Superset. This SIP introduced embedded dashboards with authentication handled by the host application: a dashboard is marked embeddable with a list of allowed referrer domains, a new endpoint issues a short-lived JWT embed token carrying user info, dashboard grants and row-level-security rules, and a frontend SDK (`@superset-ui/embedded-sdk`) renders the dashboard in an iframe and passes the token via `postMessage`, refreshing it before expiry. Requests made with the token are authorized from the token's contents rather than the user database. The feature sits behind the `EMBEDDED_SUPERSET` flag and an `embedded_dashboards` table.

### SIP-76: Proposal for custom dashboard component support
**Stage:** Implemented / Done · **Proposed:** 2021 · [#17210](https://github.com/apache/superset/issues/17210)

Dashboards supported only a fixed set of layout components (charts, rows, columns, tabs, header, markdown, divider), and adding new ones to core would add maintenance burden. Rather than adding such components directly to the Superset source, this SIP introduced a registry for custom dashboard components, similar to the chart and native filter plugin systems. Components are registered in a setup file, written outside the core frontend, and receive a defined slice of dashboard state (native filters and data mask) through a conversion function. Specialized dashboard widgets should be built as externally registered components rather than added to core.

### SIP-78: Proposal for Advanced Types
**Stage:** Implemented / Done · **Proposed:** 2021 · [#17852](https://github.com/apache/superset/issues/17852)

Columns such as IP addresses, CIDR ranges or ports are often stored as plain integers or strings but have richer meaning. This SIP introduced an optional "advanced type" attribute on dataset columns, with each type defined in configuration rather than in Superset code. A type declares the generic data types it applies to, a translation function that validates and normalizes user input and lists valid operators, and a filter translation that turns a filter into a SQLAlchemy expression (for example, a CIDR range into a between condition). New v1 endpoints expose type conversion and the list of types to the adhoc filter UI. Columns without an advanced type behave as before; the feature sits behind a feature flag.

### SIP-79: Guidelines for Superset PMC Membership
**Stage:** Implemented / Done · **Proposed:** 2022 · [#18031](https://github.com/apache/superset/issues/18031)

This SIP set published standards for promoting committers to the Superset PMC and for removing inactive PMC members, adapted from Airflow's guidelines. Nominees must have been a committer for at least three months and show ongoing engagement, and should demonstrate community involvement (discussion, advocacy, mentoring, issue triage) or code contribution (RC voting, SIP participation, reviews, merges). PMC members with no recent code, discussion, RC voting or review activity may be removed after being contacted and given 72 hours to respond, with a vote if contested; committer status is retained. Membership is audited at least annually and at most quarterly. Future changes to the guidelines go to the dev@ list for lazy consensus.

### SIP-81: Chart creation without a dataset
**Stage:** Implemented / Done · **Proposed:** 2022 · [#19953](https://github.com/apache/superset/issues/19953)

Requiring a dataset before creating any chart was a barrier, especially for quick, throwaway exploration. This SIP allowed charts to be explored from a query, saved query, table or dataset, deferring dataset creation until the chart is saved. Architecturally, anything that powers a chart is treated as a datasource: models with the necessary relationships (database, schema, columns) gain chart-powering capability through a shared mixin, and are retrieved through a `DatasourceDAO` replacing the config-driven connector registry. Rejected alternatives included hidden temporary datasets, per-request datasets and caching column metadata in Redis.

### SIP-83: Proposal for copying virtual datasets
**Stage:** Implemented / Done · **Proposed:** 2022 · [#20232](https://github.com/apache/superset/issues/20232)

Users could copy a virtual dataset's SQL but not its column metadata, such as types, labels or advanced types. This SIP added a duplicate action for virtual datasets in the dataset list, which prompts for a new name and creates a full copy of the dataset. No migration or new dependencies were needed.

### SIP-85: OAuth2 for databases
**Stage:** Implemented / Done · **Proposed:** 2022 · [#20300](https://github.com/apache/superset/issues/20300)

Connecting to cloud databases such as Google Sheets, Snowflake or BigQuery often required broad service accounts. This SIP added per-user OAuth2 authentication to databases: when a query hits a database that requires OAuth2, Superset redirects the user to the authorization server and stores the resulting access and refresh tokens, encrypted, in a table keyed by `(database, user)`. The design is database agnostic, with all database-specific logic in the DB engine spec: whether OAuth2 is enabled, which exception signals it is needed, the authorization URL, token exchange and refresh. The OAuth2 `state` is a signed JWT validated at a dedicated callback endpoint. New OAuth2 support for a database belongs in its engine spec.

### SIP-88: BigQuery Estimate Cost Button for SQL Lab
**Stage:** Implemented / Done · **Proposed:** 2022 · [#20832](https://github.com/apache/superset/issues/20832)

SQL Lab's query cost estimation was only available for Postgres and Presto, which use the DB-API cursor. This SIP added cost estimation for BigQuery, which requires a dry run instead, by overriding the cost estimation methods in the BigQuery engine spec and enabling the capability there. It also fixed a frontend reducer that referenced a removed query editor field. Engine-specific behavior like this lives in the DB engine spec.

### SIP-90: Provides filter bar visibility setting on embedded dashboards
**Stage:** Implemented / Done · **Proposed:** 2022 · [#21069](https://github.com/apache/superset/issues/21069)

Embedders wanted to hide the native filter bar by default. This SIP exposed control of filter bar visibility in embedded dashboards through existing URL query parameters, supported by the embedded SDK.

### SIP-91: Enable SSH Tunneling on Database Connections
**Stage:** Implemented / Done · **Proposed:** 2022 · [#21789](https://github.com/apache/superset/issues/21789)

Users could not connect to databases reachable only through an SSH bastion. This SIP added SSH tunneling to database connections using the `sshtunnel` package, with tunnel credentials stored (encrypted) in a dedicated table linked to the database. Engine creation became a context manager that opens the tunnel, rewrites the connection URI to the local bound port, and tears it down afterwards; code obtaining a SQLAlchemy engine should use this context-managed form rather than creating engines directly. Connections to localhost without a tunnel are blocked by default, configurable, to prevent access to other services within a deployment.

### SIP-93: Proposal for non-blocking SQL Lab persistence
**Stage:** Implemented / Done · **Proposed:** 2022 · [#21385](https://github.com/apache/superset/issues/21385)

With `SQLLAB_BACKEND_PERSISTENCE` enabled, SQL Lab synced editor state to the backend in a blocking way, so a slow `tab_state` table could leave users unable to run queries. This SIP made persistence non-blocking and hybrid: SQL Lab keeps state in local storage, and a background component periodically syncs a snapshot of each query editor to the backend through the existing tab state API, storing it as JSON in `extra_json`. On load, the backend snapshot is merged into local state. This preserves offline saving while removing the blocking behavior, without new dependencies or migrations.

### SIP-95: Proposal for Catalog Support in SQL Lab
**Stage:** Implemented / Done · **Proposed:** 2023 · [#22862](https://github.com/apache/superset/issues/22862)

SQL Lab could only browse the default catalog of a database. This SIP proposed adding a catalog selector to the SQL Lab editor alongside the schema selector, so users can explore multiple catalogs. The body is brief and leaves open whether new endpoints are needed.

### SIP-98: Proposal for Adding Playwright as an Alternative for Selenium to Enable deck.gl Charts in Reports
**Stage:** Implemented / Done · **Proposed:** 2023 · [#24948](https://github.com/apache/superset/issues/24948)

Adds Playwright as an alternative to Selenium for rendering screenshots in reports and thumbnails. Selenium with geckodriver could not render WebGL in headless mode, so deck.gl charts appeared blank in email reports, and switching Selenium to Chrome had problems with full-page screenshots. A proof of concept showed Playwright renders these charts correctly. Because Playwright needs extra installed dependencies, the new flow sits behind the `PLAYWRIGHT_REPORTS_AND_THUMBNAILS` feature flag, and Selenium stays the default for deployments that do not enable it. The change adds the Apache-licensed Playwright Python package as a dependency and requires no database migrations or public interface changes.

### SIP-100: Procedure for tracking status and implementation of Superset Improvement Proposals (SIPs)
**Stage:** Implemented / Done · **Proposed:** 2023 · [#25218](https://github.com/apache/superset/issues/25218)

Adds to SIP-0 a standard process for tracking SIPs from proposal to completion. SIPs are filed as GitHub issues, not discussions, labeled `sip`, and placed on the Apache GitHub Project kanban board. Board columns track the flow: Pre-Discussion, [DISCUSS] Thread Opened, [VOTE] Thread Opened, [RESULT][VOTE] Approved, Implemented/Done, and Denied/Closed/Discarded. The issue stays open through voting and is closed when the vote completes, with implementation tracked on the board afterward. Consensus happens on the dev mailing list, though the board may also be updated in other syncs. If an author does not move a SIP through discuss and vote within six months, a PMC member may discard it; it can later be revived.

### SIP-107: Proposal for Telemetry Pixel in Apache Superset
**Stage:** Implemented / Done · **Proposed:** 2023 · [#25639](https://github.com/apache/superset/issues/25639)

Adds a Scarf telemetry pixel to the Superset UI, extending the Scarf telemetry already used for downloads, installs, and the documentation site. The goal is to learn which versions are in use, how many installations run unreleased SHAs, and the likely exposure of older versions to security issues. The pixel is an image tag placed in a global part of the UI such as the header or footer. Scarf does not retain IP addresses or other PII and honors browser Do Not Track settings, and PMC members can access the data. A configuration flag (proposed as `ENABLE_SUPERSET_TELEMETRY` or similar), enabled by default, lets organizations turn it off. Matomo and Google Analytics were rejected.

### SIP-108: Superset Release Process
**Stage:** Implemented / Done · **Proposed:** 2023 · [#26015](https://github.com/apache/superset/issues/26015)

Formalizes Superset's release process in a wiki page. Releases follow SemVer as major, minor, and patch. Major releases gather lazy consensus on dev@ for batches of proposed breaking changes, then merge them during a time-boxed "breaking window" (about a month), after which breaking changes are not allowed; breaking-change PRs must be atomic. Release candidates get a GitHub discussion for feedback, with bugs filed as separate issues, and every release follows Apache's voting process. Minor releases have no breaking windows; patch releases carry cherry-picked fixes. Official distribution channels are the Apache site, PyPI, Docker Hub, and npm for superset-ui packages. Releases are time-based, and only two major or minor versions are supported at once.

### SIP-109: Global logs context
**Stage:** Implemented / Done · **Proposed:** 2023 · [#26019](https://github.com/apache/superset/issues/26019)

Introduces a global, read-only logging context stored on Flask's `g`, populated by a `@logs_context` decorator, so modules can log identifiers such as `execution_id`, `slice_id`, `dashboard_id`, or `report_schedule_id` without passing them down through unrelated code. Rules: store only resource IDs; never rely on a value being present, always with a fallback; treat values as read-only once set; and use them only for logging, never to pass data a module needs to function or to return in API responses. Values should be added through the decorator, whose allowed list defines what may appear. The Flask request object was rejected because Celery tasks also need to log.

### SIP-113: Calendar Heatmap Improvement
**Stage:** Implemented / Done · **Proposed:** 2023 · [#26229](https://github.com/apache/superset/issues/26229)

Adds control over the color scale range of the Calendar Heatmap chart, which the underlying cal-heatmap library supports but Superset did not expose. Without it, two heatmaps over different periods can look alike while using different color scales, which invites misreading. A new required `Metric Range` control offers `Automatic` (the default, keeping prior behavior) or `Manual`, which reveals integer inputs for the range start and end.

### SIP-117: Improve SQL parsing
**Stage:** Implemented / Done · **Proposed:** 2024 · [#26786](https://github.com/apache/superset/issues/26786)

Consolidates SQL parsing behind two classes, `SQLScript` (a multi-statement script) and `SQLStatement` (a single statement), both taking the database engine so parsing is dialect-aware. Superset had used three parsers (`sqlparse`, `sqloxide`, `sqlglot`), called `sqlparse` directly in many places, blurred single and multi-statement handling, and manipulated SQL with string functions. The rule: all SQL parsing, introspection, and manipulation goes through these classes, and no SQL parsing library should be imported anywhere else in Superset. Library-specific exceptions are wrapped. The classes are implemented with `sqlglot`, behind an interface agnostic enough to swap libraries later. `ParsedQuery` and the `sqlparse` dependency are removed, and pretty-printed SQL formatting changes.

### SIP-119: Table Visualizations with Time Comparison Data
**Stage:** Implemented / Done · **Proposed:** 2024 · [#27432](https://github.com/apache/superset/issues/27432)

Brings time comparison to the Table chart, following similar work on Big Number. For each metric the table can show additional columns for the time-shifted value, the absolute delta, and the percentage change, with an arrow showing direction; these columns can be collapsed and sorted. Because the Table chart is heavily used, the work was developed behind the `CHART_PLUGINS_EXPERIMENTAL` feature flag, to be removed once the feature is hardened, and reuses the existing API as much as possible. Similar changes for line and bar charts were deferred to a separate SIP. No new dependencies or migrations were required.

### SIP-123: Proposal replacement of data table components with ag-grid
**Stage:** Implemented / Done · **Proposed:** 2024 · [#27645](https://github.com/apache/superset/issues/27645)

Adopts ag-grid (the MIT-licensed `ag-grid-community` and `ag-grid-react`) to replace Ant Design table components for data tables. Users wanted column resizing, pinning, hiding, and multi-column sorting, which the Ant table did not support reliably. Existing component props are remapped onto ag-grid without interface changes. Migration starts with the SQL Lab results table (FilterableTable), then the Explore results preview (TableCollection), then tables in chart plugins such as the pivot table. Styling is based on ag-grid's quartz theme: grids are wrapped in the `.ag-theme-quartz` class and customized by overriding ag-grid CSS variables from Superset theme values, rather than with ad hoc styles.

### SIP-130: Migrating from Mapbox to MapLibre
**Stage:** Implemented / Done · **Proposed:** 2024 · [#28356](https://github.com/apache/superset/issues/28356)

Moves map visualizations off Mapbox GL JS, which became closed source, to MapLibre GL JS, its BSD-licensed open source fork. The decision is to build new map plugins using MapLibre and deck.gl, written in TypeScript on the newer chart data API, and to deprecate the legacy Mapbox plugin and legacy deck.gl preset. Code not covered by the BSD license may not be backported from Mapbox to MapLibre. Specific plugin changes are left to later SIPs, and existing charts on deprecated plugins would need to be rebuilt or, preferably, migrated. kepler.gl, Leaflet, and deck.gl with Leaflet were considered, but MapLibre was judged the simpler migration.

### SIP-138: Proposal for Slack file upload V2 integration for Alerts and Reports
**Stage:** Implemented / Done · **Proposed:** 2024 · [#29263](https://github.com/apache/superset/issues/29263)

Adds support for Slack's `upload_files_v2` API, which new workspaces require, without breaking existing setups. V2 takes one channel per call, uses channel IDs instead of names, and needs the `channels:read` scope. A new `SlackV2` notification method stores channel IDs. When a v1 Slack report runs and the scope is available, its channels are converted to IDs and the notification is switched to `SlackV2`; otherwise v1 is used and admins are warned in the logs. A new `/report/slack_channels` endpoint backs an async channel selector in the UI. A feature flag, on by default, controls the behavior. Migrations that call Slack's API were rejected; full removal of v1 is deferred to a major release.

### SIP-139: Proposal for Ant Design 5.x Upgrade
**Stage:** Implemented / Done · **Proposed:** 2024 · [#29268](https://github.com/apache/superset/issues/29268)

Upgrades Superset from Ant Design 4 to 5, which had blocked theming and accessibility work, by migrating one component at a time with both versions coexisting temporarily; a long-lived feature branch was rejected. Rules for each upgraded component: strip custom styles, rely on the Ant Design theme mapped to Superset's theme, and reapply only styles that cannot be achieved through theming. Targeting Ant Design class names or DOM structure is highly discouraged. Prefer standard component behavior, changing it only through props when product needs require it and documenting any change. Each component PR must include Storybook stories showing its states and at least a React Testing Library render test, with visual regression testing considered.

### SIP-154: Optional dataset folders
**Stage:** Implemented / Done · **Proposed:** 2025 · [#32351](https://github.com/apache/superset/issues/32351)

Lets dataset owners organize a dataset's metrics and columns into folders, which are shown in the chart builder, to make large datasets with hundreds or thousands of fields easier to explore. Folders can be nested, and each metric or column belongs to at most one folder. The structure is stored as JSON in a new nullable `folders` column on the dataset model, without new models; the dataset CRUD API is extended rather than adding new endpoints, and export and import carry folders. The feature is behind a feature flag. Creating narrower derived datasets was rejected because it would multiply datasets that drift out of sync.

### SIP-156: Proposal for a Rearchitected Apache Superset Documentation Portal
**Stage:** Implemented / Done · **Proposed:** 2025 · [#32625](https://github.com/apache/superset/issues/32625)

Establishes a single documentation portal, starting with a developer portal for the SIP-151 extension architecture and SDK, and later consolidating the GitHub Wiki, the existing docs site, and README files into it, with redirects, deprecating those sources. Docusaurus 3 was selected after comparison with alternatives, using a multi-instance setup with separately versioned sections for users, admins, contributors, community, developers/SDK, and packages. Requirements include MDX for interactive components, Storybook embedding or replacement, screenshots generated from automated tests, documentation generated from JSDoc and docstrings, an API playground, search (possibly AI-powered), i18n, and Superset theme support. Contributions continue through PRs to Markdown or MDX files.

### SIP-168: Alphabetically sorted columns & metrics in explore
**Stage:** Implemented / Done · **Proposed:** 2025 · [#33352](https://github.com/apache/superset/issues/33352)

Columns in the Explore datasource panel appeared in whatever order the database returned, which was not deterministic. The SIP decided that the Explore datasource panel lists metrics and columns alphabetically, with certified items still pinned to the top but also sorted among themselves. The change is confined to the `DatasourcePanel` sorting logic, with no new dependencies or migrations.

### SIP-169: Proposal for Extracting and Publishing Superset Core UI Components
**Stage:** Implemented / Done · **Proposed:** 2025 · [#33441](https://github.com/apache/superset/issues/33441)

`src/components/` had become an unstructured mix of UI primitives, Ant Design wrappers and app-specific components, which forced plugins to depend on `antd` and on the main app. The SIP moved reusable, app-independent components into a published `@superset-ui/core/components` package, colocated with `@superset-ui/core/theme`, with a single flat export namespace (no nested category folders). App-specific components that touch Redux, routes or other app modules stay in `src/components/`. The rule for developers: packages and plugins must not import `antd` directly; they use the primitives from `@superset-ui/core/components`, and new native components must be themable, ideally by building on the antd-derived components in that package.

### SIP-178: Proposal for Migrating Superset E2E Test Framework from Cypress to Playwright
**Stage:** Implemented / Done · **Proposed:** 2025 · [#34197](https://github.com/apache/superset/issues/34197)

The Cypress E2E suite was flaky, slow and costly to maintain, and Cypress's commercialization (paywalled parallelism, gated tooling) raised long-term concerns. The SIP decided to fully replace Cypress with Playwright for end-to-end testing, after first auditing the suite and relocating tests that are not true end-to-end workflows to unit or component layers. Both frameworks run in CI during the transition, core workflows (Explore, dashboards, SQL Lab, auth) are ported first, and Cypress is then removed. Rule for contributors: new E2E tests are written in Playwright, not Cypress, and checks that are not real end-to-end flows belong in unit or component tests.

### SIP-185: Proposal for Chart Customization / Dynamic Group By in Dashboards
**Stage:** Implemented / Done · **Proposed:** 2025 · [#35158](https://github.com/apache/superset/issues/35158)

Dashboard authors had to build separate static charts for each group-by dimension. This SIP adds dashboard-level chart customization that lets viewers change a chart's group-by columns in real time from the dashboard, through group-by selectors, dynamic query generation on the backend and state management for the selection. Dashboards with static group-bys keep working unchanged, and no new dependencies are introduced. The reference implementation was PR #33831.

### SIP-193: Proposal for Dynamic Currency Handling
**Stage:** Implemented / Done · **Proposed:** 2025 · [#36276](https://github.com/apache/superset/issues/36276)

Currency formatting had to be set manually on every metric in every chart and could not adapt to the data. The SIP adds a dataset-level setting that names the column holding currency codes, normalizes values to ISO 4217 and maps them to symbols. Charts gain an "Automatic" currency mode alongside the existing static one: aggregated charts show a symbol only when the queried data has a single currency and fall back to neutral formatting otherwise, while Table and Pivot Table can format per row. The feature is opt-in, needs only a nullable dataset column, and excludes currency conversion and FX rates.

### SIP-201: Comprehensive Password & Credential Management Overhaul
**Stage:** Implemented / Done · **Proposed:** 2026 · [#37927](https://github.com/apache/superset/issues/37927)

For `AUTH_DB` deployments, password management relied on CLI access and the change-password form did not ask for the current password. This SIP overhauls the credential lifecycle in four parts: password changes require the current password, enforce a configurable policy via `AUTH_DB_CONFIG`, and invalidate sessions; an email-based forgot-password flow uses hashed, single-use, expiring tokens and never reveals whether an email exists; admins can send a reset link (but never see or set a user's password), with new CLI commands for email change and deactivation; and login rate limiting, account lockout and an `auth_audit_log` table harden the system. The password form moves from the legacy FAB view to React. OAuth/OIDC flows, MFA and passkeys are out of scope.

### SIP-209: Improved Alerts & Reports
**Stage:** Implemented / Done · **Proposed:** 2026 · [#39642](https://github.com/apache/superset/issues/39642)

Alerts and reports could email any address, impersonated a user chosen invisibly by the global `ALERT_REPORT_EXECUTORS` setting, and toggled attachments only globally. The SIP adds per-report "Run As" fields (plus a separate one for an alert's SQL query) naming the concrete user whose permissions and OAuth2 tokens execute it, behind the `ALERT_REPORT_DYNAMIC_EXECUTOR` flag; non-admins can only schedule reports that run as themselves, preventing privilege escalation. Global settings for alert attachments, minimum intervals, user-only recipients and allowed email domains move from config into a `report_config` table editable in the UI, with validation against existing reports. The replaced config keys are deprecated, and alerts can be created without attachments.

### SIP-214: Introducing a Chat extension in Superset
**Stage:** Implemented / Done · **Proposed:** 2026 · [#41059](https://github.com/apache/superset/issues/41059)

Chat assistants had to be embedded by modifying Superset or reading internal state. The SIP adds a `core.chat` contribution type, registered with `chat.registerChat()`, that renders a single active chat provider (the last registered wins) in a host-managed, fault-isolated mount with bubble and panel display modes. The extension owns its entire UI, conversation state and LLM, MCP or agent backend; Superset is only the host and context provider, and is vendor-neutral. Context is exposed through namespace APIs (starting with `chat` and `navigation`) with getters and events, already scoped by backend authorization. Extensions must consume these namespaces and must not read Redux state, selectors or internal modules. UI-manipulating client actions were deferred to a later SIP.

### SIP-216: Correct totals and subtotals for non-additive metrics in Table and Pivot Table charts
**Stage:** Implemented / Done · **Proposed:** 2026 · [#41463](https://github.com/apache/superset/issues/41463)

Table and Pivot Table totals were computed by re-aggregating already-aggregated cells, which gave wrong results for ratios, distinct counts, averages and percentiles. The SIP set the principle that totals and subtotals are computed by the database at the grouping level they are displayed for, never by re-aggregating cells on the client. Pivot tables send a single query with a new `grouping_sets` query-object field, using native `GROUPING SETS` where a new `supports_grouping_sets` engine-spec flag allows and one query per level otherwise; all-additive pivots keep a cheap client-side fast path. The Table summary query retains post-processing so percentage columns are filled. The pivot "Aggregation function" control was removed.

### SIP-220: Proposal for Extensions Storage
**Stage:** Implemented / Done · **Proposed:** 2026 · [#41854](https://github.com/apache/superset/issues/41854)

Extensions persisted data ad hoc through `localStorage`, the `key_value` table or their own systems, with no enforced isolation or shared semantics for TTL and encryption. The SIP adds a host-managed storage API with three tiers: browser storage (`local`/`session`), an `ephemeral` server-cache tier that requires a TTL, and a `persistent` tier in an `extension_storage` table with optional per-write encryption reusing Superset's `EncryptedType` and `SecretsMigrator`. Each tier offers user-scoped and `.shared` accessors. Isolation is structural: `ctx.storage` from `extensions.getContext()` or `get_context()` is pre-bound to the calling extension, so extensions never build their own keys. Cleanup of resource-linked rows is left to the owning extension, not host cascades.

### SIP: Proposal for customize email subject for reports and alerts
**Stage:** Implemented / Done · **Proposed:** 2023 · [#25945](https://github.com/apache/superset/issues/25945)

Lets users set a custom email subject for alerts and reports, so subjects can carry specific parameters. The alert/report creation modal gains a text field for the subject when email is the notification method; if left empty, the default subject is used. Storing the subject required a database migration adding a column. No new dependencies were needed.
