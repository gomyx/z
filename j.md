# filuw

filuw is a TypeScript utility that inspects YAML documents for snake health issues and returns a precise exit code.

filuw - snake health for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Motivation

The short version: a document can hold several streams separated by ---. Also, tabs are not allowed for indentation, only spaces.

## Running it

```sh
npx filuw sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Getting it

```sh
npm install github:gomyx/z
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N documents |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

A document can hold several streams separated by ---. Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Anchors and aliases can expand exponentially (the billion laughs pattern). Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Sample output

```
filuw [pass] document #1: a document can hold several streams separated by ---
filuw [pass] document #2: tabs are not allowed for indentation, only spaces
filuw [repair] document #3: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
filuw [pass] document #4: anchors and aliases can expand exponentially (the billion la
filuw [repair] document #5: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
filuw [repair] document #6: the Norway problem: unquoted NO, off and y become booleans u
filuw [repair] document #7: a document can hold several streams separated by ---
filuw [pass] document #8: tabs are not allowed for indentation, only spaces
filuw [note] document #9: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

filuw only handles snake health for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
