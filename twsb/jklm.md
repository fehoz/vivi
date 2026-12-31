# dedaq

dedaq is a Python utility that inspects color values for duotone ranking issues and returns a precise exit code.

dedaq - duotone ranking for color values, in Python


## Links

- [Releases](https://github.com/fehoz/vivi/releases) and [wiki](https://github.com/fehoz/vivi/wiki)

## Motivation

The short version: named CSS colors differ slightly from X11 names with the same spelling. Also, HSL lightness is not perceptually uniform; OKLCH is closer.

## Running it

```sh
python -m dedaq sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- WCAG contrast uses relative luminance, not perceived lightness.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- Alpha may be written as 0-1 or as a percentage.

## Getting it

```sh
pip install git+https://github.com/fehoz/vivi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N colors |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
dedaq [note] color #1: named CSS colors differ slightly from X11 names with the sam
dedaq [note] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
dedaq [pass] color #3: sRGB values are gamma-encoded, so averaging them darkens the
dedaq [pass] color #4: WCAG contrast uses relative luminance, not perceived lightne
dedaq [pass] color #5: hex colors come in 3, 4, 6 and 8 digit forms
dedaq [repair] color #6: alpha may be written as 0-1 or as a percentage
dedaq [repair] color #7: named CSS colors differ slightly from X11 names with the sam
dedaq [repair] color #8: HSL lightness is not perceptually uniform; OKLCH is closer
dedaq [repair] color #9: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

dedaq only handles duotone ranking for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
