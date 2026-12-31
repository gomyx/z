# lutep

lutep is a Python utility that inspects URLs for unescape sweep issues and returns a precise exit code.

lutep - unescape sweep for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Running it

```sh
python -m lutep sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: percent-encoding is case-insensitive in hex digits but many tools compare bytes, while a path of /a/../b normalizes to /b, which some proxies skip.

## Getting it

```sh
pip install git+https://github.com/gomyx/z
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Internationalized domain names are compared in punycode form.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Default ports (80, 443) are usually dropped in canonical form.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N URLs |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Default ports (80, 443) are usually dropped in canonical form. Query parameter order is not significant to most servers but breaks naive caching.

## Sample output

```
lutep [note] URL #1: percent-encoding is case-insensitive in hex digits but many 
lutep [note] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
lutep [pass] URL #3: internationalized domain names are compared in punycode form
lutep [note] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

lutep only handles unescape sweep for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
