# Mishka CMS Auth GitHub: handbook index

Short pages for people and agents. A page that is not reachable from here fails
`test/mishka_cms_auth_github/agent_files_test.exs`.

## The rules

| Page | Holds |
|---|---|
| [../AGENTS.md](../AGENTS.md) | the agent rules |
| [the `mishka-code-design` skill](../.claude/skills/mishka-code-design/SKILL.md) | how Mishka code is written |
| [the `verify` skill](../.claude/skills/verify/SKILL.md) | see a change working as a person would |
| [STRUCTURE.md](STRUCTURE.md) | all our repos and what each is for, and the tree of this one |
| [REVIEW.md](REVIEW.md) | what matters in a review here |
| [contracts.md](contracts.md) | fixed shapes: landing, report, commit, PR, issue, handoff |
| [guardrails.md](guardrails.md) | every check, what runs it and what it catches |
| [../dependency-rules.md](../dependency-rules.md) | links to the usage rules of the dependencies, made by a tool |
| [../usage-rules.md](../usage-rules.md) | for who builds on Mishka CMS Auth GitHub |
| [../GLOSSARY.md](../GLOSSARY.md) | the words this project uses |
| [../FRICTION.md](../FRICTION.md) | the guesses log |
| [../TODO.md](../TODO.md) | known gaps |
| [../SECURITY.md](../SECURITY.md) | how to report a security problem |
| [../README.md](../README.md) | what a person gets |

## Principles

[principles/README.md](principles/README.md): how we write Elixir in any project, one topic a page: simplicity, libraries, style, data,
errors, processes, telemetry, testing and performance.

## Guides

| Guide | About |
|---|---|
| [agents/working.md](agents/working.md) | clones, tests, browser checks, code to copy, known gaps |
| [agents/words.md](agents/words.md) | words a person reads |
| [agents/extension-wiring.md](agents/extension-wiring.md) | the plugin, how it starts, the host |
| [agents/events-and-plugins.md](agents/events-and-plugins.md) | firing and hearing events |
| [agents/settings.md](agents/settings.md) | the settings of a site |
| [agents/outside-calls.md](agents/outside-calls.md) | the keys, and what goes to GitHub |
| [agents/testing.md](agents/testing.md) | how this repo is tested |
| [agents/domain.md](agents/domain.md) | glossary and decisions, how to use them |
| [agents/issue-tracker.md](agents/issue-tracker.md) | GitHub issues |
| [agents/triage-labels.md](agents/triage-labels.md) | labels |

## Decisions, guides, history

- [adr/README.md](adr/README.md): the decisions; the template is [adr/adr-template.md](adr/adr-template.md).
- [artifacts/README.md](artifacts/README.md): illustrated guides; none yet.
- [handoffs/README.md](handoffs/README.md): how a handoff is written; none yet.
