# Add A Newline While On iOS

I'm experimenting with controlling a Claude Code session via
[Herdr](https://herdr.dev/) on iOS devices (e.g. my iPad). I have a wireless
logitech keyboard connected via bluetooth. I was typing out a prompt to respond
to multiple questions from the [`/grill-me`
skill](https://www.aihero.dev/skills-grill-me). I wanted to answer all the
questions in one prompt, so I attempted to hit `Shift+Enter` to get a newline.

This didn't do what I expected. It submitted my incomplete prompt. I quickly hit
`Esc` and then tried again making sure I really had the `Shift` key depressed. I
got the same thing. From what I can tell, a "soft return" is not directly
supported on iOS.

Within Claude Code there are a couple solutions which work across any CC
terminal including on iOS.

- `Ctrl+J` does exactly what I expected `Shift+Enter` to do. Herdr is nice
enough to include an on-screen `ctrl` button since the built-in iOS keyboard
doesn't have that.

- `\` and then `Enter` is another which borrows from the convention in Unix
shells. As you hit `Enter` it is effectively "escaped" by the backslash which
disappears as the cursor goes to a newline.

[source](https://code.claude.com/docs/en/interactive-mode#multiline-input)
