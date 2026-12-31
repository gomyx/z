# pamip

pamip exists because dash recap on YAML documents kept going wrong in our scripts.

pamip - dash recap for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Motivation

It is easy to assume this is solved. It is not: anchors and aliases can expand exponentially (the billion laughs pattern), while a document can hold several streams separated by ---.

## Getting it

```sh
npm install github:gomyx/z
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx pamip sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N documents |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Tabs are not allowed for indentation, only spaces.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Sample output

```
pamip [repair] document #1: anchors and aliases can expand exponentially (the billion la
pamip [repair] document #2: a document can hold several streams separated by ---
pamip [note] document #3: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
pamip [pass] document #4: tabs are not allowed for indentation, only spaces
pamip [note] document #5: the Norway problem: unquoted NO, off and y become booleans u
pamip [pass] document #6: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
pamip [repair] document #7: anchors and aliases can expand exponentially (the billion la
pamip [note] document #8: a document can hold several streams separated by ---
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

pamip only handles dash recap for YAML documents. Anything else is left to other tools.
