# Apply Path Modifiers To Shell Parameter

Zsh supports a set of path modifiers that can be applied to shell parameters
that represent a path or file. For instance, let's say I define `CWD` to
reference `./` (my current working directory). If I simply echo that, it's just
going to be `./`. However, I can then apply a path modifier to it to translate
the parameter value based on the behavior of that modifier. I can even chain a
series of path modifiers like so.

```sh
❯ CWD=./

❯ echo $CWD
./

❯ echo $CWD:a
/Users/lastword/dev/jbranchaud/til/postgres

❯ echo $CWD:a:h
/Users/lastword/dev/jbranchaud/til

❯ echo $CWD:a:h:u
/USERS/LASTWORD/DEV/JBRANCHAUD/TIL

❯ echo $CWD:a:h:u:t
TIL
```

Here is a table with a common subset of modifiers including the ones used above.

```
┌──────────┬──────────────────┬────────────────────────┐
│ Modifier │      Effect      │ Example (f=/a/b/c.txt) │
├──────────┼──────────────────┼────────────────────────┤
│ :h       │ head (dirname)   │ /a/b                   │
├──────────┼──────────────────┼────────────────────────┤
│ :t       │ tail (basename)  │ c.txt                  │
├──────────┼──────────────────┼────────────────────────┤
│ :r       │ remove extension │ /a/b/c                 │
├──────────┼──────────────────┼────────────────────────┤
│ :e       │ extension only   │ txt                    │
├──────────┼──────────────────┼────────────────────────┤
│ :u / :l  │ upper/lowercase  │ /A/B/C.TXT             │
├──────────┼──────────────────┼────────────────────────┤
│ :a       │ absolute path    │                        │
├──────────┼──────────────────┼────────────────────────┤
│ :s/x/y/  │ substitute       │                        │
└──────────┴──────────────────┴────────────────────────┘
```

See `man zshexpn` and find the _Modifiers_ section for more details.
