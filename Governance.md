# Governance

This is mostly a one-person project, so governance may sound a little silly. It is here to stop me spending too much time on things that matter less than the core.

## Project levels

The repository holds around 60 projects, including tests, benchmarks and examples. Each belongs to a level. The lower the number, the more weight it has when decisions are made.

| Level | Type | Release policy |
| --- | --- | --- |
| 0 | Primary | Released and maintained independently, with its own direction |
| 1 | Supporting | Released and supported, mainly to serve Level 0 |
| 2 | Incubating | Lives in this repository, and might be released on its own one day |
| 3 | Internal | Only for this repository, with no release planned |

### Level 0: primary

- LeanCorpus Engine
- LeanCorpus Server (not released yet)
- Rowles.Text
- LeanCorpus.OrchardCore.Search (preview)

### Level 1: supporting

- LeanCorpus.SourceGen
- LeanCorpus.Compression.LZ4, LeanCorpus.Compression.Snappy and LeanCorpus.Compression.Zstandard
- LeanCorpus.DI and LeanCorpus.Options (preview)
- LeanCorpus.Chinese, LeanCorpus.Japanese, LeanCorpus.Korean and LeanCorpus.SouthEastAsian
- LeanCorpus CLI
- LeanCorpus Studio (provisional)

### Level 2: incubating

- CodecKit
- Rowles.DataForge
- Managed DevOps tooling
- Rowles.IO.Chaos (planned)
- Reusable benchmark infrastructure (candidate)

Incubation is not a promise to publish. An experiment can be retired without affecting the public packages.

### Level 3: internal

- Unit, integration and architecture tests
- Chaos tests and state machine models
- Native AOT smoke tests
- Benchmark workloads for specific products
- Profiling experiments
- Migration fixtures and generators
- Examples and development utilities

Engine subsystems such as the FST, HNSW and postings are not Level 3. They are part of the engine, so they are Level 0.

## What there isn't

No formal approval workflow, committees, maintainer hierarchy, mandatory design proposals or separate constitution for each project.

Decisions that would be expensive to reverse are written up as [architecture decision records](https://github.com/jordansrowles/LeanCorpus/tree/main/docs/content/articles/ADRs).
