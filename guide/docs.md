# mibur

A tiny Python checker: copyright count for image metadata, readable in one sitting.

Copyright count checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/k/releases) and [wiki](https://github.com/tahuq/k/wiki)

## The problem

XMP and IPTC can hold conflicting values for the same field. That alone justifies a check. Add the fact that resizing tools often drop metadata silently.

## Setup

```sh
pip install git+https://github.com/tahuq/k
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m mibur sample.exif
```

From code:

```python
from main import run

code = run(["--json", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## Checks

- EXIF date-times have no time zone unless the offset tags are present.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- Metadata can leak location and device details when images are shared.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads tags incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original image metadata?**
Never. Fixes, if requested, go to a new file.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

XMP and IPTC can hold conflicting values for the same field. Resizing tools often drop metadata silently. EXIF date-times have no time zone unless the offset tags are present. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. Metadata can leak location and device details when images are shared. EXIF orientation means stored pixels may be rotated relative to display.

## Example run

```
[FIXABLE] mibur tag=1 XMP and IPTC can hold conflicting values for the same field
[OK] mibur tag=2 resizing tools often drop metadata silently
[WARN] mibur tag=3 EXIF date-times have no time zone unless the offset tags are
[FIXABLE] mibur tag=4 GPS coordinates in EXIF are rationals in degrees, minutes an
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

mibur only handles copyright count for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
