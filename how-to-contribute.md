# Contributing

Contributions keep a single-module, standard-library client small. This guide is navigation, not a replacement for the canonical rules in `AGENTS.md` or the acceptance evidence in `docs/acceptance.md`.

## Pick up work

Read the current CCP-629 work item, mirrored as chewcorp/chewcorp-tracker#151, before planning. It owns scope, non-goals, and acceptance criteria. The published OpenAPI spec owns API facts; `docs/open-questions.md` records the evidence and any divergence from the issue.

Keep runtime changes in `fieldy_client.py`. The scope guard excludes runtime dependencies, package splits, async variants, model classes, caches, pagination iterators, and extra retry policies. If a proposed change needs one of these, stop and ask the human owner before implementation.

## Find the right guide

| Page | Use it for |
| --- | --- |
| [Development workflow](how-to-contribute--development-workflow) | Branching, bounded review, acceptance, human merge |
| [Testing](how-to-contribute--testing) | Offline checks, stubs, fixture evidence |
| [Debugging](how-to-contribute--debugging) | Local setup and request failures |
| [Patterns and conventions](how-to-contribute--patterns-and-conventions) | Shared implementation seams and scope |
| [Tooling](how-to-contribute--tooling) | Check script, CI, catalog refresh |
| [Security](security) | Credentials and response privacy |

## Definition of done

Follow `AGENTS.md`: provide the branch, commit, changed files, check results, and interpreter version; obtain fresh-context review when self-review would be material. Record each acceptance criterion as pass, fail, or unproven in `docs/acceptance.md`. Green offline tests do not establish live authentication or summary retrieval. Human owners decide merge, closure, and acceptance; agent approval does not.
