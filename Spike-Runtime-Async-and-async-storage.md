# Spike: Runtime Async and async storage

| | |
| --- | --- |
| **Questions** | Does .NET 11 Runtime Async make indexing faster? Should LeanCorpus write its files asynchronously? |
| **State** | Done, September 2026 |
| **Answer** | No to both, for now |
| **Decision** | [ADR032](https://github.com/jordansrowles/LeanCorpus/blob/main/docs/content/articles/ADRs/ADR032-async-execution-runtime-async-and-storage-io.md) |
| **Issue** | [#91](https://github.com/jordansrowles/LeanCorpus/issues/91) |

These results are from a .NET 11 preview (preview 7), not the final release.

## Findings

1. **Runtime Async made no consistent difference.** One way of indexing was faster, three were slower and one did not change.
2. **The waiting is in flushing, not writing.** When a commit waits on the disk, it is mostly waiting for `fsync` to confirm that files are safely stored.
3. **Async writes would not fix that.** .NET has no asynchronous way to flush files and directories durably on every platform we support.

## Part 1: Runtime Async

Runtime Async moves the work behind `async` and `await` from the compiler into the runtime. The same code was built with it off and on.

Each figure is the average of three separate runs, indexing 1,000 real documents on Linux.

| How documents were added | Off | On | Change |
| --- | --- | --- | --- |
| `AddDocument` | 196.7 ms | 201.7 ms | 2.5% slower |
| `AddDocumentAsync`, one at a time | 199.8 ms | 206.8 ms | 3.5% slower |
| `AddDocumentsAsync`, in a batch | 212.6 ms | 198.7 ms | 6.5% faster |
| Concurrent async batch | 192.8 ms | 207.6 ms | 7.7% slower |
| Many callers using `AddDocumentAsync` | 13.35 s | 13.28 s | 0.5% faster |

`AddDocument` is not async, so its 2.5% gives an idea of how much these runs vary on their own.

An early single run on Windows, using generated documents, had one-at-a-time async indexing about 25% faster. The repeated Linux runs showed nothing like it, which is a good reason not to decide anything from one short run.

Nothing broke with it on. The Core, Server and Native AOT tests on Linux passed both ways.

## Part 2: async storage

Before building async file writing, we checked whether LeanCorpus spends enough time waiting on the disk to need it. System calls were traced while it flushed and committed 10,000 documents of each kind.

| Data | Where the time went |
| --- | --- |
| Stored fields | Waiting for `fsync` mattered. One commit spent 384 ms in a single call. |
| DocValues | Waiting for `fsync` mattered |
| Text and postings | Waiting for `fsync` mattered |
| Vectors | Mostly CPU work, building the graph |

So making every file write asynchronous would add a lot of small async operations and complicate the storage code, without touching the slow part. Wrapping `fsync` in `Task.Run` only moves the wait to another thread.

The prototype was not built.

## What we decided

- Runtime Async stays off.
- Indexing, searching and file writing stay synchronous inside the engine, and parallel where that helps.
- Async is used where there is something outside the engine to wait for: network requests, streaming input, connectors and remote backups.
- The async indexing methods stay. They let a caller wait for space in the queue without blocking a thread.

## Limits

- The performance decision rests on one Linux machine.
- The full set of Windows and Native AOT comparisons was left unfinished on purpose, because it was unlikely to change the answer.
- The traces covered warm-up as well as measured runs, so they show where the waiting is, not an exact share of the time.

## When to look again

- Runtime Async changes enough to alter these results.
- .NET gains an asynchronous durable flush that works on every platform, or `io_uring` changes how file access works on Linux.
- A real workload runs short of threads because they are waiting on storage.
- The Server shows clear gains from async I/O when searching and indexing at the same time.

The next idea for cheaper commits is flushing fewer files. See [durability and filesystem behaviour](Spike-Durability-and-filesystem-behaviour).
