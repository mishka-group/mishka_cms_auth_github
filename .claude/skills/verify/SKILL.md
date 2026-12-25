---
name: verify
description: See a change to Mishka CMS Auth GitHub working as a visitor, a site admin or a master would, in a running CMS. Use it after a change to the plugin, its settings or its sign-in and before saying it works, or when someone asks to run, try, check or show it.
---

# See it work

A green suite says the code does what its tests ask. This says a person can use it. Test data only.

## 1. A CMS with Mishka CMS Auth GitHub in it

The package has no app of its own: it runs inside [Mishka CMS](https://github.com/mishka-group/mishka_cms). When a
CMS that loads this checkout is running already, and is yours to use, go to step 2. Otherwise:

1. Link this repo, and each Mishka repo you change, into `mishka_cms/__extensions/`.
2. The host already lists the package; nothing else is wired (`docs/agents/extension-wiring.md`). Local lines are never
   committed.
3. In `mishka_cms`, with a database name and a port nobody else uses:

```bash
export DB_NAME=<a name of your own> PORT=<a free port>
mix deps.get && mix assets.setup
mix dev_reset                        # drops and remakes $DB_NAME, never on a database somebody uses
mix copy_js_assets
mix run priv/repo/dev_seeds.exs
mix phx.server
```

## 2. Sign in

| Who | Where |
|---|---|
| owner of a site | `http://localhost:<port>/auth` |
| somebody with no permission | the site's `/auth` |
| a master | `http://localhost:<port>/auth?master_user=true` |

Their accounts and password are those of the dev seed, `mishka_cms_core/lib/mishka_cms_core/dev/generator.ex`. Write the
password nowhere.

## 3. Use what you changed

- **Settings** (`/admin/dashboard/settings`, Security, Sign-in methods): switch **GitHub** on, type a made-up client ID and
  secret, save, reload. The secret is not shown again.
- **The button**: sign out; the GitHub button is on the sign-in and registration pages of that site.
- **A real sign-in** needs an OAuth app the owner made (GitHub (Settings, Developer settings, **OAuth Apps**)), with the redirect
  address `<site address>/api/auth/user/provider/callback`. An OAuth app takes one callback URL, so each address has an app of its own.
- Try an account whose primary email is verified. The owner types the GitHub password, never an agent.
- Do it wrong: a wrong secret, an empty key, cancel at GitHub.
- Do it as a master and as a site admin, on a phone's width, on a second site.

## 4. One thing that must be refused

| Try | The answer |
|---|---|
| open `/api/auth/user/provider/github/request` on a site that did not switch GitHub on | refused before the visitor is sent to GitHub |
| a second site with no keys | no GitHub button there |

## 5. Show it

What you did and saw (a picture with its address), what was refused and with what sentence, the errors of the browser
console and server log or that there were none, and what you did not try. A wrong page is a finding even if your change
did not cause it: name it, fix it only when it is part of the task.
