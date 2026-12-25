# Settings: what a site sets

Read this before you add or change a setting. The keys are listed for who builds on the package in
[usage-rules/settings.md](../../usage-rules/settings.md).

| Key | Type | Says |
|---|---|---|
| `auth.providers.github.client_id` | `:string` | the client ID of the site's OAuth app |
| `auth.providers.github.client_secret` | `:secret` | its client secret |

- They are made by `key/3,4` in `settings/0`: per site, in the Security tab, under `auth.providers.github.`.
- The switch `auth.providers.github.enabled` is the core's. The button shows only with the switch on and `ready?/1` true: both
  keys set for that site.
- On the master site only a master switches a provider and sets its keys (the core holds it).
- A value is read for one site alone: `own/2` for the client ID, `secret?/2` and `MishkaCmsCore.Settings.secret/2` for the
  secret. An empty value counts as none.
- A label and a description are `gettext_noop/1`.
- A key that was released keeps its name: a site's stored value is found by it.
- A new key is added to `test/mishka_cms_auth_github_test.exs`, `usage-rules/settings.md` and `README.md` in the same commit.

How a secret is kept: [outside-calls.md](outside-calls.md).
