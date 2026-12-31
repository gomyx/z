# doluz

I wrote doluz after the third time spamtrap baseline in email addresses and headers broke a release; it is one Python file.

doluz - spamtrap baseline for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Motivation

It is easy to assume this is solved. It is not: header lines must be folded under 998 characters, while the local part is case-sensitive by spec but almost never in practice.

## Running it

```sh
python -m doluz sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Display names with commas must be quoted.
- Plus addressing (user+tag) is supported by many providers but not all.
- A valid syntax says nothing about whether the mailbox exists.
- Internationalized addresses need SMTPUTF8 support end to end.

## Getting it

```sh
pip install git+https://github.com/gomyx/z
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N addresss |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
doluz [pass] address #1: header lines must be folded under 998 characters
doluz [note] address #2: the local part is case-sensitive by spec but almost never in
doluz [repair] address #3: display names with commas must be quoted
doluz [repair] address #4: plus addressing (user+tag) is supported by many providers bu
doluz [note] address #5: a valid syntax says nothing about whether the mailbox exists
doluz [note] address #6: internationalized addresses need SMTPUTF8 support end to end
doluz [repair] address #7: header lines must be folded under 998 characters
doluz [pass] address #8: the local part is case-sensitive by spec but almost never in
doluz [note] address #9: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

doluz only handles spamtrap baseline for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
