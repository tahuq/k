# suvud

Use suvud when you want tar map on archives to fail loudly in CI instead of quietly in production.

Tar map checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/k/releases) and [wiki](https://github.com/tahuq/k/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/k
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m suvud sample.zip
```

From code:

```python
from main import run

code = run(["--apply", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N entrys |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |

## The problem

Edge cases drive this project. Example one: a small archive can expand to a huge size (decompression bombs). Example two: timestamps in zip have two-second resolution and no time zone.

## Checks

- Tar stores Unix permissions and owners that zip usually does not.
- Entries with ../ in the name can write outside the target directory (zip slip).
- The central directory at the end of a zip is the authoritative index.
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Common questions

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

A small archive can expand to a huge size (decompression bombs). Timestamps in zip have two-second resolution and no time zone. Tar stores Unix permissions and owners that zip usually does not. Entries with ../ in the name can write outside the target directory (zip slip). The central directory at the end of a zip is the authoritative index. ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Example run

```
[OK] suvud entry=1 a small archive can expand to a huge size (decompression bom
[WARN] suvud entry=2 timestamps in zip have two-second resolution and no time zon
[OK] suvud entry=3 tar stores Unix permissions and owners that zip usually does
[OK] suvud entry=4 entries with ../ in the name can write outside the target di
[FIXABLE] suvud entry=5 the central directory at the end of a zip is the authoritati
[OK] suvud entry=6 ZIP file names have no fixed encoding unless the UTF-8 flag 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
