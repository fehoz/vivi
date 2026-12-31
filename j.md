# xeqos

xeqos exists because furlong scorecard on measured quantities kept going wrong in our scripts.

xeqos - furlong scorecard for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/vivi/releases) and [wiki](https://github.com/fehoz/vivi/wiki)

## Getting it

```sh
npm install github:fehoz/vivi
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx xeqos sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: kB means 1000 bytes and KiB means 1024, and tools mix them freely. Also, Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- US customary and imperial gallons differ by about 20 percent.
- Dimensionless ratios still need a stated base to compare.

## Questions

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
xeqos [pass] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
xeqos [repair] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
xeqos [repair] quantity #3: the abbreviation m can mean metre or minute depending on con
xeqos [note] quantity #4: US customary and imperial gallons differ by about 20 percent
xeqos [pass] quantity #5: dimensionless ratios still need a stated base to compare
xeqos [note] quantity #6: floating-point rounding makes repeated unit conversion drift
xeqos [pass] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
xeqos [note] quantity #8: Fahrenheit-Celsius conversion has an offset, so ratios do no
xeqos [note] quantity #9: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
