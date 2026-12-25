# Guardrails

The full gate is `mix ci` (it runs in the test env; the steps are the `ci` alias of `mix.exs`). No rule a tool holds is
repeated in `AGENTS.md`.

**CI on GitHub** (`.github/workflows/ci.yml`) calls the shared Mishka workflow (see `.claude/skills/mishka-ci/`) with
`credo`, `dialyzer` and `ex_dna` off, and `sobelow` is off there unless a caller turns it on. So those four run only in
`mix ci`, on your machine. On GitHub: `hex.audit`, the unused locks, `deps.audit`, compile, format and the tests.
`.github/workflows/hex-audit.yml` also runs `mix hex.audit` on every push, pull request and day.

One-time per clone: `git config core.hooksPath .githooks`.

| Step | Tool | Catches |
|---|---|---|
| Dangerous git | `.claude/hooks/block-dangerous-git.sh` | push, hard reset, clean, forced branch delete by an agent. It matches text: the rule is what holds |
| Not to be undone | `permissions` in `.claude/settings.json` | a forced push, a lost stash, a Hex release, an edit of a generated migration, a read of a `.env` file; a PR merge asks |
| Commit hook | `.githooks/pre-commit` | format and `credo --strict` on staged files |
| Push hook | `.githooks/pre-push` | says how far the branch is behind `master`, and that code changed with no test; it never stops a push |
| Audit | `mix hex.audit`, `mix deps.audit` | retired or vulnerable packages |
| Unused locks | `mix deps.unlock --check-unused` (GitHub only) | a lock no dependency needs |
| Compile | `mix compile --warnings-as-errors` | every warning |
| Format | `mix format --check-formatted` | style drift |
| Lint | `mix credo --strict` (with `ex_slop` and `jump_credo_checks`, `.credo.exs`) | bugs, smells, patterns written by habit |
| Security | `mix sobelow --config` (`.sobelow-conf`) | unsafe code and config |
| Types | `mix dialyzer` (exceptions in `.dialyzer_ignore.exs`, each with its reason) | wrong shapes |
| Copies | `mix ex_dna --max-clones 0` | copied code |
| Tests | `mix test` (on GitHub with `--warnings-as-errors`) | behaviour |
| Licenses | `reuse lint` (`.github/workflows/reuse.yml`, started by hand) | a file with no SPDX header or entry |

**What the first two rows do not hold.** Both match the text of a command, not what it does: a script, an
alias or `git -C <dir> push --force` passes, and an `Edit`
rule does not see a program that writes the file itself, nor a `Read` rule a `grep -r` or a script that prints it. They stop a slip. What must hold whoever runs
it needs branch protection on GitHub. A command that is refused goes to the owner, never to another
spelling. The settings count only in a session started at the root of this repo.

## Project checks

Rules no general tool knows become tests here. A `FRICTION.md` row seen twice becomes one.

| Check | Where | Catches |
|---|---|---|
| The files for agents are true | `test/mishka_cms_auth_github/agent_files_test.exs` | a hard rule taken out, renamed or renumbered; a page under `docs/` the index cannot reach, an ADR missing from the list or a heading, a number used twice, a link or path to nothing; `AGENTS.md` over 2,600 words, a page of `docs/principles/` over 600 or without its line; an event missing from the usage rules |
| The plugin keeps its contract | `test/mishka_cms_auth_github_test.exs` | not the `SignInProvider` behaviour, a changed id, strategy or setting key, a secret handed for a name it does not keep |
