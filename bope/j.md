# poqug

poqug exists because inlinetab ranking on TOML files kept going wrong in our scripts.

poqug - inlinetab ranking for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Motivation

It is easy to assume this is solved. It is not: inline tables cannot span multiple lines in TOML 1.0, while local date-times carry no offset and are easy to misread as UTC.

## Running it

```sh
python -m poqug sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- A table cannot be defined twice, even with the same keys.

## Getting it

```sh
pip install git+https://github.com/gomyx/z
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings.

## Sample output

```
poqug [note] table #1: inline tables cannot span multiple lines in TOML 1.0
poqug [repair] table #2: local date-times carry no offset and are easy to misread as 
poqug [repair] table #3: dotted keys and table headers can define the same table in c
poqug [repair] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
poqug [repair] table #5: a table cannot be defined twice, even with the same keys
poqug [note] table #6: integers are 64-bit, so larger values must be strings
poqug [repair] table #7: inline tables cannot span multiple lines in TOML 1.0
poqug [repair] table #8: local date-times carry no offset and are easy to misread as 
poqug [note] table #9: dotted keys and table headers can define the same table in c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

poqug only handles inlinetab ranking for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
