# Names and jargon

Names that only mean something inside this project. For search terms such as segment, postings or BM25, see the [glossary](https://leancorpus.com/reference/glossary).

## The project and its packages

| Name | Meaning |
| --- | --- |
| **LeanLucene** | What LeanCorpus was called until version 1.3.0, in May 2026 |
| **`Rowles.`** | The start of every project and assembly name. NuGet packages leave it out, so `Rowles.LeanCorpus` is published as `LeanCorpus`. The one exception is `Rowles.Text`. |
| **Core**, or the engine | The main `LeanCorpus` package, without the server, tools or add-ons |
| **Rowles.Text** | The text analysis code as its own package. The same source is also built into LeanCorpus. |
| **Language packs** | Optional word data for Chinese, Japanese, Korean and South East Asian languages |
| **SourceGen** | Writes the code that maps your classes to documents, at build time |
| **`vnext`** | The branch for the next major version, currently 5.0. `main` is 4.x. |
| **Level 0 to 3** | How important a project is, from primary to internal. See [Governance](Governance). |

## Server and tools

| Name | Meaning |
| --- | --- |
| **Community Server** | The single-node HTTP and gRPC server, planned for 5.0 |
| **Server.Local** | The program you run to start that server |
| **Studio** | The server's own web interface, including sign-in, users and API keys |
| **Admin UI** | The index management pages on their own, to embed in your app. Studio uses them too. |
| **LC2** | Short for LeanCorpus Console, the planned replacement for the command-line tool ([#135](https://github.com/jordansrowles/LeanCorpus/issues/135)). It is not a version number. |

## Inside the engine

| Name | Meaning |
| --- | --- |
| **DWPT** | Document writer per thread. Each one builds its own segment, so threads can index side by side. The term comes from Lucene. |
| **Admission** | The moment the writer accepts a document or delete and gives it a number. A delete only affects documents with a lower number. |
| **Lease** | A promise that a file or searcher stays usable until you let go of it |
| **Operation drain** | Waits for reads to finish before a file is unmapped |
| **Dirty file** | A file written since the last commit, which still has to be flushed to disk |
| **Index handle** | One object that owns an index's folder, writer and searchers |
| **Configuration profile** | Settings that can be layered, such as shared defaults with changes for one index |
| **Analysis identity** | The name of the text processing used for a field. The writer refuses to mix two in one field unless you accept the change. |
| **Position contract** | A mark on a segment showing that it kept the gaps left by removed stop words |
| **Field usage** | Saying up front that a field will be sorted or faceted, so 5.0 stores only what is needed |
| **Vector route** | How a vector search was answered: through the graph, or by checking every vector |

## File formats

| Name | Meaning |
| --- | --- |
| **CodecKit** | Our toolkit for reading and writing versioned, checksummed files |
| **Codec catalogue** | The list of every file format that LeanCorpus can read or write |
| **Frame** | The standard wrapper around a file's contents: what it is, its version, its length and a checksum |
| **`LCCF`** | The four letters at the start of every framed file |
| **Packed BKD** | The tree that holds points and shapes for spatial search |
| **BBQ, Int8** | Older compressed vector formats. They can still be read, but are no longer written. |

### What the files in an index are

| Files | Contents |
| --- | --- |
| `segments_N` | Commit number N: which segments make up the index |
| `.seg` | Details of one segment |
| `.cfs` | A compound file, which packs a segment's files into one |
| `.dic`, `.pos` | The terms, and where each one appears |
| `.fdt`, `.fdx` | Stored field values, and the index into them |
| `.nrm`, `.fln` | Field lengths and boosts, used for scoring |
| `.tvd`, `.tvx` | Term vectors, and the index into them |
| `.dvn`, `.dvs`, `.dss`, `.dsn`, `.dvb`, `.dvnl`, `.dsnl` | Column values for sorting, facets and aggregations |
| `.num`, `.numl`, `.bkd`, `.bkdl` | Numbers, for range searches |
| `.pbkd`, `.dvg` | Points and shapes |
| `.vec`, `.vgr` | Vectors, and the graph for searching them |
| `.vq`, `.hnsw` | Older vector formats |
| `.del` | Which documents are deleted |
| `.pbs` | Which documents are parents, for block joins |
| `write.lock` | Stops two writers opening the same index |

## Error and warning codes

| Code | Where it comes from |
| --- | --- |
| **`LLIDX`** | The index checker. The `LL` is left over from LeanLucene. |
| **`LCGEN`** | The source generator |
| **`LCDEP`** | Our own build check for `[RemoveIn("5.0.0")]`, which fails the build if old code outlives its deadline |

## Building and testing

| Name | Meaning |
| --- | --- |
| **`./devops`** | Our command for building, testing, benchmarking and making the docs |
| **Bootstrap** | Building the `./devops` command itself, after cloning or when it is out of date |
| **Workbench** | The interactive menu version of `./devops` |
| **DataForge** | Makes the datasets for tests and benchmarks. The same settings always give the same data. |
| **Lab, playlist** | A long experiment, and the file that lists its steps in order |
| **Campaign** | A set of benchmarks run one after another |
| **Drift control** | Running Lucene.NET first and last, to check that the machine didn't change speed in between |
| **Chaos test** | A test with random input, broken files or failing disks |
| **Sync point** | A place where a test can pause the engine, to force two things to happen in a set order |
| **Critical profile** | The files that [mutation testing](Spike-Mutation-testing-with-Stryker) covers |
| **Run evidence** | The saved results of a `./devops` run |

## Planning

| Name | Meaning |
| --- | --- |
| **ADR** | Architecture decision record: what we decided, and why |
| **Spike** | A short investigation to answer a question before building anything |
| **The Cooking Pot** | Plans and ideas. It began as a group of GitHub discussions. |
| **`LEAN-9` and similar** | Issue numbers from our YouTrack tracker, not from GitHub |
