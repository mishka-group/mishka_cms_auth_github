# Words a person reads

The package brings English alone and the site translates it.

## The rule

Hard rule 18 in full. **Every word a person reads goes through gettext, the CMS's way**: the backend is the core's,
`MishkaCmsCore.Gettext`; this repo has no backend and no gettext catalogue of its own. No literal string in a
template, a flash or a notice, and never `inspect/1` or an exception's text for a refusal: it is a translated
sentence. Messages are MessageFormat 2. **An extension brings English alone**: no text in another language in `lib` or
`priv`. The site translates it: the site's own catalogue, where `mix mishka_cms_core.gettext.collect` gathers the messages of
every package it installed.

## Here

- All the words are declared at compile time (the label, each key's label and description), so each is `gettext_noop/1` and
  translated where it is drawn. `use MishkaCmsCore.Accounts.SignInProvider` brings the backend.
- A changed msgid loses the translations a site has, so a word changes only when its meaning does.
- GitHub's own names (the console's pages, **Client ID**) are written as GitHub writes them.
- The `/api/auth/user/provider/callback` path in a description is the core's: check it there before changing it.

How a message is written (plural forms, isolates): the `mishka-localize-image` skill, `references/languages.md`.
