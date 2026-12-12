# Offline quality roadmap

This fork keeps main aligned with upstream. Topic branches start at 41da098. Local checks cover a separate working copy. They do not describe the default branch. The integration target for reviewed changes is develop.

## 1. Preserve and review changes

- [x] Establish a common revision and separate integration and topic branches.
- [x] Verify a private snapshot of the local changes against their file digests.
- [ ] Review each proposed file and its provenance. Exclude credentials, local accounts, machine settings, private recordings, build artifacts and unreviewed content.
- [ ] Separate infrastructure, tests, documentation and data changes. Require a reproducible check and a rollback plan for each change.

## 2. Directed graph quality

- [x] Reconcile the list of instances with the independent offline audit.
- [ ] Distinguish configured edges, reachable nodes, observed arrivals and complete traversal evidence.
- [ ] Report disconnected components, one-way paths, parallel edges and incomplete observations separately. Keep alternate paths distinct from the original edges.
- [ ] Require an explicit result per direction and per physical access point before closing a case.

## 3. State and persistence

- [ ] Verify ordered permissions in isolation. Cover missing evidence, reversed pairs, different characters, retries and conflicting records.
- [ ] Repeat persistence checks after reconnecting and report any unavailable test environment explicitly.
- [ ] Keep setup actions separate from grants. Track the missing authoritative event producer independently.

## 4. Data provenance

- [ ] Review priority hubs first, then all eligible instances. Check identity, variant and terrain independently.
- [ ] Deduplicate observations by provenance and flag mismatched sources. Keep unknown coverage explicit.
- [ ] Use synthetic fixtures for validation. Separate file presence, runtime loading and observed behavior.

## 5. Automated checks and release review

- [x] Run the initial offline regression suite in an isolated build directory.
- [ ] Exercise graph invariants on synthetic fixtures. Report passed, failed, skipped and untested cases separately.
- [ ] Review each topic against upstream and verify the combined candidate. Prepare one consolidated acceptance run for its owner.
- [ ] Propose independently reviewable changes upstream only after the relevant checks and final review.

## Updating the plan

Each review records a revision, input scope, reproducible command, result, remaining uncertainty and next action. Reopen a check when its inputs change. Never count an unavailable check as a successful run.
