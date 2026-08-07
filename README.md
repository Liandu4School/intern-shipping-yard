# Intern Shipping Yard

> **Status:** early scaffold. The repo, toolchain, and conventions are in place; the
> application itself is not built yet.

<!-- TODO: replace this paragraph once the product scope is locked. -->
A capstone project for the AI-assisted development track. The working idea is a place
where intern-sized pieces of work get tracked from picked-up to shipped — but the scope
is still open, and this README will be rewritten as it firms up.

## Stack

| Layer | Choice |
|---|---|
| Language | TypeScript (strict mode) |
| Runtime | Node.js LTS |
| Package manager | npm |
| Testing | Vitest |
| Lint / format | ESLint + Prettier |
| AI assistant | Claude Code |

## Getting started

**Prerequisites:** Node.js LTS (even-numbered release line) and Git.

Right now the repo carries conventions, not code — so setup is just:

```bash
git clone https://github.com/liandus-droid/intern-shipping-yard.git
cd intern-shipping-yard
```

Then read [CLAUDE.md](CLAUDE.md) before your first change.

Once the app scaffold lands, `npm install` and `npm run dev` become the entry point and
this section will say so.

## Conventions

Project conventions live in [CLAUDE.md](CLAUDE.md), which is also the context file
Claude Code reads on every session. Two that matter from commit one:

- **Commits** follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/).
- **Branches** are `type/short-description`, matching the commit type.

## License

[MIT](LICENSE) © 2026 Liandu Mwamwetta
