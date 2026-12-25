# Spike: native C ABI

| | |
| --- | --- |
| **Question** | Can C, Python, Java, Rust and others use LeanCorpus without installing .NET? |
| **State** | In progress, December 2026 |
| **Answer so far** | Yes, it works on Linux. Whether to ship it is not decided. |
| **Issue** | [#210](https://github.com/jordansrowles/LeanCorpus/issues/210) |

The idea is an optional library, `LeanCorpus.Native`, compiled with Native AOT. Its C functions and header are generated from the public .NET API. The engine itself does not change.

## Findings

1. **It works.** C, Python and Java can all index and search, on .NET 10 and 11, with no leaked handles.
2. **Most of the API can be generated:** 86% of public members, with only 22 functions written by hand.
3. **Text searches are about 15% slower** than on normal .NET, with the best portable setting tried.
4. **The C layer costs almost nothing.** The slowdown comes from Native AOT.
5. **The risk is in the details:** crashes in the host program, who owns each object, and never breaking old callers.

## How it works

- One line per engine type generates its C functions, a documented header and an entry in a lock file.
- Calls that need a different shape in C are written by hand, such as fetching all the hits at once.
- Objects are passed as handles and checked on every call. A stale or wrong handle returns an error.
- .NET exceptions never reach the caller. Every function that can fail returns a status.

## How much of the API it covers

| | Chosen types | Public API | Every type |
| --- | --- | --- | --- |
| C functions | 201 | 2,744 | 3,130 |
| Members covered | 87% | 86% | 85% |
| Library size, 64-bit Linux | 10.3 MB | 14.8 MB | 15.3 MB |

"Public API" leaves out the `Codecs`, `Store`, `Util` and `Linq` namespaces, and is the direction so far. Covering every type would turn engine internals into a promise to C callers.

The C, Python and Java tests use the chosen types. Facets, sorting and vector search were also tested from Python with the public API build.

**Still missing:** dictionaries, lists of tuples, callbacks, `async` and `DateTimeOffset`. Without callbacks, C programs cannot supply custom analysers, collectors or logging.

## Speed

Six text queries over 200,000 documents, compared with normal .NET:

| Build | Average |
| --- | --- |
| .NET program compiled with Native AOT | 20% slower |
| Called from C, default settings | 21% slower |
| Called from C, `OptimizationPreference=Speed` | 15% slower |

Normal .NET watches the code as it runs and optimises it again. Native AOT cannot. Turning that off in normal .NET costs about 15% too, so it probably explains most of the gap.

An empty call from C takes about 20 ns.

## Keeping old programs working

The lock file records every function, struct layout and enum value, and the build checks it.

| Change | What the build does |
| --- | --- |
| Function removed or changed | Fails |
| New C# overload | Existing functions keep their names |
| Enum value added or moved | Warns. C callers keep the old numbers and the library translates. |
| Enum value removed | Fails |
| Field added to the end of a struct that records its size | Warns. Old and new programs both work. |
| Any other struct change | Fails |

Enums matter more than they look: 39 of the 64 public enums take their numbers from the order they are declared in. Adding one in the middle would silently renumber the rest.

An old client still worked with a newer library that had a renumbered enum and a larger struct. The lock file cannot catch a change of meaning, such as a timeout moving from seconds to milliseconds.

## Problems found along the way

| Problem | What we do |
| --- | --- |
| The first call into the library can crash the host program ([dotnet/runtime #136201](https://github.com/dotnet/runtime/issues/136201)) | The generated code avoids it. The fix is only in .NET 12, so this has to stay until then. |
| An exception escaping into C ends the program | Every function catches and returns a status |
| Raw .NET handles can be freed twice, or point to the wrong object | Use checked handles instead |
| A forked process cannot use its parent's index. This affects Python `multiprocessing`. | Detected on Linux, and returns an error |
| A machine without ICU cannot start the library | ICU is turned off. 96 multilingual queries gave the same counts either way. |
| A build for newer CPUs crashes on older ones | Keep the default instruction set |
| Loading .NET changes how the host handles some signals | Needs documenting |

## Why not an existing tool

- **Beyond.NET** is the closest match. It numbers overloads by position, so adding one can change what an existing function does.
- **DNNE** needs .NET installed, and every export is still written by hand.
- **BUTR.NativeAOT** makes headers, but does not generate an API.

Only Beyond.NET was run. The other two were judged from their documentation or source.

So we wrote our own. It is not tied to LeanCorpus, and could become a package one day. See [C ABI generator](Spike-C-ABI-generator) for how it works, with examples.

## Limits

- Only 64-bit Linux with glibc 2.34 or later has been tried.
- The speed tests ran on one busy four-core machine without AVX2. The gap may be bigger on newer CPUs.
- Indexing and vector search have not been timed.

## Still to decide

- Which namespaces and overloads to include. Everything included has to be supported.
- What to do about callbacks, dictionaries and async.
- How it ships. The current suggestion is a zip for each platform on the GitHub release.
- Whether it ships at all. That needs a decision record, a build route, and testing on each platform.

The version stays at 0.x until something uses it.
