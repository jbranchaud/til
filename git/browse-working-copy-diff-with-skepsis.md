# Browse Working Copy Diff With Skepsis

I recently wrote about
[`skepsis`](https://www.visualmode.dev/browse-review-and-comment-on-local-diffs-with-skepsis)
which is a local-first tool for viewing diffs in the browser or terminal. What I
like about this tool is that it blends what I like about GitHub's PR review UI
with my desire to review smaller changesets locally before I commit.

To that end, if I want to browse through the changes to files on the working
copy, I need to tell `skepsis` what _revisions_ to look at. The `-r` flag can be
used to specify which revisions to show changes for. To browse just the working
copy changes, I specify `HEAD` as the revision.

```bash
❯ skepsis -r HEAD
skepsis on http://localhost:51619/#token=N3tKvMWPnWjx3XfPp5KT09dZKpJZANyt (git diff HEAD)
```

I can now locally browse changes to the working copy in a nice UI.

Unfortunately, there is no clean way (that I can find) to also include new,
untracked files when reviewing changes this way. Hopefully the developers find a
way to support that down the line.

See `skepsis --help` for more details.
