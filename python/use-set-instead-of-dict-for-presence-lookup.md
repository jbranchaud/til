# Use Set Instead Of Dict For Presence Lookup

While working through one of the Advent of Code problems, I reached for a `dict`
to record the presence of items. I needed to scan through a mostly empty grid
and record the `(x, y)` coordinates where items were present. A `dict` is used
to represent key-value pairs. Since an item is either present or it isn't at a
given coordinate, I don't have a meaningful value to record with the coordinate
key. So I just use `True`.

```python
tree_coords = {}

# find all the locations of trees
for y, line in enumerate(raw_input.split()):
    for x, cell in enumerate(line):
        if cell == "#":
            tree_coords[(x, y)] = True
```

Since all I care about is presence, a
[`set`](https://docs.python.org/3/tutorial/datastructures.html#sets) is a better
fit here. It has the same lookup speed characteristics as the `dict` because it
is also hash-based.

```python
tree_coords = set()

# find all the locations of trees
for y, line in enumerate(raw_input.split()):
    for x, cell in enumerate(line):
        if cell == "#":
            tree_coords.add((x, y))
```

Here are the main set-based actions I care about for my purposes with this
program.

```python
# create a new empty set
>>> tree_coords = set()

# add elements to the set
>>> tree_coords.add((1,2))
>>> tree_coords.add((2,1))
>>> tree_coords
{(1, 2), (2, 1)}

# check for presence of an item in the set
>>> (1,2) in tree_coords
True
>>> (3,4) in tree_coords
False
```
