# xifuq

xifuq checks URLs for nullbyte health problems and prints a short, stable report you can diff in CI.

xifuq - nullbyte health for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/vivi/releases) and [wiki](https://github.com/fehoz/vivi/wiki)

## Running it

```sh
python -m xifuq sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: the WHATWG URL standard and RFC 3986 parse some inputs differently. Also, a path of /a/../b normalizes to /b, which some proxies skip.

## Getting it

```sh
pip install git+https://github.com/fehoz/vivi
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Internationalized domain names are compared in punycode form.
- Query parameter order is not significant to most servers but breaks naive caching.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed URLs are flagged, not repaired.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching.

## Sample output

```
xifuq [pass] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
xifuq [note] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
xifuq [pass] URL #3: default ports (80, 443) are usually dropped in canonical for
xifuq [pass] URL #4: percent-encoding is case-insensitive in hex digits but many 
xifuq [repair] URL #5: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
