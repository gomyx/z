# zages

zages is a Python utility that inspects email addresses and headers for rbl measure issues and returns a precise exit code.

zages - rbl measure for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/z
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m zages sample.email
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
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N addresss |
| `--silent` | suppress output; rely on the exit code |

## Motivation

It is easy to assume this is solved. It is not: internationalized addresses need SMTPUTF8 support end to end, while header lines must be folded under 998 characters.

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- A valid syntax says nothing about whether the mailbox exists.
- The local part is case-sensitive by spec but almost never in practice.

## Questions

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted.

## Sample output

```
zages [repair] address #1: internationalized addresses need SMTPUTF8 support end to end
zages [repair] address #2: header lines must be folded under 998 characters
zages [note] address #3: plus addressing (user+tag) is supported by many providers bu
zages [note] address #4: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

zages only handles rbl measure for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
