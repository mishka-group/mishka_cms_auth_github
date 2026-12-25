# Events and plugins

This package is a plugin and fires no event. It hears one:

| Event | What it does with it |
|---|---|
| `auth:providers` | adds `MishkaCmsAuthGitHub` to the `providers` list the event carries (`MishkaCmsCore.ProviderRegistry`) |

## What is a plugin, and how an event is named

Hard rules 5 and 26 in full.

- **Plugin-based everywhere**: what another package may want to extend is a plugin on a Mishka Installer event. Mishka CMS Auth GitHub
  stays small: the sign-in flow, the accounts and the buttons are the core's and never come here.
- **Event names follow one rule** and are written once: `cms_auth_github:<page>:<place>` is a place on a page a plugin
  fills, `cms_auth_github:<record>:before_<verb>` runs before something is done and its answer is read, and a past tense tells
  what happened. A `before_` point that cannot run, raises or runs out of time refuses the action. Every event a plugin can
  hear is named in `usage-rules/events.md` in the commit that fires it.

A point another package needs in every provider belongs to the core's `SignInProvider`, not here.

## A trap

`Hook.call/3` of the installer answers the input unchanged when a plugin raises: an event whose answer must be able to
refuse is not read that way.
