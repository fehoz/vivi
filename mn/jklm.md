# soqut

soqut is a TypeScript utility that inspects dates and durations for stopwatch layout issues and returns a precise exit code.

soqut - stopwatch layout for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/vivi/releases) and [wiki](https://github.com/fehoz/vivi/wiki)

## Motivation

Background. Leap seconds exist in UTC but most systems ignore them. On top of that, the IANA time zone database changes several times a year.

## Running it

```sh
npx soqut sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- Time zone abbreviations like CST are ambiguous across regions.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:fehoz/vivi
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N timestamps |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer.

## Sample output

```
soqut [note] timestamp #1: leap seconds exist in UTC but most systems ignore them
soqut [pass] timestamp #2: the IANA time zone database changes several times a year
soqut [note] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
soqut [note] timestamp #4: time zone abbreviations like CST are ambiguous across region
soqut [repair] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

soqut only handles stopwatch layout for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest timestamp that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
