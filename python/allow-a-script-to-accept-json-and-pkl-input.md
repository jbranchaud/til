# Allow A Script To Accept JSON and pkl Input

I have a bespoke Python script that reads in the pieces of a running workout and
then generates a Garmin FIT file that can be uploaded to my watch. These running
workouts are defined in a specific shape in JSON. To make the shape and
requirements of the file easier to enforce, I want to support
[pkl](https://pkl-lang.org/index.html) as well.

Only supporting JSON was nice because it only needed a single `json.loads` line.

```python
def main():
    ap = argparse.ArgumentParser(description=__doc__.splitlines()[0])
    ap.add_argument("src", type=Path)
    ap.add_argument("-o", "--out", type=Path)
    args = ap.parse_args()

    src = json.loads(args.src.read_text())

    # ...
```

To expand this to support `pkl` (with the assumption that `pkl` is installed on
my machine), I can add a `load_workout` method. This assumes JSON is the
default, but will handle a file with a `.pkl` extension.

```python
def load_workout(path: Path) -> dict:
    if path.suffix == ".pkl":
        # extract json from pkl via subprocess `pkl` eval
        pkl_cmd = ["pkl", "eval", "-f", "json", str(path)]
        res = subprocess.run(pkl_cmd, capture_output=True, text=True)

        if res.returncode != 0:
            # exit with pkl's error
            sys.exit(res.stderr)
        return json.loads(res.stdout)
    else:
        return json.loads(path.read_text())
```

For either path, I want this method to ultimately get a string of JSON data and
load it into a `dict`. When receiving a `pkl` file, I can shell out a subprocess
that _evaluates_ the file with `"json"` as the output target. If there are any
errors in the workout configuration that `pkl` is able to catch, those details
will be resurfaced. Otherwise the resulting JSON from `stdout` will be converted
to `dict` and returned.

I can update `main` to now look like this:

```python
def main():
    ap = argparse.ArgumentParser(description=__doc__.splitlines()[0])
    ap.add_argument("src", type=Path)
    ap.add_argument("-o", "--out", type=Path)
    args = ap.parse_args()

    src = load_workout(args.src)

    # ...
```
