# Grab Match Values From Wildcard Task Call

I can define a task in my `Taskfile.yml` that contains [one or more
wildcards](https://taskfile.dev/docs/guide/arguments#wildcard-arguments) using
the `*` character. If no other explicitly named task matches the task call, then
[Taskfile](https://taskfile.dev/) will attempt to match it to a wildcard task.

Here is what that could look like:

```yaml
version: '3'

tasks:
  'check:*':
    desc: Check solutions for a day, e.g. `task check:1`
    silent: true
    env:
      DAY: '{{index .MATCH 0}}'
    cmds:
      - |
        dir=$(printf "%02d" $DAY)
        // ...
```

First, I have a wildcard task `'check:*'` which will match on an invocation like
`task check:1` or `task check:22`. It would also match on `task check:taco`, but
that will fail loudly in the body of the task.

Second, the `env` section defines a `DAY` env var using the [Go template
syntax](https://taskfile.dev/docs/reference/templating) to extract the 0th index
value from the `MATCH`. The `MATCH` corresponds to the one or more wildcard
matches for the task.

Third, I can reference the `$DAY` env var in the `cmds` that comprise the task
to, say, construct a directory.

This is a nice pattern for defining dynamic tasks that are more ergonomic to use
than argument-based tasks (e.g. `task check -- 1`).
