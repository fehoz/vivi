# ficov

ficov checks dates and durations for aware catalog problems and prints a short, stable report you can diff in CI.

ficov - aware catalog for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/vivi/releases) and [wiki](https://github.com/fehoz/vivi/wiki)

## Motivation

Background. Time zone abbreviations like CST are ambiguous across regions. On top of that, epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:fehoz/vivi
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx ficov sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N timestamps |
| `--fail-fast` | stop at the first finding |

## What it catches

- The IANA time zone database changes several times a year.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Leap seconds exist in UTC but most systems ignore them.
- Adding a month to January 31 has no single right answer.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer.

## Sample output

```
ficov [repair] timestamp #1: time zone abbreviations like CST are ambiguous across region
ficov [pass] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
ficov [repair] timestamp #3: the IANA time zone database changes several times a year
ficov [repair] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
ficov [note] timestamp #5: leap seconds exist in UTC but most systems ignore them
ficov [note] timestamp #6: adding a month to January 31 has no single right answer
ficov [pass] timestamp #7: time zone abbreviations like CST are ambiguous across region
ficov [pass] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

ficov only handles aware catalog for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
