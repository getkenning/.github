# Contributing to Kenning

Thank you for helping. This guide applies to every repository in the
getkenning organization; a repository with its own `CONTRIBUTING.md` adds
the setup and checks for that repository.

## Before you start

For anything bigger than a small fix, open an issue first, so we can agree
on the approach before you spend time on it.

A flaw that could cost someone their funds (a lookalike that gets through,
a way around a warning, an unsigned update) is not an issue: report it
[privately](SECURITY.md).

## Commits

Subjects follow [Conventional Commits](https://www.conventionalcommits.org/):
`type(scope): what changed`, lowercase after the colon.

- Types: `feat`, `fix`, `perf`, `refactor`, `style`, `docs`, `test`,
  `build`, `ci`, `chore`, `revert`.
- The scope is the part touched, when there is one: `engine`, `cli`,
  `desktop`, `rules`, `corpus`, `evm`, `landing`, …

## The rules that keep Kenning trustworthy

- The recognition engine never talks to the network.
- Nothing read from the clipboard is stored, except valid addresses.
- A warning never acts on its own and never takes a stray key as consent.
- Never put a real recovery phrase, a private key or a private person's
  address in code, tests, fixtures or issues. Public labels need a source
  a reviewer can open.

Everyone taking part is expected to follow the
[Code of Conduct](CODE_OF_CONDUCT.md).
