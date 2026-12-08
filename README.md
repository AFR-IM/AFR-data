# AFR-data

Public scan data repository for [afr.im](https://afr.im) — AI-Friendliness Rated Directory.

This repository is the **single source of truth (SSOT)** for AFR scan snapshots.
The site frontend rebuilds from this data; the D1 database can be fully rebuilt from it.

## Structure

```
scans/YYYY/MM/DD/{domain}.json   # daily scan snapshots (signals + AFR result)
recompute/                       # recomputation report (see below)
corrections/                     # community PR corrections (triggers rescan)
badges/manifest.json             # badge registry
ads/active.json                  # active sponsored placements (read by Worker)
scan-cursor.json                 # the Tranco cursor (see below)
```

## The Tranco cursor

`scan-cursor.json` records the highest Tranco rank the pipeline has
**attempted**:

```json
{ "lastRank": 11000, "updatedAt": "2026-11-22" }
```

It is written by the scan workflow after a segment was really scanned,
and it is what tells the next run which ranks to take. It used to be
derived from the number of snapshot files in this repo, but a rescan of
an old site writes a second file and an on-demand submission from a
rank-500,000 site writes one too — the count ran ahead of the ranks and
whole segments were skipped.

Note that the cursor is the *attempted* rank, not the *covered* one: a
domain the scanner cannot reach (blocked, no DNS, a challenge page)
leaves a hole in the coverage, and the weekly rescan retries it.

## Data format

Each `scans/.../{domain}.json`:

```json
{
  "signals": { "domain": "...", "fetchedAt": "...", "scannerVersion": "scanner-0.1.0", "...": "raw probes" },
  "afr":     { "score": 42, "grade": "D", "strategyTag": "Unconfigured", "layers": ["..."], "breakdown": {} }
}
```

- Engine: `packages/afr` in [AFR-IM/AFR-web](https://github.com/AFR-IM/AFR-web)
- Scoring is a pure function of the recorded signals, but the record is not the whole input: raw response bodies are not published, so a replay reproduces the file-derived checks and not the body-derived ones. `recompute/` publishes that gap per snapshot.

## Recomputation report

`recompute/` holds one dated pair of files:

```
recompute/YYYY-MM-DD.jsonl         # one line per snapshot
recompute/YYYY-MM-DD.summary.json  # the aggregate
```

They are generated — never hand-edited — by `scripts/verify-scores.mjs` in
AFR-web, which replays every published snapshot through the current engine
(`scoreAfr(signals)`), compares the result with the score stored in the file,
and writes one compact JSON record per snapshot. The tool is read-only: no
snapshot is ever rewritten, and every snapshot in `scans/` keeps the score it
was published with.

`delta` is the honest measure of one thing: **a stored score was computed while
the raw response bodies were still in hand, and those bodies are not published**
(see the body-pruning policy of 2026-12-01). A replay from `signals` alone
therefore cannot reproduce the body-derived checks — most of L2, plus
`l1.basic-availability` — so a site whose legibility came from its markup
replays lower than it was published. This is the price of the pruning, not an
engine defect and not an error in the snapshot.

Two consequences worth keeping in mind when reading the file:

- A `delta` of 0 means the score survives the pruning: it was earned from
  evidence the corpus still publishes (the probe statuses).
- A positive `delta` is possible. A restrictive `robots.txt` that blocked AI
  crawlers was a 0-point check while its text was readable; replayed against a
  pruned body it parses as an empty policy, which scores higher. Roughly 4% of
  the corpus moves this way — the sign is not a verdict.

Fields of one `recompute/*.jsonl` line:

| field | meaning |
| --- | --- |
| `domain` | site as recorded on the snapshot |
| `scannedAt` | scan timestamp (`afr.scannedAt`, falling back to `signals.fetchedAt`) |
| `scannerVersion` | crawler version that produced the signals |
| `engine` | engine the replay ran on — the current release, not the stored one |
| `stored` | score written into the snapshot at scan time |
| `storedEngine` | engine that wrote `stored` |
| `current` | score the published record reproduces today |
| `delta` | `current - stored`; `null` when the snapshot has no stored score |
| `bodyKept` | whether a non-empty homepage body is still present in the record |
| `state` | stored state (`scored` / `pending`) |

The summary file carries `total`, `compared`, `mismatches`, `avgAbsDelta`,
`bodyKept`, `pending`, and a `byEngine` breakdown keyed by the engine that wrote
the stored score — the row for the current engine is the cleanest reading of the
pruning's cost, because there the engine cannot be the cause. Reproduce the pair
from a checkout with:

```sh
node scripts/verify-scores.mjs ../AFR-data/scans \
  --out ../AFR-data/recompute/YYYY-MM-DD.jsonl \
  --summary ../AFR-data/recompute/YYYY-MM-DD.summary.json
```

As of 2026-12-08 (engine `afr-1.6.0`, 24,061 snapshots over 15,681 domains):
15,471 records move (`avgAbsDelta` 12.1), no snapshot retains a homepage body,
8,174 are `pending`, and the 12,091 snapshots already written by `afr-1.6.0`
still move on average 14.8 points. Corpus files count snapshots, not sites — a
rescanned domain appears once per scan.

## Corrections

Open a PR adding/fixing entries under `corrections/`; merged corrections trigger a rescan of the affected domain.
