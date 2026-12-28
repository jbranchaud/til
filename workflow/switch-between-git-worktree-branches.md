# Switch Between Git Worktree Branches

I'm not too prescriptive with how my agents use Git branches and worktress when
getting work done. A lot of my projects tend to be mostly single-threaded, so it
doesn't make a difference if they do a piece of work on a branch in the original
repo directory or if they use a worktree.

However, I've noticed my agents are using worktrees with increased frequency
which means I'm running into the following error more often when I go to
manually dig in to some changes.

```bash
❯ git switch jbranchaud/book-rereads
fatal: 'jbranchaud/book-rereads' is already used by worktree at '/Users/lastword/dev/jbranchaud/still/.claude/worktrees/book-rereads'
```

I got tired of the clunky workflow that is running into this error, switching
directories, and then remembering to switch back when I'm done.

I asked Claude to do some digging and the top recommendation was a project
called [worktrunk](https://worktrunk.dev/). Stars is still a reasonable proxy
for trust and quality when it comes to tools like this. At 13k stars, I figured
this tool was worth a try.

So far, it is a huge improvement to my workflow. If I know the specific git
worktree branch that I'm trying to switch to, then I can name it:

```bash
❯ wt switch jbranchaud/book-rereads
○ Switched to worktree for jbranchaud/book-rereads @ ~/dev/jbranchaud/still/.claude/worktrees/book-rereads
```

If I don't have the branch name on my clipboard or I'm in more of a browsing
mindset, then I can run that same command without an argument. It will pop open
an interactive picker.

![Terminal running wt switch, showing an interactive picker of git worktree branches with status and ahead/behind counts.](https://cdn.visualmode.dev/images/e5fb129f-worktrunk-switch-interactive-picker.png)

There is still room for improvement though. For instance, I'm thinking about
integrating `wt` into my `fbr` command so that I can seamlessly switch branches
regardless of whether it's held by a linked worktree or available to check out
in the main worktree.

See `wt --help` and `wt switch --help` for more details
