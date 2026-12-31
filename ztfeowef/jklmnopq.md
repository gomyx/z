# bekuc

bekuc exists because gte verdict on version strings kept going wrong in our scripts.

bekuc - gte verdict for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Running it

```sh
npx bekuc sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: caret ranges treat 0.x versions differently from 1.x and above, while numeric pre-release identifiers compare numerically, others lexically.

## Getting it

```sh
npm install github:gomyx/z
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Build metadata after + is ignored for precedence.
- Leading zeros in numeric fields are invalid.
- Pre-release versions sort before the release with the same core version.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed versions are flagged, not repaired.

## Questions

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
bekuc [note] version #1: caret ranges treat 0.x versions differently from 1.x and abo
bekuc [repair] version #2: numeric pre-release identifiers compare numerically, others 
bekuc [note] version #3: build metadata after + is ignored for precedence
bekuc [note] version #4: leading zeros in numeric fields are invalid
bekuc [repair] version #5: pre-release versions sort before the release with the same c
bekuc [repair] version #6: a leading v is common in tags but not part of the semver gra
bekuc [note] version #7: caret ranges treat 0.x versions differently from 1.x and abo
bekuc [repair] version #8: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

bekuc only handles gte verdict for version strings. Anything else is left to other tools.
