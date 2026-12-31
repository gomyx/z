# tepur

I wrote tepur after the third time loxodrome sweep in geographic coordinates broke a release; it is one Python file.

tepur - loxodrome sweep for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Running it

```sh
python -m tepur sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: distance on a sphere is not Euclidean; haversine is the usual approximation, while polygons that cross the antimeridian need special handling.

## Getting it

```sh
pip install git+https://github.com/gomyx/z
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Ring winding order matters in GeoJSON RFC 7946.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling. Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
tepur [pass] point #1: distance on a sphere is not Euclidean; haversine is the usua
tepur [pass] point #2: polygons that cross the antimeridian need special handling
tepur [repair] point #3: degrees-minutes-seconds strings use several symbol conventio
tepur [pass] point #4: WGS84 and web mercator coordinates look alike but are not in
tepur [note] point #5: ring winding order matters in GeoJSON RFC 7946
tepur [note] point #6: GeoJSON puts longitude before latitude, the reverse of most 
tepur [pass] point #7: distance on a sphere is not Euclidean; haversine is the usua
tepur [repair] point #8: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
