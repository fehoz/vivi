# pohoh

pohoh checks TLS certificates for keystore quota problems and prints a short, stable report you can diff in CI.

pohoh - keystore quota for TLS certificates, in Python


## Links

- [Releases](https://github.com/fehoz/vivi/releases) and [wiki](https://github.com/fehoz/vivi/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/vivi
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m pohoh sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: clock skew on a client makes a fresh certificate look not-yet-valid. Also, wildcards cover exactly one label, not sub-subdomains.

## What it catches

- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Public certificate lifetimes are capped and keep getting shorter.
- The subject CN is ignored by modern clients when a SAN extension is present.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. Wildcards cover exactly one label, not sub-subdomains. Intermediate certificates must be sent by the server; clients rarely fetch them. Public certificate lifetimes are capped and keep getting shorter. The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first.

## Sample output

```
pohoh [note] certificate #1: clock skew on a client makes a fresh certificate look not-ye
pohoh [repair] certificate #2: wildcards cover exactly one label, not sub-subdomains
pohoh [repair] certificate #3: intermediate certificates must be sent by the server; client
pohoh [note] certificate #4: public certificate lifetimes are capped and keep getting sho
pohoh [repair] certificate #5: the subject CN is ignored by modern clients when a SAN exten
pohoh [note] certificate #6: PEM bundles can hold certificates in any order, but servers 
pohoh [repair] certificate #7: clock skew on a client makes a fresh certificate look not-ye
pohoh [repair] certificate #8: wildcards cover exactly one label, not sub-subdomains
pohoh [repair] certificate #9: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
