# lemoj

lemoj checks email addresses and headers for mbox glance problems and prints a short, stable report you can diff in CI.

lemoj - mbox glance for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/vivi/releases) and [wiki](https://github.com/fehoz/vivi/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/vivi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m lemoj sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N addresss |
| `-` | read from stdin |

## Motivation

It is easy to assume this is solved. It is not: plus addressing (user+tag) is supported by many providers but not all, while internationalized addresses need SMTPUTF8 support end to end.

## What it catches

- Header lines must be folded under 998 characters.
- The local part is case-sensitive by spec but almost never in practice.
- Display names with commas must be quoted.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists.

## Sample output

```
lemoj [pass] address #1: plus addressing (user+tag) is supported by many providers bu
lemoj [pass] address #2: internationalized addresses need SMTPUTF8 support end to end
lemoj [note] address #3: header lines must be folded under 998 characters
lemoj [pass] address #4: the local part is case-sensitive by spec but almost never in
lemoj [note] address #5: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

lemoj only handles mbox glance for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
