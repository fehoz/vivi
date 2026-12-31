# lujak

lujak is a Python utility that inspects email addresses and headers for datacmd scorecard issues and returns a precise exit code.

lujak - datacmd scorecard for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/vivi/releases) and [wiki](https://github.com/fehoz/vivi/wiki)

## Motivation

Background. Display names with commas must be quoted. On top of that, a valid syntax says nothing about whether the mailbox exists.

## Running it

```sh
python -m lujak sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Header lines must be folded under 998 characters.
- Internationalized addresses need SMTPUTF8 support end to end.
- The local part is case-sensitive by spec but almost never in practice.
- Plus addressing (user+tag) is supported by many providers but not all.

## Getting it

```sh
pip install git+https://github.com/fehoz/vivi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N addresss |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
lujak [repair] address #1: display names with commas must be quoted
lujak [note] address #2: a valid syntax says nothing about whether the mailbox exists
lujak [repair] address #3: header lines must be folded under 998 characters
lujak [note] address #4: internationalized addresses need SMTPUTF8 support end to end
lujak [repair] address #5: the local part is case-sensitive by spec but almost never in
lujak [repair] address #6: plus addressing (user+tag) is supported by many providers bu
lujak [note] address #7: display names with commas must be quoted
lujak [pass] address #8: a valid syntax says nothing about whether the mailbox exists
lujak [repair] address #9: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
