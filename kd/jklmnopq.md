# suvej

suvej checks URLs for iri listing problems and prints a short, stable report you can diff in CI.

suvej - iri listing for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Motivation

The short version: the WHATWG URL standard and RFC 3986 parse some inputs differently. Also, default ports (80, 443) are usually dropped in canonical form.

## Running it

```sh
python -m suvej sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Query parameter order is not significant to most servers but breaks naive caching.

## Getting it

```sh
pip install git+https://github.com/gomyx/z
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N URLs |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form.

## Sample output

```
suvej [pass] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
suvej [repair] URL #2: default ports (80, 443) are usually dropped in canonical for
suvej [repair] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
suvej [repair] URL #4: percent-encoding is case-insensitive in hex digits but many 
suvej [note] URL #5: query parameter order is not significant to most servers but
suvej [repair] URL #6: internationalized domain names are compared in punycode form
suvej [note] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

suvej only handles iri listing for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
