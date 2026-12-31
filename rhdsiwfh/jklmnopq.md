# towaf

towaf exists because bit findings on measured quantities kept going wrong in our scripts.

towaf - bit findings for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/vivi/releases) and [wiki](https://github.com/fehoz/vivi/wiki)

## Motivation

The short version: floating-point rounding makes repeated unit conversion drift. Also, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Running it

```sh
npx towaf sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- Dimensionless ratios still need a stated base to compare.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Getting it

```sh
npm install github:fehoz/vivi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N quantitys |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
towaf [pass] quantity #1: floating-point rounding makes repeated unit conversion drift
towaf [pass] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
towaf [note] quantity #3: US customary and imperial gallons differ by about 20 percent
towaf [note] quantity #4: dimensionless ratios still need a stated base to compare
towaf [repair] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
towaf [repair] quantity #6: the abbreviation m can mean metre or minute depending on con
towaf [note] quantity #7: floating-point rounding makes repeated unit conversion drift
towaf [pass] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
towaf [note] quantity #9: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

towaf only handles bit findings for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
