# wivan

wivan checks TLS certificates for stapling sweep problems and prints a short, stable report you can diff in CI.

wivan - stapling sweep for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Motivation

Background. PEM bundles can hold certificates in any order, but servers expect leaf first. On top of that, wildcards cover exactly one label, not sub-subdomains.

## Getting it

```sh
pip install git+https://github.com/gomyx/z
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m wivan sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N certificates |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Public certificate lifetimes are capped and keep getting shorter.
- Clock skew on a client makes a fresh certificate look not-yet-valid.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Questions

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

PEM bundles can hold certificates in any order, but servers expect leaf first. Wildcards cover exactly one label, not sub-subdomains. Intermediate certificates must be sent by the server; clients rarely fetch them. Public certificate lifetimes are capped and keep getting shorter. Clock skew on a client makes a fresh certificate look not-yet-valid. The subject CN is ignored by modern clients when a SAN extension is present.

## Sample output

```
wivan [pass] certificate #1: PEM bundles can hold certificates in any order, but servers 
wivan [pass] certificate #2: wildcards cover exactly one label, not sub-subdomains
wivan [pass] certificate #3: intermediate certificates must be sent by the server; client
wivan [note] certificate #4: public certificate lifetimes are capped and keep getting sho
wivan [pass] certificate #5: clock skew on a client makes a fresh certificate look not-ye
wivan [repair] certificate #6: the subject CN is ignored by modern clients when a SAN exten
wivan [repair] certificate #7: PEM bundles can hold certificates in any order, but servers 
wivan [pass] certificate #8: wildcards cover exactly one label, not sub-subdomains
wivan [note] certificate #9: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
