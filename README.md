# KAWIRA — Private Business Operations Platform

> One system. Every business.
>
> **Application identity:** KAWIRA (provisional identity approved 2026-12-23). This naming record does not change repository identifiers, package identifiers, architecture, database choices, or Android build configuration.

An Android-first, offline-first small-business operations application. The first-wave industry modules are sari-sari retail and karinderya food service; future profiles include water refilling, laundry, parking, and bigasan. The approved architecture is a shared business core with separately governed industry-specific modules.

## Authoritative project files

- [`PRODUCT.md`](PRODUCT.md) — single source of truth for product scope, requirements, business policies, invariants, M0 decisions, release gates and status.
- [`AGENTS.md`](AGENTS.md) — AI coding-agent boundaries and operating rules.
- [`SKILL.md`](SKILL.md) — repeatable engineering workflow.
- [`docs/decisions/`](docs/decisions/) — approved architecture decisions and rationale.
- [`docs/research/M0_DESK_RESEARCH_REGISTER.md`](docs/research/M0_DESK_RESEARCH_REGISTER.md) — public evidence, official sources, scope and limitations.
- [`docs/research/M0_SYNTHETIC_WORKED_SCENARIOS.md`](docs/research/M0_SYNTHETIC_WORKED_SCENARIOS.md) — fictional numerical test vectors; not actual business data.

## Current status

**M0 is decision-complete. M1 is authorized to begin with a technical spike and domain foundation.** Product-policy defaults are approved; physical-device, cryptographic, backup/restore, performance and usability verification remain mandatory M1/pilot gates. No application source code is included in the uploaded planning package.

## Approved M0 policy baseline

- Moving weighted-average cost for interchangeable inventory in the initial releases; count variances, landed costs, transformations, returns and unknown-cost handling have explicit rules.
- Tracked negative stock is blocked.
- Posted transactions are append-only; corrections use linked reversals/returns/adjustments.
- Customer credit is optional and configurable; overpayments are unapplied customer credit.
- Karinderya supports batch-prepared and made-to-order modes, explicit substitutions and end-of-day dispositions; no double deduction.
- Food-service reporting labels ingredient contribution, not complete gross/net profit, while labor/overhead is not allocated.
- Android native stack: Kotlin, Jetpack Compose, Room/SQLite with SQLCipher Community Edition (required BSD-style notices), Android Keystore, CameraX and bundled ML Kit barcode scanning.
- No tax-invoice or statutory-compliance claim in MVP.
- Business Memory & Intelligence remains integrated, local-first, business-scoped and unable to mutate authoritative ledgers.

## M0 decision status

**M0 policy review is closed and decision-complete.** All M0 product-policy defaults and architecture boundaries are approved or explicitly deferred as non-blocking. M1 still must prove the Room/SQLCipher adapter, cryptographic/key recovery design, backups, device compatibility, performance, accessibility and usability before real business data or pilot release. Those are verification gates, not outstanding policy decisions.

## Philippine tax boundary

The MVP is an internal operations record tool, not a BIR invoice or EIS system. RMC 123-2026 extends the electronic-invoice deadline only for the RR 11-2025 covered group to 30 April 2027 (subject transactions from 1 May 2027); covered taxpayers must continue registered/BIR-authorized invoices during the extension, and pilot taxpayers already under RR 8-2022 remain subject to their obligations. Do not infer a blanket exemption for small businesses. Recheck taxpayer applicability and current BIR rules before release.

## Evidence and privacy boundary

M0 used public research, official/institutional materials, technical documentation and clearly synthetic scenarios. It did not use private transactions, customer or employee records, invoices, cashbooks, stock counts, or direct observations from the owner's businesses or any unrelated business. Do not access third-party confidential records without the data owner's authorization and an appropriate lawful basis.

## Next milestone

Start M1 with: (1) repository bootstrap and dependency/license review; (2) Room + SQLCipher + Android Keystore technical spike; (3) API 28/API 36 device compatibility harness; (4) deterministic money, stock, weighted-average, credit and cash-ledger domain tests. Do not build broad UI until these foundations pass.

## Framework relationship

Governed by the **AI-Native Engineering Operating Model**. That operating model governs discovery, specification, architecture, bounded AI implementation, verification, review, release and continuous improvement. The application does not require an AI runtime or internet connection for its core business operations.
