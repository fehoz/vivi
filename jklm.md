# najuz

najuz exists because decade breakdown on measured quantities kept going wrong in our scripts.

najuz - decade breakdown for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/vivi/releases) and [wiki](https://github.com/fehoz/vivi/wiki)

## Motivation

The short version: Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Also, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Running it

```sh
npx najuz sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- Floating-point rounding makes repeated unit conversion drift.
- The abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:fehoz/vivi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
najuz [repair] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
najuz [repair] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
najuz [note] quantity #3: dimensionless ratios still need a stated base to compare
najuz [note] quantity #4: floating-point rounding makes repeated unit conversion drift
najuz [note] quantity #5: the abbreviation m can mean metre or minute depending on con
najuz [pass] quantity #6: US customary and imperial gallons differ by about 20 percent
najuz [note] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
najuz [pass] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

najuz only handles decade breakdown for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

najuz only handles decade breakdown for measured quantities. Anything else is left to other tools.
