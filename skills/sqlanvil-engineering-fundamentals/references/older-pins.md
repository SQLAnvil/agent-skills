# Older pins: behaviour that depends on `sqlanvilCoreVersion`

SKILL.md describes the current release (the pin it shows). Read this only when a project pins
an older `sqlanvilCoreVersion` and you cannot bump it. The dangerous entries are the ones that
**silently** did something else — those are marked.

| feature | since | before that |
|---|---|---|
| the CLI needs Node.js 24.15+ | 2.0.0 | Node.js 22.12+ (1.42–1.43) |
| project YAML read as YAML 1.2 core: unquoted dates and `0b`/signed hex/octal numbers stay strings; `!!timestamp`, `!!binary`, `!!set`, `!!omap` fail to parse | 2.0.0 | an unquoted date became a Date (`2026-12-22T00:00:00.000Z`) and those tags were accepted |
| a SQLX `${…}` that evaluates to `undefined` is a compile error (`SQL placeholder ${…} evaluated to undefined.`) | 2.0.0 | the text `undefined` was **silently** written into the SQL |
| `compile --json` leaves out fields at their default (`disabled: false`, `protected: false`, …) | 2.0.0 | every field was printed; read a missing field as its default |
| `run` drops a table/view/materialized view whose object type changed, as its own `delete_table` step; a foreign table is never dropped (the action fails) | 2.0.0 | on Postgres, switching a materialized view to a table or view, or back, failed |
| `--filter` (AIP-160 tag conditions) on `compile`, `run`, `validate` | 2.0.0 | `--tags` and `--actions` only |
| `--`, `/*` or `#` inside backticks is part of the identifier, not a comment | 2.0.0 | it started a comment; on MySQL a backtick-quoted name holding one broke the SQL |
| Postgres index `method:` as a name (`"gin"`, `"gist"`, …) | 1.33 | a name **silently built a btree**; write the number: `BTREE=0, HASH=1, GIN=2, GIST=3, BRIN=4` |
| Postgres `partition.kind` as a name (`"range"`, `"list"`, `"hash"`) | 1.33 | numbers `0/1/2` |
| MySQL `partition.kind` as a name (`"range"`, `"list"`, `"hash"`, `"key"`) | 1.33 | names **silently became RANGE**; use `0`–`3` |
| table-level `supabase: {}` block | 1.33 | **silently ignored** — use the `rlsPolicy()` / `vectorIndex()` / `realtimePublication()` actions instead |
| Supabase actions as `actions.yaml` entries (`- rlsPolicy: {...}`) | 1.33 | JS calls in `definitions/*.js` only (`wrapper` is JS-only on every version) |
| required-field errors for Supabase actions (`name`, `table`, `column`) | 1.33 | missing fields were not caught at compile |
| MySQL `mysql:{}` block on a view config, `rowFormat`, index `type:` fulltext/spatial, prefix columns `"col(50)"` | 1.19 | the view's `mysql:` block was **silently ignored** |
| `.jitCode()` / `jitData()` rejected at compile | 1.30 | the action compiled clean and **silently did nothing** at run time |
| `incrementalStrategy` (BigQuery-only) | 1.29 | not available; it is a compile error on postgres/supabase/mysql on every version |
| `preserveGovernanceControls` accepted on `type: "incremental"` (BigQuery) | 1.32.7 | tables only |
| BigQuery `impersonateServiceAccount` in `connections.<name>` | 1.36 | SA key (`credentials`), `accessToken` (≥1.14) or ADC |
| `warehouse: bigquery`: `run` / `validate` jobs and new datasets go to `defaultLocation` | 1.36.2 | they **silently** used the `.df-credentials.json` `location`; keep the two equal on older pins |
| `run --json` prints the run result (exit 1 on failure); `run --build-only` | 1.38.0 | `run --json` without `--dry-run` **silently ran nothing and exited 0**; on BigQuery `run --dry-run --json` printed the graph |
| BigQuery `defaultLocation` / credentials `location` optional | 1.38.0 | `init` / `init-creds` required one |
| an action with no schema (no `defaultDataset`, none in its config) is a compile error | 1.39.0 | it compiled with an empty schema and **failed in the warehouse** |
| inline assertions follow their action's database, and its schema when `defaultAssertionDataset` is unset; `assertions: { dataset, project }` | 1.39.0 | always in the default database and `defaultAssertionDataset` |
| BigQuery `onSchemaChange` EXTEND/SYNCHRONIZE write the new column list on the run that changes it | 1.39.0 | that run **silently left added columns NULL**, and a SYNCHRONIZE that dropped a column failed |
| `sqlanvilCoreVersion` must be an exact version | 1.39.0 | ranges, tags and URLs reached `npm i` |
| `compile --mermaid` | 1.39.0 | `--dot` only |
| a second `.assertions()` on one action (or one after its config's `assertions:` block) is a clear compile error on that action | 1.43.0 | compile failed with `Duplicate action name detected` on the clashing assertion names |
| BigQuery `run --dry-run --json` reports each task's `metadata.bigquery` (`totalBytesProcessed`, `referencedTables`, `schemaFields`) | 1.43.0 | it printed `{}` |
| target names containing a quote character (backtick, `"`) are escaped in the generated SQL | 1.42.0 | such a name could end its quoted identifier early and break, or change, the generated statement |
| JS API `.assertions()` accepts the legacy `uniqueKeys` / `uniqueKey` / `nonNull` shapes | 1.42.0 | only the current shapes worked in the JS API (SQLX config blocks converted them) |
| the CLI refuses to start on Node.js below 22.12 | 1.42.0 | Node 20.19+ was accepted |
| setting both names of a field (`schema`+`dataset`, `database`+`project`, `dependencies`+`dependencyTargets`, `fileName`+`filename`) is a compile error | 1.41.0 | the legacy name **silently** overrode the modern one |
| MySQL `--full-refresh` leaves `protected: true` incremental tables alone; `--override-protected` rebuilds them | 1.41.0 | MySQL **silently** dropped and rebuilt protected tables on `--full-refresh`, losing their data; no `--override-protected` on any warehouse |
| BigQuery `onSchemaChange` stages the query before any `ALTER`; no stored procedure in the dataset; added/dropped columns quoted | 1.41.0 | a query that failed at run time could leave the schema change applied; a procedure was created in the target dataset; reserved-word or hyphenated column names failed |
| `run` skips the whole chain below a failed action | 1.41.0 | only direct dependents were skipped; the rest stayed pending and were missing from `--json` |
| `warehouse: bigquery`: a missing dataset is created by the first action that writes to it, where the data it reads lives; an operation creates one only with `hasOutput: true` | 1.40.0 | every missing dataset was created up front, in **`US`** when no location was set, wherever the data lived; operations without `hasOutput` got theirs too |
| `run_summary` artifacts view (one row per run, even when no action ran) | 1.40.0 | `runs` only; a run that executed nothing **silently** had no row, so `inspect` and `docs` showed an older run as the latest |
| `inspect` wall time spans only the actions that ran; failure list is the first 20 by name | 1.40.0 | wall time counted skipped/disabled actions from epoch zero; an arbitrary 20 failures |
| MySQL/MariaDB as a *source* (`platform: mysql`, runner-extract only) + MySQL→PG `introspect` | 1.18 | not available |
| `mode: runner-extract` for BigQuery sources | 1.15 | fdw only (needs `wrappers` + Vault) |
| `billingProject:` on a BigQuery connection | 1.13 | billed to `project` |
| `schema:` on a connection-tagged declaration | 1.22 | always `<connection>_ext.<name>` |
| missing `columnTypes` on a runner-extract declaration = run-time error with the `introspect` hint | 1.22 | compile error |
| declarations inert until referenced | 1.27 | every runner-extract declaration produced an extract |
| Postgres/supabase sources via `postgres_fdw` + user-mapping injection | 1.2.0 | BigQuery sources only (from 1.1.1) |
| `type: "import"` / `type: "export"` | 1.12 / 1.8 | not available |
| `python:` script actions | 1.20 | not available |
| `sqlanvil validate` / `run --dry-run` validates on PG/Supabase/MySQL | 1.9 | `--dry-run` silently executed |
| `run --graph <file>` | 1.17 | not available |
| `migrate-dataform` / `--target-warehouse bigquery` / ADC-mode creds + `environments.test` / three-phase `migrate-fix` | 1.22 / 1.24 / 1.26 / 1.28 | see `migrating-from-dataform.md` |
| `init --bare`, `init --interactive`, generated AGENTS.md | 1.23 / 1.24 | sample project always scaffolded |
| MySQL warehouse | 1.5 (full `mysql:{}` block 1.19) | not available |
