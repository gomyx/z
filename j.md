# pujev

pujev is a TypeScript utility that inspects version strings for comparator triage issues and returns a precise exit code.

pujev - comparator triage for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Getting it

```sh
npm install github:gomyx/z
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx pujev sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |

## Motivation

It is easy to assume this is solved. It is not: leading zeros in numeric fields are invalid, while numeric pre-release identifiers compare numerically, others lexically.

## What it catches

- Pre-release versions sort before the release with the same core version.
- Build metadata after + is ignored for precedence.
- Caret ranges treat 0.x versions differently from 1.x and above.
- A leading v is common in tags but not part of the semver grammar.

## Questions

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically. Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
pujev [pass] version #1: leading zeros in numeric fields are invalid
pujev [note] version #2: numeric pre-release identifiers compare numerically, others 
pujev [note] version #3: pre-release versions sort before the release with the same c
pujev [pass] version #4: build metadata after + is ignored for precedence
pujev [repair] version #5: caret ranges treat 0.x versions differently from 1.x and abo
pujev [pass] version #6: a leading v is common in tags but not part of the semver gra
pujev [note] version #7: leading zeros in numeric fields are invalid
pujev [note] version #8: numeric pre-release identifiers compare numerically, others 
pujev [pass] version #9: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
