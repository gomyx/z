# lokeh

lokeh checks version strings for constraint layout problems and prints a short, stable report you can diff in CI.

lokeh - constraint layout for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Running it

```sh
npx lokeh sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: pre-release versions sort before the release with the same core version, while build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:gomyx/z
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Leading zeros in numeric fields are invalid.
- A leading v is common in tags but not part of the semver grammar.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
lokeh [pass] version #1: pre-release versions sort before the release with the same c
lokeh [pass] version #2: build metadata after + is ignored for precedence
lokeh [repair] version #3: caret ranges treat 0.x versions differently from 1.x and abo
lokeh [pass] version #4: leading zeros in numeric fields are invalid
lokeh [note] version #5: a leading v is common in tags but not part of the semver gra
lokeh [pass] version #6: numeric pre-release identifiers compare numerically, others 
lokeh [repair] version #7: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

lokeh only handles constraint layout for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
