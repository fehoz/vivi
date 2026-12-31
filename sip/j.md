# vaxef

I wrote vaxef after the third time badport tally in URLs broke a release; it is one Python file.

vaxef - badport tally for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/vivi/releases) and [wiki](https://github.com/fehoz/vivi/wiki)

## Motivation

It is easy to assume this is solved. It is not: default ports (80, 443) are usually dropped in canonical form, while internationalized domain names are compared in punycode form.

## Running it

```sh
python -m vaxef sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Query parameter order is not significant to most servers but breaks naive caching.

## Getting it

```sh
pip install git+https://github.com/fehoz/vivi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N URLs |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Sample output

```
vaxef [pass] URL #1: default ports (80, 443) are usually dropped in canonical for
vaxef [pass] URL #2: internationalized domain names are compared in punycode form
vaxef [note] URL #3: percent-encoding is case-insensitive in hex digits but many 
vaxef [pass] URL #4: a path of /a/../b normalizes to /b, which some proxies skip
vaxef [pass] URL #5: query parameter order is not significant to most servers but
vaxef [repair] URL #6: the WHATWG URL standard and RFC 3986 parse some inputs diffe
vaxef [pass] URL #7: default ports (80, 443) are usually dropped in canonical for
vaxef [repair] URL #8: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

vaxef only handles badport tally for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
