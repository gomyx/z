# daxic

daxic is a Python utility that inspects TOML files for tablearr glance issues and returns a precise exit code.

daxic - tablearr glance for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/z
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m daxic sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N tables |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Motivation

It is easy to assume this is solved. It is not: arrays of tables ([[x]]) and plain arrays look similar but behave differently, while local date-times carry no offset and are easy to misread as UTC.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- Inline tables cannot span multiple lines in TOML 1.0.
- Integers are 64-bit, so larger values must be strings.
- A table cannot be defined twice, even with the same keys.

## Questions

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys.

## Sample output

```
daxic [note] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
daxic [note] table #2: local date-times carry no offset and are easy to misread as 
daxic [note] table #3: dotted keys and table headers can define the same table in c
daxic [note] table #4: inline tables cannot span multiple lines in TOML 1.0
daxic [note] table #5: integers are 64-bit, so larger values must be strings
daxic [note] table #6: a table cannot be defined twice, even with the same keys
daxic [pass] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
daxic [pass] table #8: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
