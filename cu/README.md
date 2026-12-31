# xedop

xedop is a TypeScript utility that inspects measured quantities for ohm sweep issues and returns a precise exit code.

xedop - ohm sweep for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Motivation

It is easy to assume this is solved. It is not: dimensionless ratios still need a stated base to compare, while US customary and imperial gallons differ by about 20 percent.

## Running it

```sh
npx xedop sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- Floating-point rounding makes repeated unit conversion drift.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Getting it

```sh
npm install github:gomyx/z
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N quantitys |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
xedop [repair] quantity #1: dimensionless ratios still need a stated base to compare
xedop [repair] quantity #2: US customary and imperial gallons differ by about 20 percent
xedop [repair] quantity #3: the abbreviation m can mean metre or minute depending on con
xedop [pass] quantity #4: floating-point rounding makes repeated unit conversion drift
xedop [repair] quantity #5: kB means 1000 bytes and KiB means 1024, and tools mix them f
xedop [pass] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
xedop [pass] quantity #7: dimensionless ratios still need a stated base to compare
xedop [repair] quantity #8: US customary and imperial gallons differ by about 20 percent
xedop [pass] quantity #9: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
