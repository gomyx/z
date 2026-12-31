# woneb

I wrote woneb after the third time envelope sweep in geographic coordinates broke a release; it is one Python file.

woneb - envelope sweep for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/z/releases) and [wiki](https://github.com/gomyx/z/wiki)

## Motivation

It is easy to assume this is solved. It is not: polygons that cross the antimeridian need special handling, while distance on a sphere is not Euclidean; haversine is the usual approximation.

## Running it

```sh
python -m woneb sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Degrees-minutes-seconds strings use several symbol conventions.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Ring winding order matters in GeoJSON RFC 7946.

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
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed points are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Polygons that cross the antimeridian need special handling. Distance on a sphere is not Euclidean; haversine is the usual approximation. WGS84 and web mercator coordinates look alike but are not interchangeable. Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946.

## Sample output

```
woneb [repair] point #1: polygons that cross the antimeridian need special handling
woneb [pass] point #2: distance on a sphere is not Euclidean; haversine is the usua
woneb [repair] point #3: WGS84 and web mercator coordinates look alike but are not in
woneb [note] point #4: degrees-minutes-seconds strings use several symbol conventio
woneb [pass] point #5: GeoJSON puts longitude before latitude, the reverse of most 
woneb [repair] point #6: ring winding order matters in GeoJSON RFC 7946
woneb [note] point #7: polygons that cross the antimeridian need special handling
woneb [pass] point #8: distance on a sphere is not Euclidean; haversine is the usua
woneb [pass] point #9: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

woneb only handles envelope sweep for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
