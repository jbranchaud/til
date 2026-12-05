# Get Least Common Items In A List

The
[`collections.Counter`](https://docs.python.org/3/library/collections.html#collections.Counter)
class is a convenient way to figure out how many of each thing are in a list.

```python
>>> import collections
>>> counts = collections.Counter(['e', 'a', 'b', 'c', 'a', 'd', 'c', 'a', 'b', 'c', 'a', 'a', 'c', 'a'])
>>> counts
Counter({'a': 6, 'c': 4, 'b': 2, 'e': 1, 'd': 1})
```

One of the functions this class exposes is `most_common(n)`.

```python
>>> counts.most_common(3)
[('a', 6), ('c', 4), ('b', 2)]
```

But what if instead of the three _most_ common items from that list, I want the
three _least_ common? Well, there is no `least_common(n)` function. Instead, I
can use Python's slicing to grab the last three items from the entire, ordered
_most common_ list.

```python
>>> counts.most_common()[-3:]
[('b', 2), ('e', 1), ('d', 1)]
```

Omitting the argument to `most_common()` gives me the entire set of counts as a
list of tuples. The slicing then gives me the third from the end of the list to
the end of the list.

I used this trick in [Day 1, Part 2 of AoC 2026](https://adventofcode.com/2026/day/1) to extract and multiply the three
least common elements in the list.

```python
bottom_three = collections.Counter(lines).most_common()[-3:]

total = 1
for item, _count in bottom_three:
    total *= int(item)

print(total)
```

The `collections.Counter` docs share a code block of common patterns for working
with `Counter` objects which includes this trick:

```python
c.most_common()[:-n-1:-1]       # n least common elements
```

This one exploits the step aspect of slicing (`[start:end:step]`) where we start
at the end of the list, stop just before the `-n-1` (fourth from the end of the
list) item, and step `-1` each time instead of `1`. That produces the three
least common items in _ascending_ order.

```python
>>> counts.most_common()[:-3-1:-1]
[('d', 1), ('e', 1), ('b', 2)]
```
