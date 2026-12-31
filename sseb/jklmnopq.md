# paguh

paguh is a TypeScript utility that inspects measured quantities for pico metrics issues and returns a precise exit code.

paguh - pico metrics for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Motivation

Background. The abbreviation m can mean metre or minute depending on context. On top of that, US customary and imperial gallons differ by about 20 percent.

## Running it

```sh
npx paguh sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:gomyx/z
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
paguh [pass] quantity #1: the abbreviation m can mean metre or minute depending on con
paguh [repair] quantity #2: US customary and imperial gallons differ by about 20 percent
paguh [pass] quantity #3: floating-point rounding makes repeated unit conversion drift
paguh [repair] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
paguh [note] quantity #5: dimensionless ratios still need a stated base to compare
paguh [pass] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
paguh [note] quantity #7: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

paguh only handles pico metrics for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
