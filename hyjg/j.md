# desap

desap checks email addresses and headers for tlsrpt assay problems and prints a short, stable report you can diff in CI.

desap - tlsrpt assay for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/vivi/releases) and [wiki](https://github.com/fehoz/vivi/wiki)

## Motivation

The short version: the local part is case-sensitive by spec but almost never in practice. Also, internationalized addresses need SMTPUTF8 support end to end.

## Running it

```sh
python -m desap sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- Display names with commas must be quoted.
- A valid syntax says nothing about whether the mailbox exists.
- Header lines must be folded under 998 characters.

## Getting it

```sh
pip install git+https://github.com/fehoz/vivi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters.

## Sample output

```
desap [note] address #1: the local part is case-sensitive by spec but almost never in
desap [note] address #2: internationalized addresses need SMTPUTF8 support end to end
desap [pass] address #3: plus addressing (user+tag) is supported by many providers bu
desap [repair] address #4: display names with commas must be quoted
desap [repair] address #5: a valid syntax says nothing about whether the mailbox exists
desap [repair] address #6: header lines must be folded under 998 characters
desap [repair] address #7: the local part is case-sensitive by spec but almost never in
desap [note] address #8: internationalized addresses need SMTPUTF8 support end to end
desap [note] address #9: plus addressing (user+tag) is supported by many providers bu
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

desap only handles tlsrpt assay for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
