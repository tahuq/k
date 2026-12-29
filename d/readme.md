# teqim

A tiny Python checker: lens diff for image metadata, readable in one sitting.

Lens diff checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/k/releases) and [wiki](https://github.com/tahuq/k/wiki)

## Quick start

```sh
python -m teqim sample.exif
```

From code:

```python
from main import run

code = run(["--apply", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

GPS coordinates in EXIF are rationals in degrees, minutes and seconds. That alone justifies a check. Add the fact that metadata can leak location and device details when images are shared.

## Setup

```sh
pip install git+https://github.com/tahuq/k
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Resizing tools often drop metadata silently.
- EXIF orientation means stored pixels may be rotated relative to display.
- XMP and IPTC can hold conflicting values for the same field.
- EXIF date-times have no time zone unless the offset tags are present.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N tags |
| `--no-output` | only the exit status matters |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Does it touch the original image metadata?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads tags incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

GPS coordinates in EXIF are rationals in degrees, minutes and seconds. Metadata can leak location and device details when images are shared. Resizing tools often drop metadata silently. EXIF orientation means stored pixels may be rotated relative to display. XMP and IPTC can hold conflicting values for the same field. EXIF date-times have no time zone unless the offset tags are present.

## Example run

```
[OK] teqim tag=1 GPS coordinates in EXIF are rationals in degrees, minutes an
[FIXABLE] teqim tag=2 metadata can leak location and device details when images ar
[WARN] teqim tag=3 resizing tools often drop metadata silently
[OK] teqim tag=4 EXIF orientation means stored pixels may be rotated relative
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

teqim only handles lens diff for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
