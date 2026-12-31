# foret

foret exists because lch lineage on color values kept going wrong in our scripts.

foret - lch lineage for color values, in Python


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/z
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m foret sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. HSL lightness is not perceptually uniform; OKLCH is closer. On top of that, WCAG contrast uses relative luminance, not perceived lightness.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Questions

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
foret [repair] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
foret [repair] color #2: WCAG contrast uses relative luminance, not perceived lightne
foret [note] color #3: alpha may be written as 0-1 or as a percentage
foret [note] color #4: sRGB values are gamma-encoded, so averaging them darkens the
foret [pass] color #5: hex colors come in 3, 4, 6 and 8 digit forms
foret [note] color #6: named CSS colors differ slightly from X11 names with the sam
foret [pass] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
foret [repair] color #8: WCAG contrast uses relative luminance, not perceived lightne
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

foret only handles lch lineage for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
