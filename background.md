# Design decisions

The repository favors a small client over a framework. `docs/decisions.md` records why, while `AGENTS.md` holds the standing rules; this wiki does not supersede either.

## Recorded decisions

All five entries in `docs/decisions.md` are dated 2026-09-12.

| Decision | Rationale and consequence |
| --- | --- |
| D1: Scaffold holds scope | The main risk is plausible feature growth beyond one stdlib module. Scaffold rules protect the deliverable rather than create a governance framework. |
| D2: Fresh, bounded review | Review comes from a context that did not implement the change. Remediation is capped at three rounds; repeated root causes need structural escalation. Acceptance remains separate. |
| D3: Offline CI | CI has no API key and will not receive one. Offline tests are a credential decision, not evidence that the host is generally unreachable. |
| D4: Spec owns API facts | The issue's proposed memory methods conflict with public v2's conversation resource. Record the divergence and use the published vocabulary. |
| D5: Generated catalog may dominate | Keep the generated operations in the module rather than split into a package merely to chase an approximate line-count target. |

## Sources of truth

CCP-629 owns scope, non-goals, and acceptance criteria. The published OpenAPI spec owns resource names, parameters, authentication, and response shapes. `docs/open-questions.md` records the evidence: conversation listings require a time window, summaries live on conversation objects, and locked items may have redacted summaries. Memory templates are templates, not a substitute conversation-record resource.

`docs/acceptance.md` makes the evidence boundary explicit. Offline behavior and unauthenticated 401 observations do not establish successful live authentication or summary retrieval. Criteria 1 and 3 remain unproven without a credentialed smoke run. See [Summaries](features--summaries).

## Key source files

| File | Purpose |
| --- | --- |
| `AGENTS.md` | Canonical policy and source precedence |
| `docs/decisions.md` | D1–D5 rationale |
| `docs/open-questions.md` | Spec observations and resource naming |
| `docs/acceptance.md` | Per-criterion evidence and live-call gaps |

For chronology rather than rationale, read [Lore](lore). For implementation rules, read [Patterns and conventions](how-to-contribute--patterns-and-conventions).
