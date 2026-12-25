# Extension wiring: how Mishka CMS Auth GitHub joins Mishka CMS

Read this before you change what the plugin gives the core, or how it starts.

| Part | Where | What it does |
|---|---|---|
| Start | `lib/mishka_cms_auth_github/application.ex` | a supervisor whose one child is `MishkaCmsAuthGitHub` |
| Plugin | `lib/mishka_cms_auth_github.ex` | `use MishkaCmsCore.Accounts.SignInProvider, id: "github", priority: 20`, which makes it a `mishka_installer` hook on `auth:providers` |
| Contract | the callbacks of `MishkaCmsCore.Accounts.SignInProvider` | `oauth/0`, `icon/0`, `settings/0`, `ready?/1`, `secret/2`; `use` gives `id/0` and `label/0` |

- **The core does the rest.** It draws the switch and the key fields on the Security tab, draws the button, serves
  `/api/auth/user/provider/github/request` and the callback every provider shares, and finds or makes the account.
- **A plugin that is stopped** in the installer takes the provider out of the list, and the core refuses it.
- **A new callback of the behaviour** is added in the core first and released, then here.
- **The host** lists the package in its `mix.exs` through `mishka_dep/2` and needs no config, route, migration or other line.
- **Alone**, this repo builds against the stand-ins `config/config.exs` names (`test/support/`), the same in every
  `mishka_cms_auth_*` package.

The other providers have the same two files: `mishka_cms_auth_github`, `_google`, `_slack` and `_discord`. A change to
what they share is asked of each.
