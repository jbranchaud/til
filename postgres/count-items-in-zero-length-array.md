# Count Items In Zero-Length Array

In [Count The Number Of Items In An
Array](/postgres/count-the-number-of-items-in-an-array.md), I showed how we can
use both `array_length` and `cardinality` functions to get the length of an
array. There is an important case where these two functions give different
results that I find unexpected -- zero-length (empty) arrays.

Let's see what each does:

```sql
> select array_length('{}'::int[], 1);
┌──────────────┐
│ array_length │
├──────────────┤
│            ∅ │
└──────────────┘
> select cardinality('{}'::int[]);
┌─────────────┐
│ cardinality │
├─────────────┤
│           0 │
└─────────────┘
```

Uh oh. `array_length` results in `null` for an empty array. I was expecting the
behavior to be how `cardinality` worked which returns `0`.

I don't precisely understand why `array_length` works in that way. If I had to
rationalize it, I'd say that it is treating an empty array as having _no
dimensions_, so when you ask for the length of the first dimension, that is
meaningless and the result is `null`. That's consistent with how `array_length`
works when pointed at the second dimension of a one-dimensional array.

```sql
> select array_length('{1,2,3}'::int[], 2);
┌──────────────┐
│ array_length │
├──────────────┤
│            ∅ │
└──────────────┘
```

If we want to use `array_length`, but with the empty array edge case smoothed
over, we can wrap it in a `coalesce`.

```sql
select coalesce(array_length('{}'::int[], 1), 0);
┌──────────┐
│ coalesce │
├──────────┤
│        0 │
└──────────┘
```

See the [PostgreSQL Array
docs](https://www.postgresql.org/docs/current/arrays.html) for more details.
