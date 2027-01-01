# Check Times Across Time Zones

Whenever I travel to Phoenix I get a little confused about what the time change
will be. Phoenix doesn't observe the DST time changes, so the difference between
there and Chicago depends on the time of year. I haven't committed it to memory,
so when I am making the trip I struggle to know how my meetings will translate.

I decided one way to deal with this was to come up with a one-liner that I can
use from the terminal to check what a local time would be in Phoenix, even for a
given future date. I can do this with the macOS/BSD `date` utility.

Let's start with a time of 10am in Chicago and convert that to seconds since the
Unix epoch.

```bash
❯ TZ=America/Chicago date -j -f "%Y-%m-%d %H:%M:%S" "2026-12-29 10:00:00" +%s
1798560000
```

I override the system time zone of this command with `TZ`. The `-j` and `-f`
flags work together to parse and format the time without setting the system
clock.

I can again use `date`, but with a different `TZ`, to output a given set of
seconds in a human-readable format with the `-r` flag.

```bash
❯ TZ=America/Phoenix date -r 1798560000
Tue Dec 29 09:00:00 MST 2026
```

Putting that all together into a one-liner, I can check a date during DST with
the same time to see the difference.

```bash
❯ TZ=America/Phoenix date -r $(TZ=America/Chicago date -j -f "%Y-%m-%d %H:%M:%S" "2026-06-29 10:00:00" +%s)
Mon Jun 29 08:00:00 MST 2026
```

We've gone from a 1-hour difference in the winter to a 2-hour difference in the
summer.

`date` relies on the built-in IANA time zone files that contain all the nitty
gritty details about every time zone, so I can rely on it for these conversions.
