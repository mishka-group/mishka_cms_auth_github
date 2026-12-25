# Settings

Each is per site, on the Security tab, in the "Sign-in methods" table.

| Key | Type | Default | What it changes |
|---|---|---|---|
| `auth.providers.github.enabled` | boolean (the core's) | `false` | offers GitHub on the site |
| `auth.providers.github.client_id` | string | empty | the client ID of the site's OAuth app |
| `auth.providers.github.client_secret` | secret | empty | its client secret, stored sealed and never shown again |

The OAuth app is made in GitHub (Settings, Developer settings, **OAuth Apps**), with the redirect address `<site address>/api/auth/user/provider/callback`.
