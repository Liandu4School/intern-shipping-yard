# Intern Shipping Yard

> **Status:** early scaffold. The repo, toolchain, and conventions are in place; the
> application itself is not built yet.

My repo for my FlyRank internship, and the capstone project for the AI-assisted
development track.

<!-- TODO: replace this line once the product scope is locked. -->
Scope is still being defined — this README will be rewritten as it firms up.

## Stack

| Layer | Choice |
|---|---|
| Language | Python 3.12 |
| Environment | venv (`.venv/`) |
| Packages | pip + `requirements.txt` |
| Testing | pytest |
| Lint / format | Ruff |
| AI assistant | Claude Code |

## Getting started

**Prerequisites:** Python 3.12 and Git.

Right now the repo carries conventions, not code — so setup is just:

```bash
git clone https://github.com/Liandu4School/intern-shipping-yard.git
cd intern-shipping-yard
python3.12 -m venv .venv && source .venv/bin/activate
```

Then read [CLAUDE.md](CLAUDE.md) before your first change.

Once the first code lands, `pip install -r requirements.txt` and `pytest` become the entry
point and this section will say so.

## Conventions

Project conventions live in [CLAUDE.md](CLAUDE.md), which is also the context file
Claude Code reads on every session. Two that matter from commit one:

- **Commits** follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/).
- **Branches** are `type/short-description`, matching the commit type.

## License

[MIT](LICENSE) © 2026 Liandu Mwamwetta
