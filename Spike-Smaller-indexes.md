# Spike: smaller indexes

| | |
| --- | --- |
| **Question** | Why are LeanCorpus indexes bigger than those of Lucene.NET and Tantivy, and can they shrink without slowing anything down? |
| **State** | Done, December 2026. Built for 5.0, which is not released yet. |
| **Answer** | Yes. The test index is 22% smaller, and about the same size as the other two. |
| **Decisions** | [ADR058](https://github.com/jordansrowles/LeanCorpus/blob/vnext/docs/content/articles/ADRs/ADR058-postings-and-stored-field-size-reduction.md) and [ADR060](https://github.com/jordansrowles/LeanCorpus/blob/vnext/docs/content/articles/ADRs/ADR060-schema-driven-field-usage.md) |
| **Issue** | [#146](https://github.com/jordansrowles/LeanCorpus/issues/146) |

It started with a [size comparison by a user](https://github.com/jordansrowles/LeanCorpus/issues/139).

## Result

215,778 Wikipedia abstracts, 169.6 MiB of raw text, merged down to four segments.

| Index | Size | Compared with raw text |
| --- | --- | --- |
| LeanCorpus 4.1 | 238.7 MiB | 141% |
| **LeanCorpus 5.0** | **186.3 MiB** | **110%** |
| LeanCorpus 5.0, with two fields set up for sorting and facets | 192.8 MiB | 114% |
| Lucene.NET 4.8 | 185.4 MiB | 109% |
| Tantivy | 191.5 MiB | 113% |

The third row is the fair comparison with 4.1, because 4.1 always made those fields sortable. That is a 19% saving.

## Where the space went

In MiB:

| Part of the index | 4.1 | 5.0 | 5.0, with sorting and facets |
| --- | --- | --- | --- |
| Postings | 109.2 | 66.2 | 66.2 |
| Stored fields | 106.1 | 106.1 | 106.1 |
| Sorting and facet data | 9.3 | 0 | 6.5 |
| Term dictionary | 7.8 | 7.7 | 7.7 |
| Numbers and points | 5.0 | 5.0 | 5.0 |
| Everything else | 1.4 | 1.4 | 1.4 |

## What changed

### Postings: 39% smaller

- **Stopped storing the same number twice.** Every document stored how many positions a word had, which its frequency already says. That alone was about 17 MiB.
- **Smaller word records.** Each word used a fixed 23 bytes or so for offsets and counts. They now take only the bytes they need.
- **Rare words stored in place.** A word found in one document, such as an ID, no longer needs its own list.

### Sorting and facet data: only when asked for

4.x wrote sorting and facet data for every keyword and number field, used or not. In 5.0, a field gets it only if the schema says it is sorted or faceted on.

This is a breaking change. Trying to sort on a field that was not set up for it gives an error.

### Stored fields: left alone

Stored fields are now the largest part of the index, so we tested other ways to compress them:

| Compression | Times smaller | Speed when writing |
| --- | --- | --- |
| **Deflate, fastest (default)** | 2.67 | 245 MB/s |
| Deflate, optimal | 3.80 | 76 MB/s |
| Zstandard | 3.65 | 141 MB/s |
| Brotli | 3.30 | 195 MB/s |
| Snappy | 2.58 | 475 MB/s |
| LZ4 | 2.36 | 420 MB/s |

"Deflate, optimal" was the first choice. Then the benchmarks showed it made indexing 20 to 50% slower and merging 20 to 34% slower, so the default stayed as it was.

Zstandard is the better all-round choice for anyone who wants smaller files. It is not the default because .NET 10 has no built-in version.

This also turned up a bug: merges ignored the chosen compression and always used Deflate. That is fixed in 5.0.

## Did it slow anything down?

The limit was 5%.

| | Change |
| --- | --- |
| Word searches | None |
| Phrase searches | 4 to 8% faster, with about 60% less memory allocated |
| Merging | 10 to 26% faster |
| Indexing | The same or faster in most cases. The worst was 4% slower, within the noise. |

## Moving from 4.x

- 5.0 can search a 4.x index as it is. To add to it, the index must be migrated first.
- 4.x cannot open a 5.0 index.
- Migrating a real 4.1 index kept every document, frequency and position, and searches gave exactly the same scores.
- An interrupted migration leaves the original untouched, and can be resumed or abandoned.
- The migration tests also pass on Windows.

## Limits

- The sizes come from one set of short documents. Yours will differ, especially if you store a lot of text.
- The Lucene.NET and Tantivy sizes were measured earlier on the same documents, and not repeated for the final result.
- The speed tests used 20,000 generated documents on a shared four-core machine.

## What is left

Stored fields are where any further saving has to come from. .NET 11 has Zstandard built in, so it could become the default once .NET 10 support ends.
