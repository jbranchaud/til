# Capture Output From Command Run Through Subprocess

Python provides
[`subprocess.run()`](https://docs.python.org/3/library/subprocess.html) as the
standard way to spawn processes to run commands. There are a lot of use cases
for spawning a subprocess or otherwise programmatically invoking a command.
Often I want to trigger a "read-only" command, capture its output, and parse it
for use in my script or program.

If I run a command without any extra arguments, the `stdout` and `stderr` will
be left as is, the command's output will be lost (in this case, just printed to
the screen), and I'll have nothing to show for my spawn.

```python
>>> res = subprocess.run(["git", "rev-parse", "HEAD"])
0e2546a638236c940afc3dc48f89f52b1b24f27d
>>> res.stdout
```

If I include `capture_output=True`, then `stdout` and `stderr` get set to `PIPE`
making them available on the response object I get back.

```python
>>> res = subprocess.run(["git", "rev-parse", "HEAD"], capture_output=True)
>>> res
CompletedProcess(args=['git', 'rev-parse', 'HEAD'], returncode=0, stdout=b'0e2546a638236c940afc3dc48f89f52b1b24f27d\n', stderr=b'')
>>> res.stdout
b'0e2546a638236c940afc3dc48f89f52b1b24f27d\n'
```

Note that by default the `stdout` on the response is in binary.

> If text mode is not used, stdin, stdout and stderr will be opened as binary
> streams. No encoding or line ending conversion is performed.

To avoid having to decode the response, I can also include `text=True`.

```python
>>> res = subprocess.run(["git", "rev-parse", "HEAD"], capture_output=True, text=True)
>>> res.stdout
'0e2546a638236c940afc3dc48f89f52b1b24f27d\n'
```

Also note that these responses will generally end with a newline (`\n`) which
you may need to handle (e.g. `res.stdout.strip()`).

I used all of this in [Allow A Script To Accept JSON and pkl
Input](/python/allow-a-script-to-accept-json-and-pkl.md) like so:

```python
# extract json from pkl via subprocess `pkl` eval
pkl_cmd = ["pkl", "eval", "-f", "json", str(path)]
res = subprocess.run(pkl_cmd, capture_output=True, text=True)

if res.returncode != 0:
    # exit with pkl's error
    sys.exit(res.stderr)
return json.loads(res.stdout)
```
