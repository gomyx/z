# gisiz

gisiz exists because calendar findings on dates and durations kept going wrong in our scripts.

gisiz - calendar findings for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Motivation

It is easy to assume this is solved. It is not: time zone abbreviations like CST are ambiguous across regions, while leap seconds exist in UTC but most systems ignore them.

## Getting it

```sh
npm install github:gomyx/z
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx gisiz sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N timestamps |

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- Adding a month to January 31 has no single right answer.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year.

## Sample output

```
gisiz [note] timestamp #1: time zone abbreviations like CST are ambiguous across region
gisiz [repair] timestamp #2: leap seconds exist in UTC but most systems ignore them
gisiz [repair] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
gisiz [repair] timestamp #4: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

gisiz only handles calendar findings for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
