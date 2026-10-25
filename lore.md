# Codebase history

fieldy-client grew from a README-only repository to a 17-file stdlib client and its supporting scaffold in one visible day: **2026-09-12**. The history contains 19 commits, including two merges, through `74d72dad16905a910ecf3900929d3b564f8f99fd`; it does not support a multi-year evolution story.

## 2026-09-12 — Scaffold and API facts

The initial commit, `5243fab`, established the README. Commit `d0a0a17` added standing rules, a single check entry point, and evidence ledgers before the client implementation.

Early work corrected assumptions rather than inventing abstractions:

- `57d8e12` corrected the blanket network restriction and resolved authentication, spec discovery, and summary placement.
- `35cffa2` synchronized the standing rules with those findings.
- `d53e60b` settled resource naming: public v2 exposes `conversations`, not the design's proposed `memories` resource.
- `fb7e937` separated durable instructions from their rationale.

Repository-root sources `docs/open-questions.md` and `docs/decisions.md` corroborate this sequence. Decisions D1–D4 explain the narrow scope, fresh-context review, offline CI because it has no key, and the distinction between issue-owned scope and spec-owned API facts. The catalog generator consequently extracts OpenAPI from embedded `scalarConfig` in the published documentation rather than assuming a standalone spec URL.

## 2026-09-12 — Review-driven hardening

The scaffold went through review before shipping product code. Commits `32c99ff`, `46cb2d8`, and `4bd630a` addressed review findings, including false positives in the committed-key scanner.

Commit `021517b` removed a speculative dependency-metadata check. Subsequent corrections (`52b078b`, `8a5b738`) tightened decision records and claims before the scaffold merge, `e5ebb2f`.

The dependency rule itself was not abandoned: `a063341` introduced the real `pyproject.toml` and restored enforcement against actual metadata, failing closed when parsing fails. This was a tooling correction, **not a deprecated or removed product feature**.

The longest-standing controls date from this scaffold: one runtime module, no third-party runtime dependencies, offline fixture tests, and a separate acceptance ledger. They were refined during review rather than replaced by a framework. Their current source paths are `AGENTS.md`, `scripts/check.py`, `.github/workflows/checks.yml`, and `docs/acceptance.md`.

## 2026-09-12 — Implementation and precise request fixes

Commit `4e73f30` introduced the stdlib client, 26-operation catalog, summary projection, CLI, tests, smoke script, and catalog tooling. These are the oldest implemented product capabilities in the visible history; none predates this implementation commit.

The final revisions were focused:

| Commit | Change |
| --- | --- |
| `7b99e7a` | Fixed the key scan's handling of `smoke.py` and required both summary time-window flags in the CLI. |
| `88819c9` | Added HTTP-date `Retry-After` support alongside delta-seconds and corrected the documented key placeholder. |
| `6151961` | Preserved fractional HTTP-date waits instead of truncating them, wrapped direct `TimeoutError` in `FieldyError`, and centralized auth headers on the client method. |
| `74d72da` | Merged the implementation. |

The retry boundary remained one retry on HTTP 429; these fixes did not introduce a general retry policy. Summaries remained a projection of the first conversation-list response, not server-side generation or automatic pagination.

Decision D5 in `docs/decisions.md` explicitly accepts catalog bulk inside the one-module design rather than splitting the package to satisfy an approximate line target. No major rewrite or shipped-feature removal appears in this history.

## Reading the evidence

This account uses the full local `origin/main` history through the snapshot commit, not inferred release milestones. `docs/acceptance.md` still marks authenticated live behavior as unproven: offline tests are not live acceptance.

For context, read [Background](background); for measured growth and attribution caveats, see [By the numbers](by-the-numbers). The [Overview](overview) describes what ships now.
