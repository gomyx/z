# gerad

gerad is a Python utility that inspects color values for tint overview issues and returns a precise exit code.

gerad - tint overview for color values, in Python


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Motivation

The short version: alpha may be written as 0-1 or as a percentage. Also, named CSS colors differ slightly from X11 names with the same spelling.

## Running it

```sh
python -m gerad sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- WCAG contrast uses relative luminance, not perceived lightness.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Getting it

```sh
pip install git+https://github.com/gomyx/z
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N colors |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
gerad [note] color #1: alpha may be written as 0-1 or as a percentage
gerad [note] color #2: named CSS colors differ slightly from X11 names with the sam
gerad [note] color #3: sRGB values are gamma-encoded, so averaging them darkens the
gerad [note] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
gerad [pass] color #5: WCAG contrast uses relative luminance, not perceived lightne
gerad [repair] color #6: hex colors come in 3, 4, 6 and 8 digit forms
gerad [repair] color #7: alpha may be written as 0-1 or as a percentage
gerad [note] color #8: named CSS colors differ slightly from X11 names with the sam
gerad [repair] color #9: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

gerad only handles tint overview for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
