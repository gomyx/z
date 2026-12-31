# rugek

rugek checks TLS certificates for validity sweep problems and prints a short, stable report you can diff in CI.

rugek - validity sweep for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/z
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m rugek sample.tls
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
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N certificates |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. Clock skew on a client makes a fresh certificate look not-yet-valid. On top of that, intermediate certificates must be sent by the server; clients rarely fetch them.

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Wildcards cover exactly one label, not sub-subdomains.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first. Wildcards cover exactly one label, not sub-subdomains. The subject CN is ignored by modern clients when a SAN extension is present. Public certificate lifetimes are capped and keep getting shorter.

## Sample output

```
rugek [note] certificate #1: clock skew on a client makes a fresh certificate look not-ye
rugek [repair] certificate #2: intermediate certificates must be sent by the server; client
rugek [note] certificate #3: PEM bundles can hold certificates in any order, but servers 
rugek [pass] certificate #4: wildcards cover exactly one label, not sub-subdomains
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

rugek only handles validity sweep for TLS certificates. Anything else is left to other tools.
