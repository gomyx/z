# ruqez

ruqez checks version strings for monotonic layout problems and prints a short, stable report you can diff in CI.

ruqez - monotonic layout for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Motivation

Background. Numeric pre-release identifiers compare numerically, others lexically. On top of that, a leading v is common in tags but not part of the semver grammar.

## Getting it

```sh
npm install github:gomyx/z
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx ruqez sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Build metadata after + is ignored for precedence.
- Leading zeros in numeric fields are invalid.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Questions

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version.

## Sample output

```
ruqez [pass] version #1: numeric pre-release identifiers compare numerically, others 
ruqez [repair] version #2: a leading v is common in tags but not part of the semver gra
ruqez [pass] version #3: build metadata after + is ignored for precedence
ruqez [repair] version #4: leading zeros in numeric fields are invalid
ruqez [note] version #5: caret ranges treat 0.x versions differently from 1.x and abo
ruqez [pass] version #6: pre-release versions sort before the release with the same c
ruqez [note] version #7: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

ruqez only handles monotonic layout for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
