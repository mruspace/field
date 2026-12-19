# Security

## Reporting a problem

Email [contact@mru.space](mailto:contact@mru.space) with "security" in the
subject. Please do not open a public issue for a security problem. We reply
by email.

## Scope

Mru Field runs on Linux on x86_64, ARM64 and 32-bit ARM, and on macOS. Its
decision rule is the `quorum` crate from mruspace/flight, the code that flew
four times on ESA's OPS-SAT PRETTY, from October 18 to November 20, 2026. An
operator qualifies Mru Field with its own hardware before it controls
anything that can cause harm.

In scope:

- A way to make the supervisor deliver an output that the replicas did not
  agree on in the current mode (two in vote or compare, two computations in
  self-check).
- A way to make the supervisor hang, stop answering SIGTERM, or write a
  checkpoint it cannot resume from.
- A way for a task process to escape the limits the supervisor sets on it,
  or to outlive the supervisor.
- A resume that repeats an event in the log or forgets a retired replica.
- A way for a new build to stay in a slot after its first fault during a
  staged update.

Out of scope: faults inside the operator's task that keep its output
deterministic and wrong on every replica alike. The supervisor compares
replicas; it does not know the right answer beyond the known-answer test.

## Supported versions

Only the latest release gets fixes.
