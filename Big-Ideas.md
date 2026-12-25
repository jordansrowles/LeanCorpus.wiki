# Big Ideas

Things LeanCorpus could do. Nothing here is a commitment. Planned work is on the [Roadmap](Roadmap).

## Core

- **Query rules:** a Querqy-style rewrite layer driven by configuration. Rules for specific queries could add synonyms, boost, bury or pin results, filter, or redirect. It would build on the existing pinned results and synonym support.
- **Percolator:** saved queries checked against incoming documents, for alerts and subscriptions.
- **Classification:** label documents using an existing index, with Naive Bayes or nearest neighbours, and later vectors. A search feature, not a machine learning framework.
- **Small learned models:** compact, versioned files trained elsewhere, for ranking, spelling or query planning. They must be predictable, cheap, safe for Native AOT, and better than the simple version.
- **Corpus-aware storage:** choose or tune codecs per field or segment from the data itself. The choice must be visible and easy to override.
- **Search intelligence:** pick retrieval and ranking profiles from the query and corpus, and be able to explain why.

## Text

- **Chunking:** split text into passages along headings, keep exact offsets, and map chunks back to their parent document.
- **`Rowles.Text.Dictionaries.*`:** ready-made Hunspell dictionaries. The Hunspell support itself already exists.
- **`Rowles.Text.Icu`:** ICU4N collation keys for locale-aware sorting, plus full transliteration.

## Integrations

| Idea | State |
| --- | --- |
| Orchard Core search provider | In preview |
| EF Core interceptors | Planned |
| Umbraco search provider: content, media, full text and possibly hybrid search | Undecided |
| `Microsoft.Extensions.VectorData` provider | Undecided |
| Roslyn and DocFX: index symbols, source, XML docs and built documentation | Undecided |
| Marten: index documents and event projections | Undecided |
| PostgreSQL and SQL Server change data capture, without needing EF Core | Undecided |
| Health checks and OpenTelemetry packages | Undecided |
| `.Extraction.Mime`: index mailboxes, `.eml` and `.mbox` files | Undecided |
| [F# library](https://github.com/jordansrowles/LeanCorpus/issues/130) | Undecided |
| [Native C ABI](https://github.com/jordansrowles/LeanCorpus/issues/210) | Being investigated |

## .NET 11

LeanCorpus already builds for .NET 10 and .NET 11. This is what .NET 11 could still give us.

| Idea | Why |
| --- | --- |
| Built-in Zstandard | Drop the ZstdSharp dependency on .NET 11. Check format, dictionary and checksum compatibility first. |
| Hard-linked backups | Committed segment files never change, so a local backup could link to them instead of copying. It is not an independent copy, and must fall back to copying. |
| Wider SIMD: AVX-VNNI-512 and SVE | Faster Int8 vector distances on hardware that supports it. |
| `BFloat16` vectors | Half the size of Float32. Only worth it if it finds a useful place between Float32 and Int8. |
| Rune positions, UTF validation and ordinal casing | Simpler and more correct offsets and case folding in Rowles.Text. |
| JSON Lines streaming | Bulk import, export and streamed results in the Server. |
| Source-generated polymorphic JSON | Less hand-written wiring in Server contracts. |
| Partial number parsing and new stream adapters | Fewer copies and allocations in parsers, codecs and transport. |

**Already settled:** Runtime Async stays off by default. Some operations were faster and others were flat or slower, and the waiting turned out to be in filesystem syncs rather than segment writing ([#91](https://github.com/jordansrowles/LeanCorpus/issues/91), [ADR032](https://github.com/jordansrowles/LeanCorpus/blob/main/docs/content/articles/ADRs/ADR032-async-execution-runtime-async-and-storage-io.md)).

**Dropping .NET 10:** possibly midway between .NET 11 and 12, and at the latest when .NET 12 previews begin. Until then, .NET 11 must not make the shared code worse.

## Engine research

Papers worth testing against LeanCorpus. Their reported gains should not be assumed to carry over.

| Paper | What to try | Drop it if |
| --- | --- | --- |
| *SIMD Compression and the Intersection of Sorted Integers* | Decode and intersect postings together, and skip faster through very uneven lists. Some 128-bit SIMD code already exists, so measure that first. | The gain disappears once the whole query runs |
| *Operational Advice for Dense and Sparse Retrievers* | Choose exact or HNSW search for each segment, from measured crossover points | One fixed rule does as well |
| *QASP* | Spend less effort on easy vector queries and more on hard ones, with simple rules first | Recall drops on individual queries |
| *ByteX* | Exact search for small segments and graphs for large ones. IVF between them, and graphs built from quantised vectors. | IVF does not earn its place, or build memory is not a real problem |
| *BM25S* | Work out part of the score at index time | It makes indexing, merging or updates too complex |
| *BMX* | Entropy-weighted scoring | Relevance tests show no benefit |
| *When Does Low-Bit Quantization Preserve the Decisions of Vector Search?* | Record when quantisation changes a decision, not just the average error | It does not track final recall |
| *PipeANN-Filter* | Walk the graph with a cheap filter, then check the exact one | Exact or allow-list search is already good enough |
| *LEANN* | Prune graph edges but keep the hubs. Not its approach of regenerating embeddings at query time. | The graph does not get much smaller, or recall suffers |
| *The Potential of Learned Index Structures for Index Compression* | Different postings formats for rare and very common terms. The learned part stays research. | Size and speed do not both hold up |
| *Join Indices for Search Engines* | Server: stored mappings between parent and child segments | Global ordinals are just as fast |
| *Write-Read Decoupling in Modern Large-Scale Search Engines* | Server: separate indexing from serving, with lighter updates for simple fields | No real workload hits an update bottleneck |

**Also being considered:** ending HNSW searches early, better HNSW entry points, sparse neural retrieval, late interaction, and n-gram pruning for wildcard and regular expression queries.

**Already rejected:** Matryoshka prefixes, RaBitQ and product quantisation ([ADR017 to ADR019](https://github.com/jordansrowles/LeanCorpus/tree/main/docs/content/articles/ADRs)). They need a different design and new evidence to come back.
