# CLAUDE.md

Context for Claude Code working in this repository. Read this before making changes.

## What this project is

Intern Shipping Yard — Liandu's FlyRank internship repo, and the capstone for an
AI-assisted development track. Scope is still being defined; see [README.md](README.md).
Until the scope is locked, prefer asking over inventing product behaviour.

## Stack

- **TypeScript**, strict mode. No `any` without a comment explaining why.
- **Node.js LTS** (even-numbered release line). Pinned in `.nvmrc` once the app scaffold lands.
- **npm** for packages — commit `package-lock.json`, never delete it to resolve a conflict.
- **Vitest** for tests, colocated as `*.test.ts` next to the code under test.
- **ESLint + Prettier**. Prettier owns formatting; don't hand-format or argue with it.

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

- Named exports over default exports.
- Files are `kebab-case.ts`; types and components are `PascalCase`; everything else is `camelCase`.
- Colocate by feature, not by layer — `src/features/<feature>/` holds its own components,
  logic, and tests.
- Handle errors where you can act on them. Don't swallow them to make a type check pass.

### Tests

- New behaviour ships with a test. Bug fixes ship with a test that failed before the fix.
- Test observable behaviour through the public interface, not private internals.

## Working agreements for Claude

- **Verify before claiming.** Run the tests or the build and quote the output. Don't report
  something as working because it looks right.
- **Match the surrounding code.** Follow the idiom already in the file over a general best
  practice imported from elsewhere.
- **Don't widen scope.** Notice-and-mention beats fix-it-silently for anything outside the
  current task.
- **Ask when genuinely ambiguous**, especially about product behaviour — the scope above is
  not settled yet.
- **Never commit secrets.** `.env` is gitignored; `.env.example` is the tracked template.
