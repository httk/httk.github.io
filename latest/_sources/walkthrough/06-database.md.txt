# Storing data in a database

Collected results (page {doc}`05-fetching-results`) become durable records in a
*httk-store* database. The easy path needs no code: collect straight into a
store.

```console
httk collect --workspace WORKSPACE --into results.sqlite --id-base example
```

This stores each collected job's entries plus a provenance `Run` record —
succeeded jobs by default; add `--state failed` (repeatable `--state`) to
include fetched failures. It is deduplicated on re-collection, so re-running is
always safe — a job whose records already exist is skipped rather than
duplicated. `--id-base` names the namespace of the minted entry ids, such as
`example.records-1-1`; an id ledger beside the store, `results.sqlite.ids.sqlite`,
keeps them stable across later collects and rebuilds. A collected structure
input also stores its source file and an import record describing where it
came from (`job new --source-root DIR` records its path relative to `DIR`;
by default only its name, size and SHA-256). Stores trust what they are given:
`--validate` runs each record class's own checks before saving.

## The direct store API

To store your own records, open a store for the chosen database and save:

```python
from httk.store import SqliteStore

store = SqliteStore("results.sqlite", entry_records={})
sid = store.save(record)
store.close()
```

Records are frozen dataclasses. Identity is content-addressed: `content_id` is
computed from the record's canonical JSON, so two records with identical
content deduplicate to one row. The returned `sid` is only the local relational
id of that row and can differ between stores. The first open of a store
declares the durable representations it may hold; reopen later with just
`SqliteStore("results.sqlite")`.
Use `with store.transaction():` when several writes should commit together.
The convenience store owns its connection; close it explicitly or use a
`with SqliteStore(...) as store:` block.

For records intended for OPTIMADE serving, see the
{doc}`three-file example <../serving-data/new-database>`. It uses `@entry_record` and
`DataEntryRecord` to supply the common metadata and property mappings, and
`records=[Result]` on both creation and reopening. That explicit application
class declaration is required each time; the database does not import it.

Beyond that storage identity, a defined entry family carries store-minted public
ids: an entry `id` shared by every revision of a lineage, a per-revision
`immutable_id` written `<id>~<n>`, and named alternative representations
addressed as `<id>~<kind>`. Searches and revision streams return main entries
only by default (`only_main_alt=True`); `only_latest=True` narrows to each
lineage's latest revision.

Every entry can also carry curation without any declaration: notes, tags,
references and links to entries of external databases (`Note`, `Tag` and
`ExternalDatabaseEntry` from `httk.core.curation`, and `ReferenceRecord`) attach
through `store.link(entry, "notes", note)` and the like, and are served as
OPTIMADE relationships; see
[standard links](https://docs.httk.org/httk-store/dev/main/connecting_entries.html#standard-links-references-notes-tags-and-external-entries).
Record validation is opt-in in Python too: `validate_records=True` on the
store, or `validate=True` on one `save()`.

```{admonition} In httk v1
:class: note

The v1 store was `backend = httk.db.backend.Sqlite('example.sqlite'); store =
httk.db.store.SqlStore(backend); store.save(struct)`, and a storable result
class was declared with `@httk.httk_typed_init({...})` on an `HttkObject`
subclass. *httk₂* replaces the typed-init classes with ordinary frozen
dataclass records carrying storage markers, and the store declaration happens
once, at the first open.
```

```{admonition} In httk v1
:class: note

Deduplication keyed on an object's `hexhash` (`struct.hexhash`). *httk₂* uses
content ids (`content_id`) computed from canonical JSON, and you look a record
up with `store.fetch_by_content_id(cls, key)`.
```

## Backends and vocabulary

SQLite, DuckDB, PostgreSQL, and ClickHouse each have a dedicated store class —
`SqliteStore(...)`, `DuckdbStore(...)`, `PostgresqlStore(url)`, and
`ClickhouseStore(url)`. ClickHouse supports bulk ingestion and read serving,
subject to its [write restrictions](https://docs.httk.org/httk-store/dev/main/details/db-recovery.html#clickhouse-bulk-fenced-writes).
The two-object form `SqlStore(Backend.sqlite(...))` remains for
custom SQLAlchemy engines or a `Backend` shared across several stores. MongoDB
is available through `httk.store.backend.mongo` when
MongoDB is already the operational data service. Property and entry-type
definitions come from the OPTIMADE definition vocabulary, so what you store is
what you can later serve.

```{admonition} In httk v1
:class: note

Querying was a `store.searcher()` DSL: bind a class to a variable, add
conditions, declare outputs, iterate. That shape survives in spirit rather
than being replaced — it moved with the store.
```

See {doc}`07-analysis` for querying the stored data with the *httk₂* searcher.

If you have an existing v1 database, there is a dedicated migration guide that
walks every v1 construct beside its *httk₂* replacement.

## Read next

- {doc}`../data` — storing, querying, and serving, at a glance.
- {doc}`../tutorial/06-store` — saving a structure to SQLite, worked.
- {doc}`07-analysis` — querying the stored data.
- [Database storage](https://docs.httk.org/httk-store/dev/main/db.html) and
  [database details](https://docs.httk.org/httk-store/dev/main/details/db.html).
- [Migrating from httk v1](https://docs.httk.org/httk-store/dev/main/migrating_from_v1.html).
- [Collecting](https://docs.httk.org/httk-workflow/dev/main/collecting.html) and
  [MongoDB](https://docs.httk.org/httk-store/dev/main/mongo.html).
