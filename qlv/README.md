# bubax

bubax is a Python utility that inspects geographic coordinates for orthodrome recap issues and returns a precise exit code.

bubax - orthodrome recap for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Motivation

Background. WGS84 and web mercator coordinates look alike but are not interchangeable. On top of that, degrees-minutes-seconds strings use several symbol conventions.

## Running it

```sh
python -m bubax sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Polygons that cross the antimeridian need special handling.
- Ring winding order matters in GeoJSON RFC 7946.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Getting it

```sh
pip install git+https://github.com/gomyx/z
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N points |

## Known gaps

Malformed points are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

WGS84 and web mercator coordinates look alike but are not interchangeable. Degrees-minutes-seconds strings use several symbol conventions. Polygons that cross the antimeridian need special handling. Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps. Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Sample output

```
bubax [repair] point #1: WGS84 and web mercator coordinates look alike but are not in
bubax [repair] point #2: degrees-minutes-seconds strings use several symbol conventio
bubax [note] point #3: polygons that cross the antimeridian need special handling
bubax [pass] point #4: ring winding order matters in GeoJSON RFC 7946
bubax [note] point #5: GeoJSON puts longitude before latitude, the reverse of most 
bubax [repair] point #6: distance on a sphere is not Euclidean; haversine is the usua
bubax [note] point #7: WGS84 and web mercator coordinates look alike but are not in
bubax [pass] point #8: degrees-minutes-seconds strings use several symbol conventio
bubax [pass] point #9: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

bubax only handles orthodrome recap for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
