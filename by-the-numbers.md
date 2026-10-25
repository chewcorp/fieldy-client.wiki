# By the numbers

Data collected on 2026-10-25 for commit `74d72dad16905a910ecf3900929d3b564f8f99fd` (`main`): this is a small, single-module Python client with more supporting checks and tests than runtime code.

## Size

The snapshot contains **17 tracked files**: four non-test Python files, one Python test file, seven Markdown documents, two JSON fixtures, and three configuration files. Generated wiki pages, untracked files, `.env`, and `.git` are excluded.

| Python file | Physical lines | Nonblank lines |
| --- | ---: | ---: |
| `fieldy_client.py` | 242 | 211 |
| `smoke.py` | 41 | 33 |
| `scripts/check.py` | 203 | 175 |
| `tools/refresh_ops.py` | 120 | 101 |
| `tests/test_client.py` | 254 | 204 |
| **Total** | **860** | **724** |

Physical lines include comments and blanks; nonblank lines still include comments.

```mermaid
xychart-beta horizontal
    title "Python physical lines, including comments and blanks"
    x-axis ["Client + smoke", "Tooling", "Tests"]
    y-axis "Lines" 0 --> 350
    bar [283, 323, 254]
```

| Directory | Python files | Mean physical lines/file |
| --- | ---: | ---: |
| Repository root | 2 | 141.5 |
| `scripts/` | 1 | 203 |
| `tests/` | 1 | 254 |
| `tools/` | 1 | 120 |

There are 15 pytest tests and two recorded fixtures. Test/client physical-line ratio is **254/242 = 1.05**; test/all-non-test-Python ratio is **254/606 = 0.42**. Neither is coverage. Runtime dependencies: **zero**; the sole development dependency is pytest, installed unpinned in CI.

## Activity

The full visible history has **19 commits**, including **two merges**, all dated **2026-09-12** (ISO week **2026-W37**).

| Month in the snapshot window | Commits |
| --- | ---: |
| August 2026 | 0 |
| September 2026 | 19 |
| October 2026, through collection | 0 |

The eight highest-churn paths in the 90-day window beginning **2026-07-27** follow. Churn means added plus deleted lines in non-merge commits, not current size or defect frequency.

| Repository-root path | Churn |
| --- | ---: |
| `AGENTS.md` | 385 |
| `scripts/check.py` | 297 |
| `fieldy_client.py` | 264 |
| `tests/test_client.py` | 254 |
| `docs/decisions.md` | 198 |
| `docs/open-questions.md` | 175 |
| `tools/refresh_ops.py` | 120 |
| `docs/acceptance.md` | 60 |

See [Codebase history](lore) for the sequence behind this concentrated activity.

## Bot-attributed commits

Using **broader agent-or-bot attribution**, **16/19 commits (84.21%)** carry an explicit signal: five have a direct agent author and eleven have agent co-authorship trailers. Three have neither signal.

Method: match author `Cursor Agent` or `[bot]`, or a `Co-authored-by` trailer identifying Claude, copilot, factory-droid, or `[bot]`. This is not a literal `[bot]`-only count. It is a lower bound on explicitly attributed agent involvement, not a measure of generated code or individual productivity.

## Complexity

- `fieldy_client.py` exposes four non-underscore top-level definitions: `FieldyError`, `ops`, `FieldyClient`, and `main`; four private top-level helpers support them.
- `OPS` contains **26 operations**.
- First-party import edges are `tests/test_client.py → fieldy_client` and `smoke.py → fieldy_client`. The longest direct module chain is **one edge**, with no package layers.
- The five tracked Python files contain **zero** `TODO`, `FIXME`, or `HACK` markers.
- No static typing, coverage, or complexity analyzer is configured. AST counts and import depth are structural proxies, not measured cyclomatic complexity.

### Reproducing the snapshot

From the repository root, use `git ls-files` at the stated revision for the inventory; count physical and nonblank lines in tracked Python files, and inspect definitions/imports with Python's `ast` module. Use `git log origin/main --format=full` for dates and attribution trailers; use `git log origin/main --no-merges --since=2026-07-27 --until=2026-10-25 --numstat` for churn. Pin `origin/main` to the stated commit when comparing results; later wiki additions change the inventory.

See [Architecture](overview--architecture) and [Tooling](how-to-contribute--tooling) for the implementation and enforcement boundaries.
