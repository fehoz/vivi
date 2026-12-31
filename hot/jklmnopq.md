# zapev

zapev checks Dockerfiles for tty recap problems and prints a short, stable report you can diff in CI.

zapev - tty recap for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/vivi/releases) and [wiki](https://github.com/fehoz/vivi/wiki)

## Motivation

Background. The latest tag is mutable and breaks reproducible builds. On top of that, build arguments declared before FROM are only visible to FROM lines.

## Getting it

```sh
pip install git+https://github.com/fehoz/vivi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m zapev sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- ADD auto-extracts local tar archives while COPY does not.
- A .dockerignore file controls what reaches the build context.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
zapev [note] instruction #1: the latest tag is mutable and breaks reproducible builds
zapev [pass] instruction #2: build arguments declared before FROM are only visible to FRO
zapev [note] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
zapev [repair] instruction #4: ADD auto-extracts local tar archives while COPY does not
zapev [repair] instruction #5: a .dockerignore file controls what reaches the build context
zapev [repair] instruction #6: each RUN line creates a layer, so cleanup in a later line do
zapev [repair] instruction #7: the latest tag is mutable and breaks reproducible builds
zapev [repair] instruction #8: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
