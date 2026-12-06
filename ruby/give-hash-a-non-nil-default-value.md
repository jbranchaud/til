# Give Hash A Non-Nil Default Value

Typically a hash has a default value of `nil` when accessing a key that isn't
present.

```ruby
> {}[:taco]
=> nil
```

A hash can also be constructed with a non-nil default value using `Hash.new`.

```ruby
irb(main):002:0> h = Hash.new(0)
=> {}
irb(main):003:0> h[:taco]
=> 0
```

This could be useful for counting things (if we didn't already have
[tally](https://docs.ruby-lang.org/en/master/Enumerable.html#method-i-tally)).

```ruby
> ['e', 'a', 'b', 'c', 'a', 'd', 'c', 'a', 'b', 'c', 'a', 'a', 'c', 'a'].each do |item|
*   h[item] += 1
> end
=> ["e", "a", "b", "c", "a", "d", "c", "a", "b", "c", "a", "a", "c", "a"]
> h
=> {"e"=>1, "a"=>6, "b"=>2, "c"=>4, "d"=>1}
```

Here is an example script to give a better idea of how I can make use of this
feature. Whether it is a CLI tool or a web app UI, imagine I want to display
items paired with a predetermined set of icons. Sometimes the items don't fit
that set of icons, so I need a fallback. This script is a simplified `ls` that
displays each file and directory in the target dir with icons next to each. Any
file extensions not covered by `ICONS` will fallback to an icon of `"📄"`.

```ruby
#!/usr/bin/env ruby
# ils.rb — flat `ls` with icons. Usage: ruby ils.rb [dir]

ICONS = Hash.new("📄").merge(
  ".rb" => "💎", ".py" => "🐍", ".ts" => "🟦", ".md" => "📝",
  ".pdf" => "📕", ".sh" => "🐚", ".db" => "🗄️", ".webm" => "🎬"
).freeze

DIR_ICON = "📁"

def ils(dir = ".")
  Dir.children(dir).sort.each do |name|
    icon = File.directory?(File.join(dir, name)) ? DIR_ICON : ICONS[File.extname(name).downcase]
    puts "#{icon} #{name}"
  end
end

ils(ARGV.fetch(0, "."))
```

Here is how it looks when I run it:

```bash
❯ ruby ils.rb
📁 .git
📄 .gitmodules
📄 LICENSE
📝 README.md
📄 Taskfile.yml
  classifications.db
🐍 classify-til.py
📄 dprint.json
💎 hello.rb
🟦 hello.ts
💎 ils.rb
🐚 ten_fourty_five.sh
📕 test.pdf
```
