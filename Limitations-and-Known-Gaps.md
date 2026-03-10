Language: English | [Português (Brasil)](Limitations-and-Known-Gaps.pt-BR)

# Limitations and Known Gaps

DbSqlLikeMem is designed to make SQL-heavy tests practical and repeatable. It does not aim to replace a production database engine in every behavior detail.

## Core expectations

- SQL support is incremental and dialect-aware.
- Unsupported constructs should fail clearly instead of being silently accepted.
- Provider behavior may differ by simulated version family.
- Exact engine internals, deployment settings, and optimizer behavior stay outside the scope of a mock harness.

## Areas that deserve extra verification

- Advanced database-specific SQL beyond the documented compatibility subset
- Exact query-plan and benchmark work
- Engine-specific administration or deployment features
- Final release validation for critical business flows

## How to work safely

- Start with the provider page that matches your application.
- Use [Providers and Compatibility](Providers-and-Compatibility) and the repository compatibility matrix before relying on dialect-specific syntax.
- Keep a small set of real-provider integration tests for release confidence.

## Related pages

- [Providers and Compatibility](Providers-and-Compatibility)
- [Diagnostics and Execution Plans](Diagnostics-and-Execution-Plans)
- [Maintainer Resources](Maintainer-Resources)