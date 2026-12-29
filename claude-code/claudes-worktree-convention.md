# Claude's Worktree Convention

When working on a feature in Claude Code, you can explicitly tell Claude to use
a (git) worktree or it may decide to use one on its own if it determines that
the work would be best handled separately in that way.

Claude Code will use the [`EnterWorktree`
tool](https://code.claude.com/docs/en/tools-reference#enterworktree-tool-behavior)
which will use the
[`WorktreeCreate`](https://code.claude.com/docs/en/hooks#worktreecreate) hook.
Though a worktree directory can be created wherever is convenient for you, the
`EnterWorktree` convention is to put it in `.claude/worktrees` of your project.
Claude Code will create a worktree in that directory and then switch to that
directory (and by proxy that git branch) to do its work.

For instance, here is what I get when I check that directory right now for my
[still](https://still.visualmode.dev/) project:

```bash
❯ lsd --tree --depth=1 .claude/worktrees
 worktrees
├──  book-rereads
├──  frame-dashboard
├──  frame-panel-swipe
├──  pin-pg18
├──  system-schema
├──  vis-268
└──  vis-272
```

If I tell Claude to do something related to one of those branches, it will know
it needs to switch to that worktree to do it. And if I want to do anything with
one of those branches while that are held by a worktree, I will need to `cd` to
the relevant worktree directory.

This convention and the overall worktree behavior can be overridden by defining
and wiring up your own `WorktreeCreate` and `WorktreeRemove` hooks.

[source](https://code.claude.com/docs/en/worktrees)
