# CollectorMergeReceipt

[配布ZIPをダウンロード](./CollectorMergeReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline compatibility receipts for sequential Java Collectors.toMap and Collectors.toUnmodifiableMap. 日本語: README.ja.md（配布ZIP内: README.ja.md）.

A merge function that returns null removes a key. If the key appears later, its insertion position and later callback history can change, even when the final bindings are identical. Changing a mutable collector into an unmodifiable collector can change the result's behavior without changing any entries. A nullable key may fail late in the finisher rather than when its row is accumulated. This tool compares these events for a bounded synthetic row fixture and finds the smallest explicitly allowed collector-policy change that preserves nominated observations.

The standard APIs perform all real collections. The added value is finite comparative repair, independently verified callback/phase/partial-map observations, and standalone replay. CollectorGroupingReceipt instead focuses on grouping/partitioning and downstream filtering/flatMapping; MapUpdateReceipt focuses on individual mutable Map callback updates. This tool specifically addresses duplicate-key handling and reduction from a sequential source into a final map.

## Run

Python 3.10+ standard library and OpenJDK 21.0.13.1 source-file launch/compiler support. Verified CPython 3.12.16 and the specified JVM on Linux. Unsupported versions, native failure or disagreement produce HOLD. No account, network, extra packages, payment, real records or arbitrary code.

From a fresh extracted directory:

    python3 collector_merge.py plan examples/01-same-entry-map-different-reinsertion-order.json --out my-receipt.json --export my-replay
    python3 collector_merge.py check examples/01-same-entry-map-different-reinsertion-order.json my-receipt.json
    python3 my-replay/replay.py my-replay/recipe.json --out-dir my-observation

The first example collects [(B,1),(A,2),(B,3),(B,1)]. The old linked collector deletes B on its duplicate and reinserts later B, so its final encounter order is A,B. The candidate keeps the first value and order B,A. Both binding sets are A→2, B→1. One permitted edit restores order and preserves the candidate entries. The exported fixed Java source and replay.py run independently of the planner. The .final files are canonical ASCII JSON pairs plus LF, sorted for byte comparison (not a native map serialization or proof of actual encounter order). .evidence.json retains events and order.

## Finite contract

UTF-8 JSON with unique keys, capped at 6 MB:

- version: integer 1.
- steps: 1–12 independent collector-policy sites; each {"old": POLICY, "choices": [POLICY, ...]} with 1–5 distinct allowed choices. First is candidate, old need not be a choice. Every stage executes its policy on a **fresh stream of the same input fixture**, not on the previous stage's result. Stage 0 runs a fixed strict identity/unfiltered baseline.
- fixtures: 1–4 named sets, each {"rows":[{"key":"A","value":1},{"key":"A","value":null}]}. Up to eight rows, including empty. Keys limited to null, empty string, A/B/C/a/b/c. Values are nullable integers from -10 to 10, no booleans. These are synthetic examples, not a real data import.
- views: 1–60 observation selectors like {"id":"keep-order","fixture":"Main","stage":1,"metric":"order","target":"old"}. Target old/candidate is hard; soft contributes only to tie-break. Require ≥1 hard view. IDs use ASCII letter followed by up to 31 ASCII letters/digits/_/-.

Each POLICY has exactly five fields. Example:

    {"collector":"linked","merge":"delete","key":"identity","value":"identity","filter":"all"}

### Collector

| collector | real API | order evidence |
|---|---|---|
| strict | two-argument toMap | null (not guaranteed) |
| merge | three-argument toMap | null (not guaranteed) |
| linked | four-argument toMap, LinkedHashMap supplier | actual key encounter order |
| tree | four-argument toMap, natural TreeMap supplier | actual sorted key order |
| tree_null | four-argument toMap, TreeMap with nullsFirst natural comparator | actual sorted key order, null first |
| unmod_strict | two-argument toUnmodifiableMap | null (not guaranteed) |
| unmod_merge | three-argument toUnmodifiableMap | null (not guaranteed) |

Never treat canonical sorted binding pairs as iteration order. Unordered observation is deliberately null, even where a particular runtime might happen to iterate predictably. Default toMap makes no API guarantee of map implementation or modifiability; measured operation outcomes are labeled accordingly.

### Fixed merger

strict and unmod_strict require merge=none. Other collectors use:

- first, last: choose the existing or incoming value.
- sum, difference, min, max: fixed arithmetic operation on actual left existing and right incoming values. Bounded integers prevent overflow.
- delete: return null on collision, removing the mapping.
- equal_delete: return null when the two values are equal; else sum.
- throw: throw a fixed synthetic MergeFailure on a merger call only.
- null_function: supply a null merge-function reference (diagnostic invalid configuration, distinct from a function returning null). An empty filtered source can succeed with some overloads. No arbitrary callback code.

### Key/value mappers and upstream filter

key modes identity, lower (ASCII lowercase), null_empty (null→""), reject_null (fixed synthetic KeyFailure).

value modes identity, null_zero (null→0), zero_null (0→null), negate (preserve null), reject_null (fixed synthetic ValueFailure). A mapper may return null and the actual collector may subsequently reject it; distinguish mapper failure from accumulator rejection.

filter modes all, non_null_key, non_null_value, nonzero (raw value nonnull and nonzero). Filtering precedes mapping and uses **raw** data. No arbitrary expressions or external rows.

## What a receipt records

- status, ready, entries, order: stage outcome; ready means a successful final map and model/native agreement. Entries are sorted key/value pairs (null sorts first, then ASCII). Order exists only for the chosen ordered suppliers, which are actually observed. Empty list is a successful empty map, null is no final map.
- source and filters: actual sequential source acquisition indexes and predicate accept results; unvisited suffix rows are unobserved, not assumed filtered. keys and values: mapper calls, row index, input, result, and synthetic exception if any. Failure in key mapping can omit the value call. Null result is distinct from an exception.
- merges: actual merger call row context and mapped key (from the immediately preceding mapper; **not parameters of BinaryOperator**), actual left/existing and right/incoming values, result or synthetic error. No merge call on first insertion, and a successful null return removes the mapping.
- prefix: separate real Collector supplier/accumulator/finisher replay on a fresh fixture. Each reached row, including a filtered or exceptional row, has the observed accumulator bindings and supplied order after that row. The real direct stream.collect run is also executed. direct_matches_replay compares direct and replay source/filter/key/value/merge logs, final entries, order, error class and collector characteristics. This is not direct instrumentation of private stream internals. If the two disagree the product fails closed. Prefix after a failed accumulation is diagnostic, not a successfully returned partial map.
- error, phase, error_row: real error class, reported stage from replay (construction, supplier, key_mapper, value_mapper, merger, accumulator, finisher), and row index only when relevant. No exception-message comparison. A finisher error can occur after all source rows were acquired, without exporting a map.
- characteristics: actual public characteristics sorted; default collectors with IDENTITY_FINISH skip finisher on direct path, while explicit replay invokes its actual identity function. If construction fails no characteristics are visible.
- null_query: measured combined containsKey(null)/get(null) on successful final map, with error if either throws.
- mutation: measured put reserved synthetic key Z→99 and remove Z after capturing the actual result. Logs both exception classes and restoration of bindings and ordered iteration. Unmodifiable maps reject those writes; default toMap observed behavior is **not** an API guarantee. No mutation of user data, no persistent map or external resources.
- acquired_count, filtered_count, unreached_count, key_calls, value_calls, merge_calls, prefix_count, removed_count, reinsertion_count, entry_count, size, output_hex: bounded counts from the observations. Removed and reinserted count key occurrence changes in the observed prefix sequence. Output bytes exist only for ready final results. state is the full row, diagnostic native agreement or discrepancy.

Receipt includes old/candidate/selected traces and observations, explicit hard targets, changed views and evaluation count. The score minimizes changed site count (choice index other than 0), changed listed observations from candidate (including soft), then lexicographic choice index vector. Entire first feasible depth must be exhausted before success. Scope is finite input fixtures, candidate policies and views, not proof of a larger stream or arbitrary program.

Exit codes: 0 match/repair or verified check, 3 HOLD, 2 invalid input/I/O. Invalid final old reference gives hold_reference_invalid; known candidate error final maps are excluded from feasible solutions (intermediate failures can be explicitly preserved); no feasible vector hold_infeasible; cap before full proof hold_cap, default 10,000 evaluations. Native runtime incompatibility, direct/replay disagreement, or model/native mismatch causes hold_native with mismatch/proof diagnostic, no selected program/export. Check recomputes the complete receipt. New output paths only; I/O failure during writing is not a filesystem transaction.

## Important observed boundaries

- Two-argument toMap rejects duplicate keys even when their values match. Mapper invocation and null-value rejection can happen before duplicate detection. Merger variants receive actual existing and incoming values in sequential encounter order; difference and deletion are not claimed associative or parallel-safe.
- Linked insertion order can change after deletion and reinsertion even when final entries do not. Natural TreeMap rejects null key; an explicit nullsFirst comparator permits it. Neither null key nor empty string implies absence when present.
- A nullable key can enter the accumulator of the unmodifiable collector and fail at its finisher. If a merger returning null removes that key before finishing, the final map may succeed. The strict null restrictions apply to returned map and the tested actual call sequence, not a promise that every null is rejected at row entry.
- A null merger function is disallowed by documented contract, but in the pinned JVM ordinary toMap may construct a collector and succeed with empty accepted stream; on an accepted row it throws NPE. toUnmodifiableMap rejects it at construction. Report these measured invalid configurations, not a portable feature.
- Unmodifiable result insertion/removal probes throw UnsupportedOperationException; default mutable results accepted them on this runtime. Do not infer mutability for arbitrary JDK versions or beyond the tested method calls.

Only sequential ordered Stream collection, fixed 7 overload/supplier shapes, fixed keys, bounded arithmetic and fixed mappers. No parallel collectors/combiner scheduling, arbitrary callbacks, custom map implementation, changes to input collection while streaming, threads, arbitrary objects or external datasets, registry, safety decisions, performance or demand claims. No actual iteration ordering claimed for HashMap/default toMap/unmodifiable map.

## Verify

See VALIDATION.md and verification/*.json. Original and extracted tests run on the stated JDK. Test results are finite synthetic observations.

    sha256sum -c SHA256SUMS
    python3 -B tests/oracle.py
    python3 -B tests/matrix.py --shard 0
    python3 -B tests/matrix.py --shard 1
    python3 -B tests/matrix.py --shard 2
    python3 -B tests/matrix.py --shard 3
    python3 -B tests/matrix_merge.py
    python3 -B tests/release.py

Independent oracle uses an ordered binding list reducer and separate event/phase model; production uses a mapping and separate actual direct/replay JVM calls. Full vectors enumerated independently of production score/search.

Primary references: [Collectors Java SE 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Collectors.html), [Map.merge](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Map.html#merge(K,V,java.util.function.BiFunction)), [TreeMap](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/TreeMap.html), [LinkedHashMap](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/LinkedHashMap.html), [Oracle guide to unmodifiable collections](https://docs.oracle.com/en/java/javase/21/core/creating-immutable-lists-sets-and-maps.html). MIT; all inherited project notices retained.
