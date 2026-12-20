# Deploy App Via Hatchbox CLI

I recently installed the [Hatchbox
CLI](https://hatchbox.io/docs/articles/86-hatchbox-cli) and logged into it from
my terminal. Using the `info` subcommand, I can see that the latest commit that
was deployed is a bit behind where my `main` branch is at.

```bash
❯ hatchbox info | grep 'Deployed'
  Deployed     a997a06 at 2026-12-13 22:53:21

❯ git log
commit 826a3d2fe978cde966a566cb996790f1ef2445b0 (HEAD -> main, origin/main, origin/HEAD)
Author: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
Date:   Fri, 18 Dec 2026 10:36:20 -0600

    Bump puma from 8.1.4 to 8.2.0 (#296)

...
```

I have a few commits, including some dependabot upgrade commits that need to be
deployed.

I can run a deploy for my app using the `deploy` subcommand.

```bash
❯ hatchbox -a my-rails-app deploy
Started a deploy of my-rails-app (production): https://hatchbox.io/apps/1234-my-rails/logs/123456
-----> Starting deployment
-----> Deploying 826a3d2fe978cde966a566cb996790f1ef2445b0 from main branch as 20261220211932 release
-----> Building on my-rails
-----> Build finished on my-rails in 48s
-----> Promoting release
-----> Done
-----> Restarting app
-----> Cleaning up old releases
-----> Deploy complete in 1m 3s
```

I happen to only have one app hosted on Hatchbox at the moment, but I still
think it is worth the effort on destructive commands like a deploy to explicitly
name the app with the `-a` flag.

Notice that the commit sha it is deploying matches the one that I saw at the top
of my `git log`.
