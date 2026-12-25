# Keys and what goes outside

Read this before you touch a secret, or what GitHub is asked.

This package calls nothing itself. It names `Assent.Strategy.Github`, with PKCE (S256) on top of the state check; the core runs the sign-in through it. There is no webhook. PKCE (S256) is on (`code_verifier: true`).
The keys are those of the OAuth app a site's owner makes in GitHub (Settings, Developer settings, **OAuth Apps**). Its redirect address is the site's
`SignInProvider.callback_url/1`: the site's address followed by `/api/auth/user/provider/callback`.

An OAuth app takes one callback URL, so each address has an app of its own.

## What must stay true

1. **The client secret goes one way**: into the form and into the row, sealed. It is never shown again, logged or put in a
   job, an event or an error.
2. **A key is handed only for its own name**: `secret/2` answers `:client_id` and `:client_secret`, and `:error` for anything
   else.
3. **An email the provider did not verify signs nobody in.** The account's primary email is used, and only when GitHub says it is verified.
4. **No token of GitHub is kept.** The core keeps the provider and its user id alone.

## Secrets and AI

Hard rules 11 and 29 in full.

- **No secrets** in files, issues, commits or chat. The client secret is a core `:secret` setting of the site, handed only to
  the client that uses it. What a failure may say of a person: [errors.md](../principles/errors.md).
- **AI only through Mishka Automation**: this package asks for no draft and never names a model. A feature that needed one
  would ask Automation, an optional dependency.
