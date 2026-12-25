# Reviewing a change to Mishka CMS Auth GitHub

For a person or an agent who reviews. The rules a change follows are in [AGENTS.md](../AGENTS.md).

## Important

Report these first, and hold the change for them:

- **A person signs in who should not**: an email GitHub did not verify is accepted, a master is made, or a site offers the
  button with the switch off or a key missing.
- **One site uses another's keys**: a value read without its site, or with the site taken from what a browser sent.
- **A visitor learns what is not theirs**: a different answer, error or timing for something the site knows.
- **A secret or personal data is written down**: the client secret, a token or a person's email in a
  log, error, telemetry or job argument, or in the state or a message of a process, which a crash logs whole.
- **A protection is lost**: the state check or PKCE, a scope wider than the sign-in needs, or a token of GitHub kept.
- **A released setting key or the id changes**, so sites lose their keys or identities.
- **A plugin that fails and is taken for a yes**.

## How

- Look twice at: a change of `oauth/0`, `secret/2` or `ready?/1`, and a new or renamed setting key.
- Each finding names the file and line, the input that breaks it, and what a person then sees; a rule of
  `AGENTS.md` or of the `mishka-code-design` skill is named by its number or heading.
- Skip: copied skills in `.claude/skills/`.

- A claim names its file and line, and says what goes wrong for whom. One you could not confirm is a question.
- Leave out what `mix ci` checks, `mix.lock` and `dependency-rules.md`.
- At most five remarks on style, after everything else.
- Nothing important found is a good review: say what you checked.
