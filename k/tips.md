# refar

refar checks URLs for opaque review problems and prints a short, stable report you can diff in CI.

refar - opaque review for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Motivation

Background. Query parameter order is not significant to most servers but breaks naive caching. On top of that, a path of /a/../b normalizes to /b, which some proxies skip.

## Running it

```sh
python -m refar sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Internationalized domain names are compared in punycode form.

## Getting it

```sh
pip install git+https://github.com/gomyx/z
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
refar [pass] URL #1: query parameter order is not significant to most servers but
refar [note] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
refar [pass] URL #3: default ports (80, 443) are usually dropped in canonical for
refar [note] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
refar [pass] URL #5: internationalized domain names are compared in punycode form
refar [repair] URL #6: percent-encoding is case-insensitive in hex digits but many 
refar [repair] URL #7: query parameter order is not significant to most servers but
refar [pass] URL #8: a path of /a/../b normalizes to /b, which some proxies skip
refar [repair] URL #9: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

refar only handles opaque review for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
