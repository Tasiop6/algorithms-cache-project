# Project Plan

## Current Findings

- The workspace was empty except for `.git`.
- The PDF has 2 pages and asks for code plus a written report.
- The three provided MetaCDN traces are present in Downloads and are large binary files:
  - `meta_reag.oracleGeneral`: about 1.09 GB, 45,623,306 records
  - `meta_rprn.oracleGeneral`: about 2.12 GB, 88,470,732 records
  - `meta_rnha.oracleGeneral`: about 2.32 GB, 96,680,668 records
- The CMU dataset README defines each request as a packed 24-byte binary record:

```c
typedef struct __attribute__((packed)) {
  uint32_t timestamp;
  uint64_t obj_id;
  uint32_t obj_size;
  int64_t next_access_vtime; // -1 if no next access
} request_t;
```

This is a good fit for Java streaming IO using `FileChannel` or buffered binary reads.

## Recommended Java Architecture

- `trace`: binary trace reader, record model, and distinct-object scan.
- `policy`: shared cache policy interface and per-algorithm implementations.
- `runner`: experiment runner for algorithms, traces, and capacities.
- `metrics`: hit/miss counters, hit rate, timing, and CSV output.
- `report`: generated result files, plots, and report assets.

## Proposed Repository Layout

```text
src/main/java/gr/uth/ece216/cacheproject/
  trace/
  policy/
    lru/
    lfu/
    lfu2/
    opt/
    lrfu/
    lirs/
    twoq/
    arc/
  runner/
  metrics/
src/test/java/
data/
docs/
reports/
results/
```

## Implementation Strategy

1. Build the trace reader and verify the first records against known samples.
2. Add a distinct-object counter that streams each trace once.
3. Implement a small shared `CachePolicy` interface.
4. Start with LRU, LFU, and LFU-2 because they validate the framework quickly.
5. Add OPT using the trace's `next_access_vtime` field where possible.
6. Add LRFU, LIRS, 2Q, and ARC with references and tests for small hand-built traces.
7. Run full experiments only after small correctness tests pass.
8. Export CSV results and generate plots.
9. Write the final report from the tested implementation and measured results.

## Link Access Check

- CMU MetaCDN dataset index: accessible.
- CMU cache dataset README/format: accessible.
- 2Q VLDB PDF: accessible.
- IEEE links for LRFU and ARC: blocked by the IEEE JavaScript/bot verification page in this environment.
- ACM DOI page for LIRS: not directly accessible here, so we should use allowed mirrors, university PDFs, or bibliographic summaries if needed.

## Important Design Choice

The assignment defines cache capacity as a percentage of distinct objects, not bytes. Even though each trace record includes `obj_size`, the first implementation should treat capacity as "number of cached object IDs" unless the instructor clarifies otherwise.

