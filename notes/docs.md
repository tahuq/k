# bahup

bahup validates image metadata for thumb count and reports problems in a stable, sortable format.

Thumb count checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/k/releases) and [wiki](https://github.com/tahuq/k/wiki)

## The problem

What goes wrong in practice: GPS coordinates in EXIF are rationals in degrees, minutes and seconds; and separately, resizing tools often drop metadata silently.

## Setup

```sh
pip install git+https://github.com/tahuq/k
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m bahup sample.exif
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
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N tags |
| `--stop` | halt after the first failing check |

## Checks

- EXIF orientation means stored pixels may be rotated relative to display.
- Metadata can leak location and device details when images are shared.
- EXIF date-times have no time zone unless the offset tags are present.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original image metadata?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

No automatic repair of broken tags; they are listed instead.

## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

GPS coordinates in EXIF are rationals in degrees, minutes and seconds. Resizing tools often drop metadata silently. EXIF orientation means stored pixels may be rotated relative to display. Metadata can leak location and device details when images are shared. EXIF date-times have no time zone unless the offset tags are present. XMP and IPTC can hold conflicting values for the same field.

## Example run

```
[OK] bahup tag=1 GPS coordinates in EXIF are rationals in degrees, minutes an
[WARN] bahup tag=2 resizing tools often drop metadata silently
[OK] bahup tag=3 EXIF orientation means stored pixels may be rotated relative
[WARN] bahup tag=4 metadata can leak location and device details when images ar
[FIXABLE] bahup tag=5 EXIF date-times have no time zone unless the offset tags are
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

bahup only handles thumb count for image metadata. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
