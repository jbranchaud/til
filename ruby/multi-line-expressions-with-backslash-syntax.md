# Multi-Line Expressions With Backslash Syntax

Ruby has a _line continuation_ syntax, using `\`, that similar to when I'm
typing out a long line in bash/zsh allows an expression to be spread across
multiple lines.

I see this used pretty rarely. When I do see it, it is usually to spread a long
string across multiple lines.

```ruby
raise(OutOfScope, "#{model.name} #{id.inspect} is outside this actor's scope for " \
  "#{permission.inspect}#{EntityRef.hint(id)}")
```

Let's look at some smaller examples to get a better intuition for what is going
on here. These are both small, individual expressions that I have spread across
two lines.

```ruby
> 1 + \
* 2
=> 3
> "Side-by-side " "Strings " \
* "Combine"
=> "Side-by-side Strings Combine"
```

In the second example, we use both the line continuation syntax and a feature of
strings in Ruby where two string literals directly side-by-side will be
concatenated into one string.

I like using this syntax when a long string would otherwise scroll of the end of
the editor screen, but doesn't call for more elaborate string interpolation or
[squishing of a heredoc](/ruby/make-a-long-string-of-text-readable.md).

The Ruby docs discuss this syntax feature in a section called [breaking expressions in lines](https://docs.ruby-lang.org/en/master/syntax/layout_rdoc.html#breaking-expressions-in-lines).

> Finally, the code can explicitly tell Ruby that the expression is continued on
> the next line with `\`.

Notably this doesn't work as expected when comment lines are interspersed.

```ruby
TEXT = "line 1" \
       # here would be line 2
       "line 2"
puts TEXT #=> "line 1"
```
