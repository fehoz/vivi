# racun

racun checks dates and durations for solar baseline problems and prints a short, stable report you can diff in CI.

racun - solar baseline for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/vivi/releases) and [wiki](https://github.com/fehoz/vivi/wiki)

## Motivation

It is easy to assume this is solved. It is not: adding a month to January 31 has no single right answer, while ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Running it

```sh
npx racun sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- The IANA time zone database changes several times a year.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:fehoz/vivi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
racun [repair] timestamp #1: adding a month to January 31 has no single right answer
racun [pass] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
racun [pass] timestamp #3: time zone abbreviations like CST are ambiguous across region
racun [repair] timestamp #4: the IANA time zone database changes several times a year
racun [note] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
racun [note] timestamp #6: leap seconds exist in UTC but most systems ignore them
racun [pass] timestamp #7: adding a month to January 31 has no single right answer
racun [note] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
racun [pass] timestamp #9: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

racun only handles solar baseline for dates and durations. Anything else is left to other tools.
