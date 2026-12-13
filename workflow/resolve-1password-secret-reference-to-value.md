# Resolve 1Password Secret Reference To Value

There is a special kind of URL shape for 1Password that is called a _Secret
Reference_. For any value (like a username, password, type, notes, etc.) that is
stored as a field in 1Password, there is a secret reference unique to it. It has
the shape of:

```
op://<vault-name>/<item-name>/[section-name/]<field-name>
```

From the app, I can go into any entry, hover over a field, and then instead of
selecting the default _Copy_, toggle the drop down and pick _Copy Secret
Reference_.

Here is an actual one from my vault.

```
"op://Personal/Github/username"
```

I can then use that reference to read the value out of my vault with the `op`
CLI using the `read` subcommand.

```bash
❯ op read "op://Personal/Github/username"
jbranchaud
```

[My GitHub username](https://github.com/jbranchaud) isn't much of a secret.
However, something like a secret deploy hook URL is. Instead of sticking a
secret value like that in a plaintext env file, even if that file isn't tracked,
I can put the reference to the secret.

```toml
# mise.local.toml
[env]
RENDER_DEPLOY_HOOK_STAGING = "op://my-app/render-staging/deploy-url"
RENDER_DEPLOY_HOOK_PRODUCTION = "op://my-app/render-production/deploy-url"
```

My deploy script can safely resolve those secret references inline with `op read` which pulls in the deploy hook URL at runtime.

```bash
die() { echo "deploy: $*" >&2; exit 1; }

# switch on whether this script is run as staging or prod
env="${1:-}"
case "$env" in
  staging)
    hook_var=RENDER_DEPLOY_HOOK_STAGING
    ;;
  production)
    hook_var=RENDER_DEPLOY_HOOK_PRODUCTION
    ;;
  *) die "usage: bin/deploy staging|production" ;;
esac

hook="${!hook_var:-}"
[ -n "$hook" ] || die "$hook_var not set"

if [[ "$hook" == op://* ]]; then
  command -v op >/dev/null || die "$hook_var is a 1Password reference but the 'op' CLI isn't installed"
  hook="$(op read "$hook")" || die "couldn't read $hook_var from 1Password"
fi

# use $hook to trigger deploy
```

When the script gets to `op read "$hook"`, the 1Password integration with my
terminal will pop open an authorization model requesting my fingerprint (or
1Password password). Once I give that, vault access is granted and `op` can
resolve the secret reference and continue running the deploy script.

[source](https://www.1password.dev/cli/secret-reference-syntax)
