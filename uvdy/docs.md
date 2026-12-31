# macab

I wrote macab after the third time backport rubric in version strings broke a release; it is one TypeScript file.

macab - backport rubric for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Motivation

It is easy to assume this is solved. It is not: build metadata after + is ignored for precedence, while pre-release versions sort before the release with the same core version.

## Running it

```sh
npx macab sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- Leading zeros in numeric fields are invalid.
- A leading v is common in tags but not part of the semver grammar.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:gomyx/z
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. A leading v is common in tags but not part of the semver grammar. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
macab [pass] version #1: build metadata after + is ignored for precedence
macab [note] version #2: pre-release versions sort before the release with the same c
macab [pass] version #3: numeric pre-release identifiers compare numerically, others 
macab [note] version #4: leading zeros in numeric fields are invalid
macab [repair] version #5: a leading v is common in tags but not part of the semver gra
macab [pass] version #6: caret ranges treat 0.x versions differently from 1.x and abo
macab [note] version #7: build metadata after + is ignored for precedence
macab [repair] version #8: pre-release versions sort before the release with the same c
macab [note] version #9: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

macab only handles backport rubric for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
