# kuvor

kuvor exists because http catalog on URLs kept going wrong in our scripts.

kuvor - http catalog for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/vivi/releases) and [wiki](https://github.com/fehoz/vivi/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/vivi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m kuvor sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N URLs |

## Motivation

Background. The WHATWG URL standard and RFC 3986 parse some inputs differently. On top of that, query parameter order is not significant to most servers but breaks naive caching.

## What it catches

- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Internationalized domain names are compared in punycode form.
- Default ports (80, 443) are usually dropped in canonical form.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
kuvor [note] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
kuvor [pass] URL #2: query parameter order is not significant to most servers but
kuvor [note] URL #3: percent-encoding is case-insensitive in hex digits but many 
kuvor [repair] URL #4: internationalized domain names are compared in punycode form
kuvor [pass] URL #5: default ports (80, 443) are usually dropped in canonical for
kuvor [note] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
kuvor [note] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
kuvor [repair] URL #8: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
