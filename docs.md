# xigik

xigik checks TOML files for inf triage problems and prints a short, stable report you can diff in CI.

xigik - inf triage for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/vivi/releases) and [wiki](https://github.com/fehoz/vivi/wiki)

## Motivation

It is easy to assume this is solved. It is not: local date-times carry no offset and are easy to misread as UTC, while arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Running it

```sh
python -m xigik sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- Integers are 64-bit, so larger values must be strings.
- Inline tables cannot span multiple lines in TOML 1.0.

## Getting it

```sh
pip install git+https://github.com/fehoz/vivi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Dotted keys and table headers can define the same table in conflicting ways. Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0. A table cannot be defined twice, even with the same keys.

## Sample output

```
xigik [pass] table #1: local date-times carry no offset and are easy to misread as 
xigik [repair] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
xigik [repair] table #3: dotted keys and table headers can define the same table in c
xigik [note] table #4: integers are 64-bit, so larger values must be strings
xigik [note] table #5: inline tables cannot span multiple lines in TOML 1.0
xigik [note] table #6: a table cannot be defined twice, even with the same keys
xigik [repair] table #7: local date-times carry no offset and are easy to misread as 
xigik [repair] table #8: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

xigik only handles inf triage for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
