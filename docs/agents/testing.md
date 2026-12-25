# Testing

`mix test` (the alias runs `test --no-start`): no database, no server, no CMS. The provider is a module, so its tests call
it.

| File | What it gives |
|---|---|
| `test/mishka_cms_auth_github_test.exs` | the contract: the behaviour, id, strategy, label, mark, the two keys, `secret/2` refusing other names |
| `test/mishka_cms_auth_github/agent_files_test.exs` | the files for agents are true |
| `test/support/endpoint.ex`, `repo.ex` | stand-ins the core compiles against; nothing starts them |

- The test env compiles `test/support` (`elixirc_paths` in `mix.exs`); `config/config.exs` names the two stand-ins.
- What needs a site, a setting or an account is not testable here. The sign-in flow is tested in the core
  (its `social_sign_in_test.exs`); a change there is tested there.
- `async: true` by default. No sleeps, retries or longer timeouts. How a test waits and is proved: the
  `mishka-code-design` skill, `references/testing.md`.
- A change of the contract lands with its test, red with the change taken out.
