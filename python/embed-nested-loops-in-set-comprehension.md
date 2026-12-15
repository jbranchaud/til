# Embed Nested Loops In Set Comprehension

Often when I'm writing Python, my Ruby-brain takes over and I end up writing
code that isn't all that pythonic. Where this is most common is with code that
could have been expressed with a comprehension.

Here is an example of nested for loops that traverse a 2D list of data to find
the indices of occurrences of `'#'`.

```python
trees = set()
for y, row in enumerate(lines):
    for x, c in enumerate(row):
        if c == "#":
            trees.add((x, y))
```

The explicit set initialization and `add` calls can instead be expressed through
a set comprehension that embeds both of the for loops.

```python
tree = {
    (x, y) for y, row in enumerate(lines) for x, c in enumerate(row) if c == "#"
}
```

Here is a breakdown of each part of that comprehension:

```
{ (x, y)   for y, row in enumerate(lines)   for x, c in enumerate(row)   if c == "#" }
  ──┬───   ──────────────┬──────────────    ────────────┬─────────────   ─────┬─────
  value             outer loop                     inner loop               filter
```

Because I want the coordinates, I use `enumerate` which gives the indices which
are what I use as the set value (`(x, y)`). The outer loop is going row by row
through my 2D array, so that is the `y` coordinate. The inner loop is going cell
by cell through the given row, so that is the `x` coordinate. The if statement
at the end filters down to only the cells that represent a "tree".

See the docs which cover the similarly functioning [nested list
comprehensions](https://docs.python.org/3/tutorial/datastructures.html#nested-list-comprehensions).
