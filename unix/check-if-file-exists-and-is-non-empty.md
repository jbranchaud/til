# Check If File Exists And Is Non-Empty

There is a `builtin` called `test` that can be used to make various conditional
checks. It's mostly, but not exclusively, file checks. The `-s` flag checks to
see if the file exists and isn't empty.

> True if file exists and has a size greater than zero.

```bash
❯ test -s hello.rb && echo 'it exists'
it exists

❯ test -s nope.sh && echo 'it exists'
```

I made use of this in a GitHub Actions workflow where I'm building a set of
assets. During the workflow's various checks, I check the generated assets for
various MCP apps. If any failed to generate, the job fails.

```yaml
- name: Build MCP App views
  run: |
    npm run build:mcp_apps
    for view in app/mcp_apps/*.html; do test -s "app/mcp_apps/dist/$(basename "$view")"; done
```

For each view file in the app code, it checks if a corresponding file exists and
is non-empty in `dist/`. I need these views to build in order to successfully
ship a set of changes. If something about the PR causes one of these views to
not build properly, this will flag that with a failed CI job.

See `man test` (or `man builtin`) for more details.
