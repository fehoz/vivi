# haluh

haluh is a Python utility that inspects color values for lch baseline issues and returns a precise exit code.

haluh - lch baseline for color values, in Python


## Links

- [Releases](https://github.com/fehoz/vivi/releases) and [wiki](https://github.com/fehoz/vivi/wiki)

## Motivation

The short version: alpha may be written as 0-1 or as a percentage. Also, hex colors come in 3, 4, 6 and 8 digit forms.

## Getting it

```sh
pip install git+https://github.com/fehoz/vivi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m haluh sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- WCAG contrast uses relative luminance, not perceived lightness.

## Questions

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms. SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
haluh [pass] color #1: alpha may be written as 0-1 or as a percentage
haluh [pass] color #2: hex colors come in 3, 4, 6 and 8 digit forms
haluh [note] color #3: sRGB values are gamma-encoded, so averaging them darkens the
haluh [note] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
haluh [pass] color #5: WCAG contrast uses relative luminance, not perceived lightne
haluh [pass] color #6: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

haluh only handles lch baseline for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
