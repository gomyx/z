# wumaz

wumaz checks TOML files for underscore catalog problems and prints a short, stable report you can diff in CI.

wumaz - underscore catalog for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Motivation

The short version: integers are 64-bit, so larger values must be strings. Also, arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Running it

```sh
python -m wumaz sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- A table cannot be defined twice, even with the same keys.
- Dotted keys and table headers can define the same table in conflicting ways.
- Inline tables cannot span multiple lines in TOML 1.0.

## Getting it

```sh
pip install git+https://github.com/gomyx/z
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N tables |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0.

## Sample output

```
wumaz [pass] table #1: integers are 64-bit, so larger values must be strings
wumaz [repair] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
wumaz [note] table #3: local date-times carry no offset and are easy to misread as 
wumaz [note] table #4: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

wumaz only handles underscore catalog for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest table that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
