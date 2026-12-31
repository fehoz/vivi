# xuhab

xuhab checks DNS records for matching scorecard problems and prints a short, stable report you can diff in CI.

xuhab - matching scorecard for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/vivi/releases) and [wiki](https://github.com/fehoz/vivi/wiki)

## Getting it

```sh
npm install github:fehoz/vivi
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx xuhab sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N records |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: TXT records longer than 255 bytes are split into several strings. Also, SPF allows at most 10 DNS lookups during evaluation.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- Wildcard records do not match names that exist with other types.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Sample output

```
xuhab [pass] record #1: TXT records longer than 255 bytes are split into several str
xuhab [repair] record #2: SPF allows at most 10 DNS lookups during evaluation
xuhab [pass] record #3: a CNAME cannot coexist with other records at the same name
xuhab [note] record #4: wildcard records do not match names that exist with other ty
xuhab [note] record #5: trailing dots make a name absolute; without one it may be co
xuhab [note] record #6: TTLs are cached by resolvers, so lowering one takes effect o
xuhab [pass] record #7: TXT records longer than 255 bytes are split into several str
xuhab [repair] record #8: SPF allows at most 10 DNS lookups during evaluation
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
