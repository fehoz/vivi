# pibez

I wrote pibez after the third time gigabyte inventory in measured quantities broke a release; it is one TypeScript file.

pibez - gigabyte inventory for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/vivi/releases) and [wiki](https://github.com/fehoz/vivi/wiki)

## Getting it

```sh
npm install github:fehoz/vivi
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx pibez sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: floating-point rounding makes repeated unit conversion drift. Also, the abbreviation m can mean metre or minute depending on context.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- US customary and imperial gallons differ by about 20 percent.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
pibez [pass] quantity #1: floating-point rounding makes repeated unit conversion drift
pibez [repair] quantity #2: the abbreviation m can mean metre or minute depending on con
pibez [pass] quantity #3: dimensionless ratios still need a stated base to compare
pibez [pass] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
pibez [repair] quantity #5: US customary and imperial gallons differ by about 20 percent
pibez [pass] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

pibez only handles gigabyte inventory for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
