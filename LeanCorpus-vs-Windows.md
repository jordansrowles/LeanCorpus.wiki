# LeanCorpus vs. Windows

Named after [issue #35](https://github.com/jordansrowles/LeanCorpus/issues/35), and after a commit message from July 2026 that ends "Please for the love of god Window, please".

LeanCorpus supports Windows, and tests there must pass before a release. Getting there took longer than on any other platform. This page covers what went wrong, what we changed, and how often it turned out to be our own fault.

## Why Windows is harder

A search index is a folder of files that are always being written, renamed, read and deleted. Linux and Windows disagree about most of that.

| | Linux | Windows |
| --- | --- | --- |
| Deleting a file that is in use | Works. The data goes when the last reader finishes. | Usually refused, always for a memory-mapped file |
| Renaming a file you still have open | Works | Refused, unless it was opened with permission to share |
| Flushing a folder to disk | Works | Often refused with "access denied" |
| `Vec` and `vec` as file names | Two files | One file |
| Antivirus | Rare | Defender can open a new file before we have finished with it |

## The short history

| When | What happened |
| --- | --- |
| June 2026 | [#34](https://github.com/jordansrowles/LeanCorpus/issues/34): a user's blog search fails with missing segment files. Fixed in 1.4.2. |
| July | 19 migration tests keep failing on Windows. The cause was our own open file. |
| August | [#59](https://github.com/jordansrowles/LeanCorpus/issues/59) and [#61](https://github.com/jordansrowles/LeanCorpus/issues/61): Windows file handling gets its own layer, released in 3.0. |
| September | [#86](https://github.com/jordansrowles/LeanCorpus/issues/86): rare failures under stress uncover a leaked lock. Fixed in 3.1.1. |
| October | [#87](https://github.com/jordansrowles/LeanCorpus/issues/87): 30 measured runs show where the time really goes. |
| December | 4.2.2 stops two vector fields sharing one file. |

## Round 1: files that would not go away

[@FreeApophis](https://github.com/FreeApophis) reported that commits failed after a few hundred updates while searches were running. A merge was deleting segment files that a search still had mapped into memory.

The bug could be reproduced on Linux too. Windows made it harder to fix, because a mapped file cannot be deleted there at all.

**What changed:** LeanCorpus now counts who is using each file, and deletes it only when the last reader lets go.

## Round 2: blaming Defender

Nineteen migration tests failed on Windows with "the process cannot access the file because it is being used by another process". We blamed antivirus and slow memory-map clean-up. Seven commits added retries, longer waits and forced clean-up. None of them worked.

The other process was us. The code renamed a file while it still had it open for writing. Linux allows that. Windows does not, and no amount of retrying would have helped.

**What changed:** files are always closed before they are renamed. [ADR010](https://github.com/jordansrowles/LeanCorpus/blob/main/docs/content/articles/ADRs/ADR010-close-before-rename-migration.md) has the full story.

## Round 3: too many retries

The retries caused a problem of their own. Opening a file for writing was also retried, so threads competing for the write lock each waited five seconds before giving up. Real errors, such as missing permissions, were delayed too.

**What changed:** only three Windows errors are retried now: a sharing violation, a lock violation and a file waiting to be deleted. That is at most five retries, 200 ms apart. Everything else fails straight away.

## Round 4: slow commits

A durable commit asks the disk to confirm that every new file is safely stored. On Windows, that was most of the cost. This test indexed 1,000 small documents on a Windows Server 2025 virtual machine, with Defender on:

| Durable | Compound files | Time | Disk flushes |
| --- | --- | ---: | ---: |
| No | No | 28 ms | 0 |
| No | Yes | 73 ms | 0 |
| Yes | No | 620 ms | 19 |
| Yes | Yes | 308 ms | 7 |

Nothing was retried in any run, so Defender was not locking files here. The time went on flushing.

**What changed:**

- Commits flush only the files that changed, and no longer check the whole folder.
- Files packed into one compound file share a single memory mapping.
- If a drive refuses to flush folders, LeanCorpus remembers and stops asking.

Compound files are still off by default, because they slow down commits that are not durable. The [durability spike](Spike-Durability-and-filesystem-behaviour) looks at this in more depth.

## Round 5: the lock that leaked

Stress tests on Windows sometimes could not delete their own folders, because `write.lock` was still open. If `IndexWriter` failed while opening an index, it kept the lock. Linux deleted the file anyway and hid the bug.

**What changed:** a writer that fails to open now releases its lock.

The same runs also hit a rare "access denied" error while saving a segment. We fixed a test that left files open and a locking mistake in merging, and 9,302 test runs on Windows then passed. We never proved what caused the original error. Failed renames now record the paths, the error code and the number of retries, in case it comes back.

## Round 6: `Vec` and `vec`

Each vector field had a file named after it. On Windows and macOS, fields called `Vec` and `vec` ended up in the same file. One field silently returned the other's results, or searches failed.

**What changed:** since 4.2.2, such fields get separate files. An index already affected needs rebuilding, because one field's vectors are lost.

## Smaller annoyances

- Build tools could not delete temporary folders, because MSBuild was still running in the background.
- Child processes held on to files for a moment after they exited.
- Our own tooling could not replace a file that it was also reading.
- Reserving disk space up front helps on Linux, but not on Windows, so Windows skips it.

## What we learnt

1. **Suspect yourself first.** If a retry fails every time, it isn't antivirus.
2. **Windows finds real bugs.** The leaked lock was wrong everywhere. Only Windows complained.
3. **Measure before tuning.** We expected Defender and retries to be the slow part. It was flushing.
4. **Keep it in one place.** Most Windows file handling now sits in one small layer.

## Using LeanCorpus on Windows

- Dispose of searchers, readers, writers and snapshots. An open one can stop files being deleted.
- If you make many durable commits, try `UseCompoundFile = true` and measure it.
- Commit in batches where you can. Every durable commit has to wait for the disk.
- If a file error keeps coming back, look for an open handle before blaming antivirus.

## Still open

- What survives a real power cut. We have only tested hard resets of a virtual machine, where 77 of 84 passed across three ways of saving a commit.
- Whether a folder flush can be guaranteed. Windows does not document it, so we treat it as best effort.
- The [C ABI spike](Spike-Native-C-ABI) has not been tried on Windows.
