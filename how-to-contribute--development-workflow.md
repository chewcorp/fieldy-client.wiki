# Development workflow

`AGENTS.md` defines the delivery loop: plan against acceptance criteria, implement on a branch, check, review independently, and record evidence. This page summarizes that loop without changing its rules.

## Plan and branch

1. Read CCP-629 and `docs/acceptance.md`. Report blockers or defective criteria before coding; never silently rewrite a criterion.
2. Read `docs/open-questions.md` before changing request or response shapes. Use the published spec for API facts, and disclose any unresolved dependency.
3. Branch from the work item's `gitBranchName`. Open a pull request; do not push to `main`.

The fixed deliverable and scaffold tables in `AGENTS.md` describe where changes belong. Before adding a file outside them, state which table it belongs in and why. Generated wiki documentation is scaffold documentation, not a new canonical policy file. Scope-changing implementation requires an owner decision first.

## Implement and check

Keep the seams described in [Patterns and conventions](how-to-contribute--patterns-and-conventions). With Python 3.12 and pytest installed, run `python scripts/check.py` from the repository root. Include the printed interpreter version with branch, commit, files touched, and compact check evidence. The [Testing](how-to-contribute--testing) page separates offline checks from live smoke testing.

## Review and acceptance

Use a fresh reviewer context that did not plan or implement the change. Supply the integration base, changed paths, declared scope, `AGENTS.md`, and check evidence, not debugging history or shortcut rationale. `CLAUDE.md` and `GEMINI.md` add harness invocation details only.

Cap review and remediation at three rounds. A recurring finding class requires structural escalation or a human decision rather than another local patch.

Update `docs/acceptance.md` criterion by criterion with pass, fail, or unproven and specific evidence. Record any owner waiver in its row. Human owners make merge, closure, and acceptance decisions. For the rationale behind this separation, see [Design decisions](background).
