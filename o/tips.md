# qoqot

I wrote qoqot after the third time minorbump findings in version strings broke a release; it is one TypeScript file.

qoqot - minorbump findings for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Getting it

```sh
npm install github:gomyx/z
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx qoqot sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N versions |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: numeric pre-release identifiers compare numerically, others lexically. Also, a leading v is common in tags but not part of the semver grammar.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Pre-release versions sort before the release with the same core version.
- Leading zeros in numeric fields are invalid.
- Build metadata after + is ignored for precedence.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence.

## Sample output

```
qoqot [note] version #1: numeric pre-release identifiers compare numerically, others 
qoqot [pass] version #2: a leading v is common in tags but not part of the semver gra
qoqot [note] version #3: caret ranges treat 0.x versions differently from 1.x and abo
qoqot [repair] version #4: pre-release versions sort before the release with the same c
qoqot [repair] version #5: leading zeros in numeric fields are invalid
qoqot [repair] version #6: build metadata after + is ignored for precedence
qoqot [note] version #7: numeric pre-release identifiers compare numerically, others 
qoqot [note] version #8: a leading v is common in tags but not part of the semver gra
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

qoqot only handles minorbump findings for version strings. Anything else is left to other tools.
