# Changelog

All notable changes to Mru Field. Versions follow [Semantic Versioning](https://semver.org).

## 0.4.0 (2026-11-29)

### Changed

- The decision rule: the `quorum` crate from mruspace/flight v0.9.0, the tag that flew in OPS-SAT run 4 on November 20, 2026. Its decision code is unchanged from v0.4.0; v0.9.0 adds only the `sensor` module, which Field does not use. `field version` prints `quorum 0.9.0`.

### Unchanged

- Every behavior, the configuration and the checkpoint identity. A 0.3.0 checkpoint resumes under 0.4.0.

## 0.3.0 (2026-11-16)

### Added

- The task network lock (docs/spec.md, section 11). `task_network = "deny"`, the default, sets a seccomp filter in each task process, the oracle included, before the task starts: `socket` fails with EACCES for every family but AF_UNIX, the old `socketcall` is refused on 32-bit ARM, and a system call from another architecture is refused. A build that sends to a network sends nothing, whatever its outputs. Enforced on Linux on x86_64, ARM64 and 32-bit ARM; elsewhere the summary says `task_network=deny(not-enforced-here)`. If the kernel refuses the filter, the task does not start and the error names the fix. `task_network = "allow"` turns it off. The `limits:` line of `summary.txt` shows it.
- `input_backlog = "newest"` for `tcp:`, `serial:` and `file:` sources: after the cycle's record, the supervisor reads every complete record already waiting, for at most one period, and keeps the newest. `source,backlog` and `source,caught-up skipped=N from=C` in `events.csv`, once each per backlog; `skipped=` in the checkpoint; an `input:` line in `summary.txt`. The default, `queue`, is the 0.2.0 behavior and adds nothing to the checkpoint identity.
- `field-demo-task --bug net@N` (right outputs, and 100 UDP datagrams per request to `FIELD_DEMO_NET`) and `--echo` (the output is the input), for the flood tests and bench.
- `tests/flood.rs` (5 tests), unit tests for the backlog, serial lines and the write deadline, and `scripts/flood.py`. Results in docs/results/2026-11-16-linux-aarch64.

### Fixed

- A TCP output or heartbeat write had no deadline: a peer that stopped reading held the supervisor, its heartbeat and its run caps, without end. Writes to a TCP peer now end at 5 seconds, like serial writes. An output write that runs out of time stops the run with `sink-error tcp: timeout`, exit 1 and the checkpoint kept; a heartbeat write counts as failed.
- A serial line with no newline grew the supervisor's memory without limit. A line over `record_max` is now cut as it arrives and the rest counted and dropped; the record and the logged length are as before.

### Unchanged

- The decision rule: the `quorum` crate from mruspace/flight v0.4.0, unchanged.
- A 0.2.0 checkpoint resumes under 0.3.0.
- Under user-mode emulation, which refuses seccomp filters, the scenario checks set `task_network = "allow"` (`FIELD_EMULATED=1`).

## 0.2.0 (2026-11-14)

### Added

- Staged updates (docs/spec.md, section 10). `candidate` names a new build of the task and `candidate_cycles` (default 1000) the clean cycles per trial. The new build comes in one slot at a time: slot 2 against two slots on the old build, then slot 1, where an output is delivered only if the slot left on the old build gave the same bytes, then slot 0. Until the last switch, one fault of a slot on the new build (an outvote, a lost reply, a failed known-answer test, a cycle with no agreement, a disagreement with the old build) rejects it and starts the old build again in every slot that had it. A lost old replica pauses the update until three replicas are alive. The checkpoint keeps the build of each slot, the trial and the candidate's hash, so a resume continues the trial; a changed or removed candidate puts every slot back on the old build. `candidate` events in `events.csv` and an `update:` line in `summary.txt`.
- `field-demo-task --bug KIND`: bad builds for the tests (`crash@N`, `hang@N`, `wrong@N`, `every@M`, `kat`).
- `tests/staged.rs` (6 tests), scenario checks 24 to 26, and `scripts/staged.sh`, which brings each bad build in all at once and by staged update. Results in docs/results/2026-11-14-darwin-arm64.

### Fixed

- `scripts/power-cut.sh` and scenario check 15: a cut on the cycles between the stuck fault and its retirement resumes with the stuck replica, which fails its start-up known-answer test and is retired as `startup`, not `strikes`. The checks now accept either, still exactly once. Seen on the macOS CI runner; the supervisor's behavior is unchanged.

### Unchanged

- The decision rule: the `quorum` crate from mruspace/flight v0.4.0, unchanged. Staged updates live in the supervisor.
- A 0.1.0 checkpoint resumes under 0.2.0 with no update under way.

## 0.1.0 (2026-10-21)

### Added

- The supervisor, `field`: one process on one Linux board that runs an operator's task as three replicas, acquires one input record per cycle from a configured source (`tick`, `file:`, `serial:`, `tcp:`, `cmd:`) and hands the same bytes to every replica with a shared state record, decides with the `quorum` crate from mruspace/flight v0.4.0 (unchanged, as a pinned git dependency) on a hash of each reply and then compares the agreeing replies byte for byte, delivers one output per cycle to a configured sink, and retires a replica that is outvoted three times in 200 cycles and fails its known-answer test, that disagrees in compare mode and fails the test, that fails the periodic test alone, or that does not answer in time. The task interface of docs/spec.md section 3: length-prefixed records over the task's standard input and output, a self-check flag, a known-answer flag, and a `cli` adapter that runs a program once per request.
- Checkpoint and resume: a checkpoint every N cycles and on every change of which replicas are alive, written atomically; a resume cuts the event log and a file sink back to the checkpoint's lengths and continues the counts and the cycle number; a checkpoint from another configuration is refused; a halted run keeps its checkpoint and, by default, idles with its heartbeat saying `halted` (`on_halt = exit` ends the process instead). Retired replicas can be restarted after a cool-down (`restart_retired`, off by default).
- `events.csv`, `summary.txt` every N cycles and at a stop, and an optional one-line heartbeat to a file, a serial port or a TCP stream.
- Limits the supervisor enforces: an address-space limit set in each task process before it starts (Linux), a CPU share by sleeping after each cycle, a reply deadline per cycle that covers the request too (a task that stopped reading cannot hang the supervisor on a full pipe), and a clean stop on SIGTERM within a fraction of a second from any wait.
- For tests and a self-contained pilot: a stored fault schedule (`kill`, `hang`, `stuck`, `corrupt`, `corrupt2`) that acts on the task's process or on its reply bytes, never inside the task; a test-only oracle; `policy = tmr` for matched fixed-TMR periods.
- `field check-task`: the determinism test of acceptance 2 (two instances, every request twice, byte-identical answers).
- `field-demo-task`: the flight demo's payload as a task under the interface, with its known-answer files; `tasks/pilot/faults.txt`, the OPS-SAT run 2 lifecycle schedule without the faults inside the task.
- Tests: 32 unit tests, 18 integration tests, 23 scenario checks ported from mruspace/flight where they apply to a supervisor with a black-box task, and the ten-power-cut check of acceptance 4. CI on Linux x86_64, Linux ARM64 and macOS, static musl builds for aarch64, armv7 and x86_64 with the checks run under emulation.
