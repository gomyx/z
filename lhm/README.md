# kojob

kojob exists because lunar catalog on dates and durations kept going wrong in our scripts.

kojob - lunar catalog for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Motivation

Background. ISO 8601 allows week dates and ordinal dates as well as calendar dates. On top of that, time zone abbreviations like CST are ambiguous across regions.

## Running it

```sh
npx kojob sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The IANA time zone database changes several times a year.
- Leap seconds exist in UTC but most systems ignore them.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:gomyx/z
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N timestamps |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer.

## Sample output

```
kojob [pass] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
kojob [repair] timestamp #2: time zone abbreviations like CST are ambiguous across region
kojob [pass] timestamp #3: the IANA time zone database changes several times a year
kojob [repair] timestamp #4: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

kojob only handles lunar catalog for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest timestamp that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
