# zujut

zujut checks color values for primaries rubric problems and prints a short, stable report you can diff in CI.

zujut - primaries rubric for color values, in Python


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/z
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m zujut sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Motivation

The short version: HSL lightness is not perceptually uniform; OKLCH is closer. Also, sRGB values are gamma-encoded, so averaging them darkens the result.

## What it catches

- WCAG contrast uses relative luminance, not perceived lightness.
- Alpha may be written as 0-1 or as a percentage.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
zujut [note] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
zujut [pass] color #2: sRGB values are gamma-encoded, so averaging them darkens the
zujut [repair] color #3: WCAG contrast uses relative luminance, not perceived lightne
zujut [note] color #4: alpha may be written as 0-1 or as a percentage
zujut [note] color #5: hex colors come in 3, 4, 6 and 8 digit forms
zujut [pass] color #6: named CSS colors differ slightly from X11 names with the sam
zujut [note] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

zujut only handles primaries rubric for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
