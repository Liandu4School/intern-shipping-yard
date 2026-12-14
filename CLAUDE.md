# CLAUDE.md

Context for Claude Code working in this repository. Read this before making changes.

## What this project is

Intern Shipping Yard — Liandu's FlyRank internship repo, and the capstone for an
AI-assisted development track. Scope is still being defined; see [README.md](README.md).
Until the scope is locked, prefer asking over inventing product behaviour.

## Stack

- **Python 3.12**, in a virtual environment at `.venv/`. Never install into the system Python.
- **pip** for packages, pinned in `requirements.txt` once the first dependency lands.
- **pytest** for tests, in `tests/`, files named `test_*.py`.
- **Ruff** for linting and formatting. Ruff owns formatting; don't hand-format or argue with it.
- **Type hints** on every public function.

## Commands

```bash
python3.12 -m venv .venv && source .venv/bin/activate   # once per clone, then activate each session
pip install -r requirements.txt                          # once requirements.txt exists
ruff check . && ruff format --check .                    # lint and format check
pytest                                                   # tests
```

## Conventions

### Commits

Every commit follows [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/):

```
<type>(<optional scope>): <description>
```

Types in use: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `perf`, `build`, `ci`.

- Description is lowercase, imperative mood, no trailing period — "add user filter", not
  "Added user filter.".
- Breaking changes get a `!` before the colon and a `BREAKING CHANGE:` footer.
- One logical change per commit. If the description needs an "and", it's two commits.

### Branches

`type/short-description`, using the same type vocabulary as commits — `feat/idea-inbox`,
`fix/stale-session`. Work never lands directly on `main`.

### Code

- `snake_case` for modules, functions and variables; `PascalCase` for classes;
  `UPPER_SNAKE_CASE` for constants.
- Prefer the standard library. Ask before adding a dependency.
- Group code by feature, not by layer — each feature keeps its own logic and tests together.
- Handle errors where you can act on them. No bare `except:`, and don't swallow errors to
  make a check pass.

### Tests

- New behaviour ships with a test. Bug fixes ship with a test that failed before the fix.
- Test observable behaviour through the public interface, not private internals.

## Working agreements for Claude

- **Activate `.venv` first.** Run every command inside the virtual environment.
- **Verify before claiming.** Run the tests or the linter and quote the output. Don't report
  something as working because it looks right.
- **Match the surrounding code.** Follow the idiom already in the file over a general best
  practice imported from elsewhere.
- **Don't widen scope.** Notice-and-mention beats fix-it-silently for anything outside the
  current task.
- **Ask when genuinely ambiguous**, especially about product behaviour — the scope above is
  not settled yet.
- **Never commit secrets.** `.env` and `.venv/` are gitignored; `.env.example` is the tracked
  template.
