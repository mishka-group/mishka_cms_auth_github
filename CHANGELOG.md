# Changelog for MishkaCmsAuthGitHub 0.0.7

- Every dependency is on its newest Hex release (earmark_parser 1.4.49 and mishka_gervaz 0.0.16 in `mix.lock`; every requirement in `mix.exs` names the newest minor); bcrypt_elixir 4.0.0 stays behind because ash_authentication and mishka_cms_core require `~> 3.0`
- `mix hex.audit` reports no retired or vulnerable package

# Changelog for MishkaCmsAuthGitHub 0.0.6

- Needs mishka_cms_core 0.0.9; the GitHub sign-in itself does not change
- Every dependency is on its newest release, with Mishka CMS core 0.0.9 (ex_dna 1.6.0, sobelow 0.19.0 and the other dev tools are raised in `mix.exs` to the version in use); bcrypt_elixir 3.3.2 stays behind because ash_authentication and mishka_cms_core require `~> 3.0`
- `mix hex.audit` reports no retired or vulnerable package

# Changelog for MishkaCmsAuthGitHub 0.0.5

- Needs mishka_cms_core 0.0.8; every dependency is at its latest release, including ash 3.39.1, ash_sql 0.9.1, ash_authentication 5.0.0-rc.19 and assent 0.4.0 (the older ones have security advisories)

# Changelog for MishkaCmsAuthGitHub 0.0.4

- Needs mishka_cms_core 0.0.7, which brings mishka_gervaz 0.0.13 and mishka_installer 0.1.18 (an extension archive is checked before it is unpacked)
- Every dependency is at its latest release, including ash 3.38.1, ash_authentication 5.0.0-rc.18 and ash_authentication_phoenix 3.0.0-rc.12; assent 0.3.2 and bcrypt_elixir 3.3.2 stay behind because ash_authentication requires them

# Changelog for MishkaCmsAuthGitHub 0.0.3

- Needs mishka_cms_core 0.0.5-alpha.4 and mishka_gervaz 0.0.4, where it needed 0.0.4 and 0.0.3
- Every dependency is at its latest release, including ash 3.37.3, ash_authentication 5.0.0-rc.16, mishka_installer 0.1.16 and guarded_struct 0.1.6
- `mix hex.audit` and `mix deps.audit` report no security advisories or retired packages
- Needs mishka_cms_core 0.0.5-alpha.13 (a page's event, info and state handlers keep their code signature with `CODE_SIGNING_KEY` set), mishka_gervaz 0.0.8 and guarded_struct 0.1.7. Every dependency is at its latest release, including ash 3.37.4 and spark 2.7.10
- Dependencies are moved to ex_doc 0.40.5, hammer 7.6.0 and postgrex 0.23.0. assent 0.4.0 and color 1.0.0 stay behind, because ash_authentication pins assent to ~> 0.3.2 and image pins color to ~> 0.13

# Changelog for MishkaCmsAuthGitHub 0.0.2

- Needs mishka_cms_core 0.0.4 and mishka_gervaz 0.0.3, where it needed 0.0.2 of each. The core's 0.0.3 release moved the visual editor into the new mishka_cms_builder package. The GitHub sign-in itself does not change
- The release runs on Erlang 29.1.2 and Elixir 1.20.5. The temporary OTP 29.0.5 pin is removed, because the download libraries fetch precompiled NIFs again on newer OTP versions
- Every dependency is at its latest release, including igniter_js 0.5.2, image 0.73.0, localize 1.5.0 and assent 0.3.2
- Security: phoenix_html 4.4.0 fixes a security advisory. jose 1.11.13 fixes 8 advisories, and ash 3.37.2 and ash_postgres 2.15.2 fix the multitenancy ones
- `mix ci` runs the dependency audits, Credo, Sobelow, Dialyzer and the duplicate-code check, and Dependabot updates the dependencies every week

# Changelog for MishkaCmsAuthGitHub 0.0.1

- Initial version: [mishka.tools/cms](https://mishka.tools/cms)
