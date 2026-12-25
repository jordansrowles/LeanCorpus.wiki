# Roadmap

Where LeanCorpus is going, in rough order. There are no dates here, and anything below the current release can move.

- What has shipped: the [changelog](https://github.com/jordansrowles/LeanCorpus/tree/main/changelog).
- The detailed 5.0 checklist: [#128](https://github.com/jordansrowles/LeanCorpus/issues/128).
- Ideas that are not planned yet: [Big Ideas](Big-Ideas).

## Release lines

| Line | Branch | What goes in |
| --- | --- | --- |
| 4.x | `main` | Fixes and additive features |
| 5.0 | `vnext` | Everything from 4.x, plus breaking changes, new index formats and the Server |

Features land in a 4.x release first when they can, then move forward into 5.0. Anything due to be removed is marked obsolete in 4.x first.

## Shipped

| Release | Theme |
| --- | --- |
| 3.0 | CodecKit and the index rework |
| 3.1 | Facets and aggregations |
| 4.0 | Geo and XY shapes, concurrent indexing, index inspection, corrected scoring |
| 4.1 | Safer and faster merging, commit and storage telemetry, Chinese, Japanese, Korean and South East Asian language packs |
| 4.2 | Writer ordering fixes, index handles, Blazor WebAssembly, previews of `LeanCorpus.DI`, `LeanCorpus.Options` and the Orchard Core search provider |

## Next: 4.3

Hardening only, with no feature work: correct results, durability, merging, faster opening of large indexes, and stronger tests.

## 4.4

More of the same: the remaining correctness fixes, stronger tests, and speed where LeanCorpus is behind other engines.

## Later 4.x

Not tied to a release number yet.

- **Analysis:** more filters and normalisers, and a way to inspect what each analysis stage does.
- **Query parsing:** better errors, a public syntax tree, escaping helpers and extension points.
- **Suggestions:** weights, payloads, deduplication and fuzzy completion.

## 5.0

5.0 is for changes that cannot go into a minor release.

- **Index formats:** smaller postings and stored fields are done ([#146](https://github.com/jordansrowles/LeanCorpus/issues/146)). Any other format change should land in the same release, so an index only has to be migrated once.
- **Breaking changes:** remove what 4.x marked obsolete.
- **Server 1.0:** the first release of LeanCorpus Server, including a [standard error contract](https://github.com/jordansrowles/LeanCorpus/issues/170).
- **Structured identifiers:** [recognise UUIDs and similar values](https://github.com/jordansrowles/LeanCorpus/issues/136).

[#128](https://github.com/jordansrowles/LeanCorpus/issues/128) also tracks these feature families. The additive parts can ship in 4.x:

- Byte vectors, several vectors per document, similarity thresholds and range fields
- `MemoryIndex`, a percolator and other ways to index, query and store data
- Query execution diagnostics: what actually ran, and what it cost
- More languages, language detection and text similarity

## 6.0: architecture and execution

6.0 changes how LeanCorpus plans and runs a search as a whole.

- **Contracts:** queries, scorers and collectors describe their cost and needs, so custom queries can be optimised too.
- **Planning:** one execution plan model, from logical intent to what ran, with the strategy chosen per segment.
- **Lifecycle and integrity:** point-in-time snapshots, checking backups without restoring them, safe repair, and limits on merge I/O.
- **Retrieval and ranking:** one pipeline for lexical search, vectors, filters, fusion and reranking, with a harness to measure relevance.

5.0 diagnostics record what happened. 6.0 adds what was estimated, what was planned, and why the alternatives were rejected.

## After 6.0

Directions, not promises. See [Big Ideas](Big-Ideas).

## How something gets onto this page

For large changes, especially ones that claim to be faster:

`observation -> investigation -> controlled evidence -> implementation`

It has to beat the simpler version already in LeanCorpus, on numbers that matter: latency, throughput, memory, index size, relevance and the worst case. Interesting is not enough.
