# wapah

I wrote wapah after the third time iccprofile outline in color values broke a release; it is one Python file.

wapah - iccprofile outline for color values, in Python


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Motivation

Background. Named CSS colors differ slightly from X11 names with the same spelling. On top of that, sRGB values are gamma-encoded, so averaging them darkens the result.

## Running it

```sh
python -m wapah sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Alpha may be written as 0-1 or as a percentage.
- WCAG contrast uses relative luminance, not perceived lightness.

## Getting it

```sh
pip install git+https://github.com/gomyx/z
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N colors |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
wapah [repair] color #1: named CSS colors differ slightly from X11 names with the sam
wapah [repair] color #2: sRGB values are gamma-encoded, so averaging them darkens the
wapah [repair] color #3: hex colors come in 3, 4, 6 and 8 digit forms
wapah [repair] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
wapah [pass] color #5: alpha may be written as 0-1 or as a percentage
wapah [pass] color #6: WCAG contrast uses relative luminance, not perceived lightne
wapah [repair] color #7: named CSS colors differ slightly from X11 names with the sam
wapah [note] color #8: sRGB values are gamma-encoded, so averaging them darkens the
wapah [repair] color #9: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

wapah only handles iccprofile outline for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
