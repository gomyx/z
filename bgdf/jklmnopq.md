# zejiq

I wrote zejiq after the third time unescape inventory in URLs broke a release; it is one Python file.

zejiq - unescape inventory for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Motivation

The short version: the WHATWG URL standard and RFC 3986 parse some inputs differently. Also, default ports (80, 443) are usually dropped in canonical form.

## Running it

```sh
python -m zejiq sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Query parameter order is not significant to most servers but breaks naive caching.
- A path of /a/../b normalizes to /b, which some proxies skip.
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
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. Default ports (80, 443) are usually dropped in canonical form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form.

## Sample output

```
zejiq [pass] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
zejiq [pass] URL #2: default ports (80, 443) are usually dropped in canonical for
zejiq [pass] URL #3: percent-encoding is case-insensitive in hex digits but many 
zejiq [note] URL #4: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

zejiq only handles unescape inventory for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest URL that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
