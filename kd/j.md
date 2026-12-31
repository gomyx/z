# veran

I wrote veran after the third time expires grade in dates and durations broke a release; it is one TypeScript file.

veran - expires grade for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Getting it

```sh
npm install github:gomyx/z
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx veran sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N timestamps |

## Motivation

The short version: time zone abbreviations like CST are ambiguous across regions. Also, leap seconds exist in UTC but most systems ignore them.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Adding a month to January 31 has no single right answer.
- The IANA time zone database changes several times a year.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Questions

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
veran [note] timestamp #1: time zone abbreviations like CST are ambiguous across region
veran [pass] timestamp #2: leap seconds exist in UTC but most systems ignore them
veran [repair] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
veran [pass] timestamp #4: adding a month to January 31 has no single right answer
veran [repair] timestamp #5: the IANA time zone database changes several times a year
veran [pass] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
veran [repair] timestamp #7: time zone abbreviations like CST are ambiguous across region
veran [note] timestamp #8: leap seconds exist in UTC but most systems ignore them
veran [pass] timestamp #9: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
