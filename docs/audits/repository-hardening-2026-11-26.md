# GalleyPack repository hardening

Reviewed public main `f829584070b098488b7538f30ed6e97c32c62c0e`
and the `v0.2.0` release. The pass covered managed state, transaction recovery,
artifact identity and resource budgets, optional tree operations, CLI and
package distribution, and CI verification.

- Export resolves destination aliases, reserves the selected state's metadata,
  record, history, writer lock, and journal paths, and uses atomic beneath-root
  publication at the chosen destination. Explicit replacement of a separate
  output still works.
- State reads enforce native byte limits. List pages account for filtered and
  malformed record reads. Existing filename-stem cursors keep their ordering
  and a damaged empty stem has a distinct continuation. Recovery preserves
  the journal-first, no-replace publication order and stable writer locks.
- Doctor checks state metadata and binds each event to the same record
  snapshot already read. Validation checks record and history before hashing
  an attachment. A single opened file supplies the digest and byte count.
  Whole-state checks reuse receipts by path and stop at 256 MiB.
- Review-tree writes use native confined paths. Manifest validation rejects
  unrepresentable path components before writing. Tree hashing removes
  redundant filesystem probes and fills a fixed-size receipt array.

The published Intel macOS Kujo 1.5.0 binary corresponds to the CI pin
`cc2d7dbb59a8dc05f00d629e100932f56f4062f6`. The full release gate passed
on that runtime and released 1.10.0, including managed export destinations,
filtered paging, six interrupted-writer recovery points, 24 competing writers
and 24 independent writers. Five sparse 64 MiB attachments confirmed that
whole-state validation stops before the fifth and individual validation
still accepts it. An archived launcher ran the README example and matched
the 1.10.0 interpreter validation output.

Five alternating 1,500-file runs on Intel macOS with released Kujo 1.5.0
produced identical tree receipts. Median hashing time moved from 965.035
to 617.699 ms. The released 1.10.0 runtime also returned the established
10,001-file tree digest in the capacity benchmark.

The state/selected ancestor trust model and the on-disk record, event, and
journal layouts remain documented in [Security](../security.md) and
[Recovery](../recovery.md). Verification used local fixtures.
