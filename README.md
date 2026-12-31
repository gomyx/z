# piwah

I wrote piwah after the third time feature tally in version strings broke a release; it is one TypeScript file.

piwah - feature tally for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Running it

```sh
npx piwah sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Caret ranges treat 0.x versions differently from 1.x and above. On top of that, build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:gomyx/z
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Leading zeros in numeric fields are invalid.
- Numeric pre-release identifiers compare numerically, others lexically.
- Pre-release versions sort before the release with the same core version.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
piwah [note] version #1: caret ranges treat 0.x versions differently from 1.x and abo
piwah [pass] version #2: build metadata after + is ignored for precedence
piwah [pass] version #3: leading zeros in numeric fields are invalid
piwah [pass] version #4: numeric pre-release identifiers compare numerically, others 
piwah [repair] version #5: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

piwah only handles feature tally for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
