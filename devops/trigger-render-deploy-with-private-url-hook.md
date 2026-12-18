# Trigger Render Deploy With Private URL Hook

> Deploy hooks enable you to trigger an on-demand deploy of your Render service
> with a single HTTP request.

Somewhere between clicking a 'Deploy' button in the web UI of a hosting provider
and installing a provider-dedicated CLI tool with a `deploy` subcommand lies the
humble _deploy hook_. This is a private (i.e. it contains a secret) URL hook
supported by [Render](https://render.com/) that you can call via a script, in
CI, or wherever to kick of a deploy.

For a Rails project I'm working on, I set up `mise` tasks for `deploy:staging`
and `deploy:production`. Depend on which one is invoked, the script will grab
the value for one of `RENDER_DEPLOY_HOOK_[STAGING|PRODUCTION]`. Again, these are
secret values that allow anyone with access to them the ability to trigger a
deploy of your app. For that reason, when I grabbed them from the _Deploy_
section of the app's settings in Render, [I put the URLs in my password vault
and used their Secret
References](/workflow/resolve-1password-secret-reference-to-value.md).

The URL looks something like:

```
https://api.render.com/deploy/srv-xyz?key=abc
```

I have a script that pulls that value in from my vault at runtime and triggers
it over HTTP via curl.

```bash
response="$(curl -fsS -X POST "$hook")" || die "deploy hook request failed"
```

This POSTs (`-X`) to the deploy hook URL (`$hook`). The other flags control how
it fail and what error output it produces -- useful for my script, but not
necessarily needed for a one-off deploy.

[source](https://render.com/docs/deploy-hooks)
