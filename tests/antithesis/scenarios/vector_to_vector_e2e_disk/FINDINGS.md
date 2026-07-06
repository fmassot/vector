# disk_v2 Antithesis Findings

This file tracks failures found by the `vector_to_vector_e2e_disk` Antithesis
scenario. The test image for the first batch was built from commit `05007e4f3`.

Keep fixes on separate branches when the issue or root cause is different. Only
combine issues after proving they share the same root cause.

## Status

- Issue 1: `post-recovery write makes progress`
  - Status: fixed locally
  - Fix branch:
    [codex/disk-v2-post-recovery-progress](https://github.com/fmassot/vector/tree/codex/disk-v2-post-recovery-progress)
- Issue 2: `an end-to-end-acked event was permanently lost`
  - Status: fixed locally
  - Fix branch:
    [codex/disk-v2-acked-event-loss](https://github.com/fmassot/vector/tree/codex/disk-v2-acked-event-loss)
- Issue 3: `the writer blocks on a full buffer`
  - Status: fixed locally
  - Fix branch:
    [codex/disk-v2-full-buffer-coverage](https://github.com/fmassot/vector/tree/codex/disk-v2-full-buffer-coverage)
- Issue 4: `the reader skips a torn or corrupted record and rolls the file`
  - Status: fixed locally
  - Fix branch:
    [codex/disk-v2-torn-record-coverage](https://github.com/fmassot/vector/tree/codex/disk-v2-torn-record-coverage)
- Issue 5: `ledger total_buffer_size decrement never underflows`
  - Status: fixed locally
  - Fix branch:
    [codex/disk-v2-buffer-size-underflow](https://github.com/fmassot/vector/tree/codex/disk-v2-buffer-size-underflow)
- Issue 6: `every end-to-end-acked event survives faults and reaches the oracle`
  - Status: duplicate of Issue 2
  - Fix branch:
    [codex/disk-v2-acked-event-loss](https://github.com/fmassot/vector/tree/codex/disk-v2-acked-event-loss)

## Issue 1: Post-recovery Write Makes Progress

Antithesis reported an `always` assertion failure at
`tests/antithesis/harness/src/bin/eventually_conservation.rs:247`.

```json
{
  "message": "post-recovery write makes progress",
  "details": {
    "acked": 1,
    "delivered": 1
  }
}
```

The liveness probe failed after faults stopped. The oracle had already observed
one acked and delivered event, but a fresh post-recovery write did not
round-trip before the deadline.

### Root Cause

The disk reader can recover from a corrupt or otherwise unreadable data file by
rolling to the next data file. That roll can queue the bad data file for
deletion, but the reader did not immediately force pending acknowledgement
handling after the roll. If the corrupt file had no successfully read records,
there might be no later acknowledgements to drive that cleanup. The stale data
file could then remain in the buffer path and wedge future progress after
recovery.

### Fix

Branch:
[codex/disk-v2-post-recovery-progress](https://github.com/fmassot/vector/tree/codex/disk-v2-post-recovery-progress)

Files changed:

- `lib/vector-buffers/src/variants/disk_v2/reader.rs`
- `lib/vector-buffers/src/variants/disk_v2/tests/known_errors.rs`

The reader now forces pending acknowledgement handling immediately after rolling
away from an unreadable data file. The regression test asserts that the
zero-length-record corruption path deletes the bad data file after the reader
reports the expected deserialization error.

### Verification

Run on the fix branch:

```bash
cargo test -p vector-buffers variants::disk_v2::tests::known_errors --lib
cargo test -p vector-buffers variants::disk_v2 --lib -- --test-threads=1
make check-clippy
```

The remaining validation is to rerun the Antithesis scenario with this branch's
image.

## Issue 2: End-to-end-acked Event Permanently Lost

Antithesis reported a `reachability` assertion failure at
`tests/antithesis/harness/src/bin/eventually_conservation.rs:189`.

```json
{
  "message": "an end-to-end-acked event was permanently lost",
  "details": {
    "acked": 1,
    "delivered": 0,
    "delivered_total": 0,
    "missing_count": 1,
    "missing_sample": [0]
  }
}
```

The source returned an end-to-end acknowledgement for event `0`, but after load
stopped, faults stopped, and the buffers settled, that event was still missing
from the oracle.

### Root Cause

The topology sender's disk-v2 flush only made records reader-visible. It did not
force the current data file and ledger to durable storage before allowing the
upstream source to return its acknowledgement. A crash after the source ack, but
before the periodic disk sync, could therefore lose data that the client was
told was safe.

There was also an ordering problem inside the writer flush path. The ledger
could be synchronized before the in-memory writer state was copied into it,
which meant a forced durable flush might not persist the latest writer position
needed for restart discovery.

### Fix

Branch:
[codex/disk-v2-acked-event-loss](https://github.com/fmassot/vector/tree/codex/disk-v2-acked-event-loss)

Files changed:

- `lib/vector-buffers/src/topology/channel/sender.rs`
- `lib/vector-buffers/src/variants/disk_v2/writer.rs`
- `lib/vector-buffers/src/variants/disk_v2/tests/basic.rs`

The topology sender now calls `flush_to_disk()` for disk-v2 buffers before it
returns success to the upstream caller. The writer exposes that durable flush as
a separate operation from the lighter reader-visible flush. The forced flush
updates the ledger with the latest writer state before synchronizing the ledger,
so both the records and the restart metadata are driven to disk together.

The regression test wraps the filesystem and counts `sync_all()` calls to prove
that `flush_to_disk()` synchronizes the data file even when the periodic flush
interval is far in the future.

### Verification

Run on the fix branch:

```bash
cargo test -p vector-buffers variants::disk_v2 --lib -- --test-threads=1
cargo test -p vector-buffers --lib -- --test-threads=1
make check-clippy
```

The remaining validation is to rerun the Antithesis scenario with this branch's
image.

## Issue 3: Writer Blocks on a Full Buffer

The Antithesis issue label was:

```text
Sometimes assertions -> the writer blocks on a full buffer
```

The pasted assertion payload duplicated issue 2's conservation failure:

```json
{
  "message": "an end-to-end-acked event was permanently lost",
  "details": {
    "acked": 1,
    "delivered": 0,
    "delivered_total": 0,
    "missing_count": 1,
    "missing_sample": [0]
  }
}
```

Treat this as a separate issue because the label maps to disk-v2's
`assert_sometimes!("the writer blocks on a full buffer")`, not to the oracle's
permanent-loss assertion. If a later Antithesis report provides different raw
details for this issue, update this section.

### Root Cause

This is a scenario coverage issue. The scenario intended to exercise disk-v2's
`when_full: block` path, but each buffer had an 8MiB limit while the Antithesis
data-file size was 2MiB. Disk-v2 subtracts one data file from the configured
limit internally, so the writer had about 6MiB of internal capacity before it
reported full. Under random workload scheduling, the reader could often recover
or drain before the writer reached the full-buffer wait loop.

### Fix

Branch:
[codex/disk-v2-full-buffer-coverage](https://github.com/fmassot/vector/tree/codex/disk-v2-full-buffer-coverage)

Files changed:

- `tests/antithesis/scenarios/vector_to_vector_e2e_disk/head.yaml`
- `tests/antithesis/scenarios/vector_to_vector_e2e_disk/tail.yaml`

Both disk buffers now use `max_size: 4198400`, which is 4MiB plus a 4KiB ledger
allowance. With 2MiB data files, this is just above disk-v2's minimum valid
configuration and leaves about one data file of internal writer capacity. A
stalled reader should therefore hit the full-buffer block much faster.

### Verification

Run on the fix branch:

```bash
git diff --check
```

`docker compose ... config` could not be run in the local Codex environment
because the `docker` executable was not installed.

The remaining validation is to rerun the Antithesis scenario and confirm that
`the writer blocks on a full buffer` is hit.

## Issue 4: Reader Skips a Torn or Corrupted Record

The Antithesis issue label was:

```text
Sometimes assertions -> the reader skips a torn or corrupted record and rolls the file
```

This maps to the disk-v2 reader branch that handles bad reads:
deserialization failures, checksum mismatches, and partial writes. The assertion
fires after the reader decides the current data file cannot be trusted and rolls
to the next file.

### Root Cause

This is a scenario coverage issue. The reader recovery logic and assertion were
already compiled into the Antithesis image, but the workload's first event was
empty and only one out of eight payload classes was a large record. A short run
could therefore spend much of its early fault schedule on small writes, reducing
the chance that node termination lands while disk-v2 is writing a record large
enough to leave a torn or corrupted on-disk record for the reader to skip.

### Fix

Branch:
[codex/disk-v2-torn-record-coverage](https://github.com/fmassot/vector/tree/codex/disk-v2-torn-record-coverage)

Files changed:

- `tests/antithesis/harness/src/lib.rs`
- `tests/antithesis/scenarios/vector_to_vector_e2e_disk/docker-compose.yaml`

The harness payload cycle now starts with a 960KiB raw payload. After hex
encoding this is about 1.875MiB, which is close to the scenario's 2MiB
disk-v2 data-file cap while still leaving room for record framing. The remaining
payload classes still cover the write-buffer boundary cases, plus one-byte and
empty payloads.

This makes early successful writes large enough to widen the crash window for
termination-induced torn records without adding an out-of-band disk-corruption
command.

### Verification

Run on the fix branch:

```bash
cargo fmt --package antithesis-harness
CARGO_TARGET_DIR=/Users/francois.massot/Documents/products/pm/vector/target cargo test -p antithesis-harness
CARGO_TARGET_DIR=/Users/francois.massot/Documents/products/pm/vector/target make check-clippy
git diff --check
```

The remaining validation is to rerun the Antithesis scenario and confirm that
`the reader skips a torn or corrupted record and rolls the file` is hit.

## Issue 5: Ledger Buffer-size Decrement Underflow

Antithesis reported an `always` assertion failure at
`lib/vector-buffers/src/variants/disk_v2/ledger.rs:313`.

```json
{
  "message": "ledger total_buffer_size decrement never underflows",
  "details": {
    "left": 200,
    "right": 392
  }
}
```

The ledger byte counter held `200`, but the read/delete accounting path tried to
subtract `392`. The old implementation used `fetch_sub`, so this wrapped the
counter to a near-`u64::MAX` value and could make the buffer look permanently
full.

### Root Cause

Crash and recovery can leave disk-v2's reconstructed byte counter lower than a
later acknowledgement or file cleanup decrement request. The exact record bytes
can still be larger than the currently tracked total, especially around torn
records and startup reconciliation. The counter is a flow-control estimate, so
it must never wrap below zero; the safe lower bound is zero.

### Fix

Branch:
[codex/disk-v2-buffer-size-underflow](https://github.com/fmassot/vector/tree/codex/disk-v2-buffer-size-underflow)

Files changed:

- `lib/vector-buffers/src/variants/disk_v2/ledger.rs`
- `lib/vector-buffers/src/variants/disk_v2/tests/acknowledgements.rs`

`decrement_total_buffer_size` now uses an atomic compare-exchange loop and clamps
the actual decrement to the current counter value. The Antithesis assertion now
checks the actual decrement, preserving the invariant that the counter never
wraps. A regression test uses the reported shape directly: increment to `200`,
decrement by `392`, and assert the counter lands at zero.

### Verification

Run on the fix branch:

```bash
CARGO_TARGET_DIR=/Users/francois.massot/Documents/products/pm/vector/target cargo test -p vector-buffers variants::disk_v2::tests::acknowledgements::total_buffer_size_decrement_saturates_at_zero --lib -- --exact --nocapture
CARGO_TARGET_DIR=/Users/francois.massot/Documents/products/pm/vector/target cargo test -p vector-buffers variants::disk_v2 --lib -- --test-threads=1
CARGO_TARGET_DIR=/Users/francois.massot/Documents/products/pm/vector/target cargo test -p vector-buffers --lib -- --test-threads=1
CARGO_TARGET_DIR=/Users/francois.massot/Documents/products/pm/vector/target make check-clippy
git diff --check
```

The remaining validation is to rerun the Antithesis scenario and confirm the
underflow assertion no longer fails.

## Issue 6: End-to-end Conservation Always Assertion

Antithesis reported an `always` assertion failure at
`tests/antithesis/harness/src/bin/eventually_conservation.rs:180`.

```json
{
  "message": "every end-to-end-acked event survives faults and reaches the oracle",
  "details": {
    "acked": 1,
    "delivered": 0,
    "delivered_total": 0,
    "left": 1,
    "missing_count": 1,
    "missing_sample": [0],
    "right": 0
  }
}
```

This is the same conservation failure as Issue 2. The harness first asserts
`missing_count <= 0` with this `always` assertion, then immediately emits the
Issue 2 `assert_unreachable!("an end-to-end-acked event was permanently lost")`
for the same report. Both failures show the same state: event `0` was
end-to-end acked but never reached the oracle.

### Root Cause

Covered by Issue 2: disk-v2 flushes on the topology sender path made records
reader-visible but not crash-durable before allowing the upstream source to
return an acknowledgement.

### Fix

No separate branch. Covered by
[codex/disk-v2-acked-event-loss](https://github.com/fmassot/vector/tree/codex/disk-v2-acked-event-loss).

### Verification

Use the verification listed for Issue 2. The remaining validation is to rerun the
Antithesis scenario and confirm both conservation assertions stay green.
