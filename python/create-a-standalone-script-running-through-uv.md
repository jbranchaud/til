# Create A Standalone Script Running Through uv

I have a personal project where I manage my running workouts and training. There
are bash scripts that I can call to do various things like output a formatted
version of today's workout. More recently I wanted a script that could compile a
running workout (e.g. a specific interval workout with warmup and cooldown) into
a `.fit` file for my Garmin watch.

There is a Garmin SDK for Python that can generate the `.fit` files. So this
script will be Python, but I still want it to act as a standalone script like
the other ones already in this project.

There are two things I need to achieve that.

1. a shebang line at the top of the file to tell the OS how to run the file.
2. [inline metadata for
   `uv`](https://docs.astral.sh/uv/guides/scripts/#creating-a-python-script)
allowing the script with dependencies to be self contained.

The `uv` script metadata is a block comment toward the beginning of the file
that specifies python version and any dependencies.

```python
# /// script
# requires-python = ">=3.11"
# dependencies = ["garmin-fit-sdk==21.218.0"]
# ///
```

I can add something like that manually to an existing file. Or I can get there
with a new file by running the following `init` and `add` commands.

```bash
uv init --script compile_workout.py --python 3.11
uv add --script compile_workout.py 'garmin-fit-sdk==21.218.0'
```

At this point, the script would still need to be invoked with:

```bash
uv run --script compile_workout.py workout1.json
```

When `uv` runs with the `--script` flag, it will create the virtual environment
with those dependencies for the script to be able to run. It does this rather
than looking for or creating an actual `.venv`.

Adding a shebang right above the metadata, at the top of the file, gets me the
rest of the way there.

```python
#!/usr/bin/env -S uv run --quiet --script
# /// script
# requires-python = ">=3.11"
# dependencies = ["garmin-fit-sdk==21.218.0"]
# ///
```

Now I can run the script directly and the OS knows how to invoke it.

```bash
compile_workout.py workout1.json
```

I could even remove the `.py` extension if I really wanted to make it blend in
with the rest of the scripts.
