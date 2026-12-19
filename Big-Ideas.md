# Features
## Core
- Rules - a Querqy-style rewrite layer driven by config. Rules for specific queries can add synonyms, boost or bury results, pin results, filter, or redirect. It would build on core's existing pinned and synonym support
- Percolator - saved queries that are checked against incoming documents, for alerts and subscriptions

## Text
- Chunking - splits text into passages along headings, keeps exact offsets, and maps chunks back to their parent document

# Libraries
- Hosting, HealthChecks, OpenTelemetry, EFCore
- Ubraco search provider - replace Lucene.NET again
- `Rowles.Text.Dictionaries.*` - provide Huntspell
- `Rowles.Text.Icu` - ICU4N collation keys for locale-aware sort fields, plus full transliteration
- `.Extraction.Mime` - indexes mailboxes and .eml/.mbox 