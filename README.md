# atto-infra.github.io

Public platform documentation for [Atto Infra](https://github.com/atto-infra). Initial design; capabilities are planned, not verified.

## Mission and deliverables

Publish the platform mission, public architecture, self-hosting goals, service catalog and verified release information. Do not disclose private source, internal endpoints, credentials or unapproved implementation details.

## Architecture principles

Build integrated self-hostable infrastructure using reusable [Atto Open Infra](https://github.com/atto-open-infra) components. Public engines must never depend on private systems. Favor actor-native durable execution, explicit ownership, bounded resources, pluggable storage and fault-aware coordination. No mandatory proprietary hosted control plane.

## Evidence and security

Distinguish planned, implemented and qualified capabilities. Publish reproducible evidence where authorized; never report skipped or unexecuted checks as passing. Protect tenant data, secrets and private source. Validate examples and commands before publishing. Do not claim production readiness without evidence.

## Language policy

Most executable infrastructure will initially be written in Rust. Progressively adopt Atto as compiler and runtime support mature. Atto guests must be full AOT and zero-GC capable with deterministic reclamation and single/multithread parity where applicable. **Python is blacklisted:** no Python source, scripts, tests, benchmarks, notebooks, generators, build tooling, CI automation or runtime/package dependencies. Use Rust, Atto, shell or declarative tooling. Markdown, HTML and CSS are permitted for documentation.

## Roadmap

1. Establish scope, requirements and deliverables.
2. Document and qualify initial Rust implementations as available.
3. Expand reproducible deployment and correctness evidence.
4. Add Atto-native tooling and maintain versioned documentation.

## Contributing

Use pull requests and identify AI model/flavor in commits and PR metadata. Preserve access boundaries and require review before merging. Build instructions will follow implementation.
