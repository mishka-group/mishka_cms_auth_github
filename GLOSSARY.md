# Glossary

One word for one thing. The words of a tenant are the host's.

| Word | Meaning |
|---|---|
| Site | a tenant of the CMS; its rows carry `site_id` |
| Master user | a user with no `site_id`: reaches every site, limited by permissions |
| Provider | the service an account is from, here GitHub, and the plugin that brings it |
| Sign-in method | a way of signing in that a site switches on, on the Security tab |
| Client ID, client secret | the two keys of the OAuth app a site's owner makes |
| Callback URL | the site's address that GitHub sends the visitor back to; one for all providers |
| Verified email | an address GitHub says belongs to the account; the only kind that signs in |
