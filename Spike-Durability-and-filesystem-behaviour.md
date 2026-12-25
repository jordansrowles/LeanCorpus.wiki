# Spike: durability and filesystem behaviour

| | |
| --- | --- |
| **Question** | Why are durable commits sometimes so expensive, especially on Windows, and can they be faster without becoming less safe? |
| **Spike 1:** compound files | Done, October 2026 |
| **Spike 2:** Windows flushing and commit publication | Done, October 2026 |
| **Spike 3:** independent machines | Not run yet |
| **Original write-up** | [Discussion #95](https://github.com/jordansrowles/LeanCorpus/discussions/95) |

These are results from particular builds and machines in October 2026, not a description of how the current release behaves.

## Findings

1. **Compound files cut the number of files a commit has to flush**, in every case tested. How much time that saves depends on the platform and the kind of commit.
2. **On Windows, the time goes on flushing.** Opening and closing files costs very little.
3. **Surviving a process crash is not the same as surviving a machine reset.** All three ways of publishing a commit passed every process crash test, and all three failed at least one hard reset.
4. **No faster publication method was adopted.** The quickest took about 2.4 ms, but none of them earned a stronger safety claim.

## Spike 1: compound files

The same nine segments of 10,000 documents were committed as separate files and as compound files.

### Files to flush

| Commit | Files needing a flush | Flush requests |
| --- | --- | --- |
| Fresh or steady | 12 to 4 | 13 to 5 |
| First after reopening | 111 to 31 | 112 to 32 |

The amount of data was almost the same, so the saving comes from having fewer files, not fewer bytes.

The first commit after reopening is a special case. LeanCorpus cannot know whether the files it inherited are safely on disk, so it flushes them all once.

### Time saved by compound files

Median for the whole operation. A negative number means compound files were slower.

| Commit | Linux, ext4 | Windows, NTFS |
| --- | --- | --- |
| Fresh | -204 ms | 164 ms |
| First after reopening | 3,475 ms | 522 ms |
| Steady | -77 ms | 129 ms |

The large Linux saving and the Windows saving on fresh commits held when any one of the five runs was left out. The other results are less certain.

## Spike 2: flushing and publication

Publishing is the last step of a commit, when the new commit marker becomes visible. Three methods were compared on Windows:

| Method | How it publishes | Time to confirm, separate / compound files |
| --- | --- | --- |
| Current at the time | Rename, then try to flush the directory | 11.0 / 13.5 ms |
| Write-through | Write-through rename only | 2.4 / 2.4 ms |
| Both | Write-through rename, then try to flush the directory | 29.0 / 29.2 ms |

### Recovery

| Test | Passed |
| --- | --- |
| Process killed | 165 of 165 |
| Injected failures | 36 of 36 |
| Virtual machine hard reset | 77 of 84 |

The seven hard reset failures:

| Method | Failures | What happened |
| --- | --- | --- |
| Current at the time | 3 | Two commits were lost, and one left the test directory unreadable |
| Write-through | 3 | Three commits were lost |
| Both | 1 | One commit was lost |

In all six lost commits, `Commit()` had already returned successfully. There are too few trials to say that one method is safer than another.

## Limits

- The Windows machine was a virtual one on a Linux host. A hard reset there also tests the virtual disk and the host, and is not the same as pulling the power on a real machine.
- The virtual disk is not suitable for judging real disk speed.
- Runs on hosted CI agreed that Windows is dominated by flushing, but their timings differed. The comparison was inconclusive, because one storage setting of the local virtual machine was not recorded.
- Linux and Windows ran on different storage, so their times should not be compared with each other.

## Spike 3: not run yet

The next step is to repeat the measurements on several separate Linux and Windows machines, instead of many runs on one.

It should show whether these hold everywhere:

- Compound files mean fewer files to flush and fewer flush requests.
- Windows commits are dominated by flushing.
- Fresh, first after reopening and steady commits behave differently, so they must be measured separately.

LeanCorpus 4.1 added [commit and storage telemetry](https://github.com/jordansrowles/LeanCorpus/blob/main/docs/content/articles/ADRs/ADR055-store-telemetry-contract.md) that reports most of this directly, so Spike 3 should need far less custom instrumentation.

The aim has not changed: make commits faster and more predictable, without weakening what a successful durable commit means.
