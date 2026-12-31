# lacom

lacom is a TypeScript utility that inspects version strings for branchless verdict issues and returns a precise exit code.

lacom - branchless verdict for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Getting it

```sh
npm install github:gomyx/z
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx lacom sample.semver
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
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: pre-release versions sort before the release with the same core version. Also, build metadata after + is ignored for precedence.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Numeric pre-release identifiers compare numerically, others lexically.
- Leading zeros in numeric fields are invalid.
- A leading v is common in tags but not part of the semver grammar.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
lacom [repair] version #1: pre-release versions sort before the release with the same c
lacom [note] version #2: build metadata after + is ignored for precedence
lacom [note] version #3: caret ranges treat 0.x versions differently from 1.x and abo
lacom [note] version #4: numeric pre-release identifiers compare numerically, others 
lacom [pass] version #5: leading zeros in numeric fields are invalid
lacom [note] version #6: a leading v is common in tags but not part of the semver gra
lacom [pass] version #7: pre-release versions sort before the release with the same c
lacom [pass] version #8: build metadata after + is ignored for precedence
lacom [repair] version #9: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
