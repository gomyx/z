# toraf

I wrote toraf after the third time lumen outline in measured quantities broke a release; it is one TypeScript file.

toraf - lumen outline for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Motivation

The short version: Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Also, dimensionless ratios still need a stated base to compare.

## Running it

```sh
npx toraf sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- The abbreviation m can mean metre or minute depending on context.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:gomyx/z
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
toraf [pass] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
toraf [note] quantity #2: dimensionless ratios still need a stated base to compare
toraf [repair] quantity #3: US customary and imperial gallons differ by about 20 percent
toraf [pass] quantity #4: the abbreviation m can mean metre or minute depending on con
toraf [pass] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
toraf [note] quantity #6: floating-point rounding makes repeated unit conversion drift
toraf [pass] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
toraf [repair] quantity #8: dimensionless ratios still need a stated base to compare
toraf [note] quantity #9: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
