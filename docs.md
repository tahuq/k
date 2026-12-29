# vefat

vefat exists because altitude score on image metadata kept going wrong in our scripts.

Altitude score checks for image metadata (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/k/releases) and [wiki](https://github.com/tahuq/k/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/k
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m vefat sample.exif
```

From code:

```python
from main import run

code = run(["--apply", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |

## The problem

GPS coordinates in EXIF are rationals in degrees, minutes and seconds. That alone justifies a check. Add the fact that resizing tools often drop metadata silently.

## Checks

- EXIF date-times have no time zone unless the offset tags are present.
- Metadata can leak location and device details when images are shared.
- EXIF orientation means stored pixels may be rotated relative to display.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads tags incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

GPS coordinates in EXIF are rationals in degrees, minutes and seconds. Resizing tools often drop metadata silently. EXIF date-times have no time zone unless the offset tags are present. Metadata can leak location and device details when images are shared. EXIF orientation means stored pixels may be rotated relative to display. XMP and IPTC can hold conflicting values for the same field.

## Example run

```
[WARN] vefat tag=1 GPS coordinates in EXIF are rationals in degrees, minutes an
[FIXABLE] vefat tag=2 resizing tools often drop metadata silently
[WARN] vefat tag=3 EXIF date-times have no time zone unless the offset tags are
[WARN] vefat tag=4 metadata can leak location and device details when images ar
[OK] vefat tag=5 EXIF orientation means stored pixels may be rotated relative
[WARN] vefat tag=6 XMP and IPTC can hold conflicting values for the same field
[WARN] vefat tag=7 GPS coordinates in EXIF are rationals in degrees, minutes an
[OK] vefat tag=8 resizing tools often drop metadata silently
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
