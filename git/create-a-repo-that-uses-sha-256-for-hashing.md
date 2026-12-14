# Create A Repo That Uses SHA-256 For Hashing

One of the [big breaking changes in the upcoming Git 3.0
release](https://git-scm.com/docs/BreakingChanges#_changes) will be changing the
default hashing algorithm from [SHA-1](https://en.wikipedia.org/wiki/SHA-1) to
[SHA-256](https://en.wikipedia.org/wiki/SHA-2).

> While we have protections in place against known attacks, it is expected that
> more attacks against SHA-1 will be found by future research. Paired with the
> ever-growing capability of hardware, it is only a matter of time before SHA-1
> will be considered broken completely. We want to be prepared and will thus
> change the default hash algorithm to "sha256" for newly initialized
> repositories.

Git 3.0 probably won't land until sometime in 2027. In the meantime, I was
curious to try out the SHA-256 _object format_. This is already accessible by
specifying it with `--object-format` when initializing a repo.

```bash
❯ git init --object-format=sha256
Initialized empty Git repository in /Users/lastword/dev/misc/git-sha-256/.git/
```

To see the difference, I can create a file and commit.

```bash
❯ echo 'Hello, SHA-256!' > README.md

❯ git add README.md

❯ git commit
[main (root-commit) 2a15127] Initial commit
 1 file changed, 1 insertion(+)
 create mode 100644 README.md

❯ git log
Alias tip: g log
commit 2a1512774f01173fe27ef0cdd765afff73e5a209a69e9b303fe0186551f5eef4 (HEAD -> main)
Author: jbranchaud <jbranchaud@gmail.com>
Date:   Mon, 14 Dec 2026 10:12:10 -0600

    Initial commit
```

If you're used to looking at `git log` output, you can probably quickly spot
that the commit SHA is much longer than what you're used to. Let me show it
alongside the latest SHA-1 commit in my [TIL
repo](https://github.com/jbranchaud/til).

```bash
commit 2a1512774f01173fe27ef0cdd765afff73e5a209a69e9b303fe0186551f5eef4
commit 7eb4f8cb80500e734c06b56023f62afb2b77cd83
```

> An important requirement for this change is that the ecosystem is ready to
> support the "sha256" object format. This includes popular Git libraries,
> applications and forges.

Making sure that the ecosystem, providers, tooling, etc. are updated to be
compatible with this shift is going to be the hard part. Scott Chacon makes that
case in [Git 3.0's upcoming SHA-256 default will be a costly
mistake](https://blog.gitbutler.com/git-3-sha-256).

The `man git-init` page adds:

> Note: At present, there is no interoperability between SHA-256 repositories
> and SHA-1 repositories.

In other words, this repo I just created is a fun experiment, but I cannot push
it up to GitHub or expect it to work with all Git tooling.
