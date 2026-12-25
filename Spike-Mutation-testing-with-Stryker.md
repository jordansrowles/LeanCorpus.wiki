# Spike: mutation testing with Stryker

| | |
| --- | --- |
| **Question** | Can Stryker.NET show us which tests would miss a real bug, at a cost we can live with? |
| **State** | Done, December 2026 |
| **Answer** | Yes, for chosen parts of the code and run on request. Not on every pull request. |
| **Decision** | [ADR006](https://github.com/jordansrowles/LeanCorpus/blob/main/docs/content/articles/ADRs/ADR006-stryker-deferred.md) |
| **Issue** | [#124](https://github.com/jordansrowles/LeanCorpus/issues/124) |
| **How to run it** | [Mutation testing guide](https://github.com/jordansrowles/LeanCorpus/blob/main/docs/content/contributors/testing/mutation.md) |

Stryker makes a small change to the code, such as turning `<` into `<=`, and runs the tests again. If a test fails, the change was caught. If everything still passes, a real bug in that spot could go unnoticed too.

## Findings

1. **It works now.** An earlier attempt with Stryker 4.14.2 failed every time. Version 5.2.0 runs properly on LeanCorpus.
2. **The results can be trusted within limits.** Repeated and parallel runs of the same code agreed, apart from one result caused by a test of ours.
3. **It finds real gaps,** including some in the code that keeps commits safe.
4. **It is slow.** Even one file takes about 10 minutes.

## Latest scores

From the first full run, 20 to 22 December 2026, on the code as it was before most of the 4.3 test work.

| Area | Changes tested | Caught | Score |
| --- | --- | --- | --- |
| Storage | 1,708 | 874 | 51% |
| Indexing | 9,795 | 5,574 | 57% |
| Codecs | 14,426 | 8,711 | 60% |
| Search | 17,146 | 10,116 | 59% |
| Rest of Core | 1,911 | 969 | 51% |
| Rowles.Text | 6,156 | 4,156 | 68% |
| **Total** | **51,142** | **30,400** | **59%** |

"Caught" includes changes that made the tests time out. "Changes tested" includes code that none of the chosen tests reached.

**The Core scores are lower than they should be.** Those runs left out the chaos tests, which simulate crashes and power loss, and a few tests too slow for Stryker. Storage and indexing are affected most.

There is no target score. Some changes make no visible difference, such as the wording of a message, and a total hides which gaps matter.

## Why the first attempt failed

Stryker 4.14.2 could not compile LeanCorpus once it had changed it. We first blamed generated `global using` files. That was wrong.

Repeating the failure showed the real cause: Stryker could not undo some of its own changes to the generated Snowball stemmers. The failure was already gone in version 4.16.0.

## Can the results be trusted?

- **Known bugs are caught.** Two changes picked in advance were both caught, and making the change by hand broke the same tests.
- **Parallel runs agree.** One, two and four workers gave the same result for every change in the CodecKit test.
- **One result did move** with timing. The test was reading a counter shared by the whole process, so other tests could affect it. That was our bug, and it is fixed.
- **Generated code works,** including source-generated JSON, native calls and our own source generator.

## What the first sample found

It covered part of the storage and codec code. The changes that no test caught fell into 17 groups:

| Kind | Groups |
| --- | --- |
| Real gaps in the tests | 9 |
| Tests that ran the code but checked too little | 3 |
| Only testable on Windows | 2 |
| Changes that make no difference | 2 |
| Unreliable test | 1 |

Two examples:

- No test opened a valid file with an empty body. Three lines fixed that.
- Removing a directory flush went unnoticed. A normal test cannot see a missing flush, so this needs simulated failures. It fed into the [chaos testing work](https://github.com/jordansrowles/LeanCorpus/issues/126).

## What it costs

On a four-core machine, except the full run:

| Run | Time |
| --- | --- |
| One file | About 11 minutes, plus 2 to 8 seconds per change |
| The critical files | About 95 minutes |
| Everything, one area at a time, on a server | About 49 hours |

Most of a small run is fixed cost. Stryker builds and changes the whole library, around 70,000 changes, even when it only tests one file.

Without a filter, working out which tests cover which code would take about 2.5 hours before testing a single change.

## What we decided

- Stryker runs when someone asks for it. Pull requests and pushes never start it.
- A short list of critical files has its own fast tests, marked for mutation testing: file formats, postings, commits, deletes and durable storage.
- Every run chooses its tests with a filter, and uses two workers unless told otherwise.

## What happened next

- `./devops stryker` can now run one file, the critical files or a whole area.
- The gaps that could lose data or return wrong results come first. Many were closed during the work on 4.3, and the rest are planned for 4.4.

## Limits

- Gaps in commit and storage code are checked again with the chaos tests on before anyone acts on them.
- Windows file sharing and retries can only be tested on Windows.
- A change that no test caught is a question, not a bug. Each one needs a person to look at it.
