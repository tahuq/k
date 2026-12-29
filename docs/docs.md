# qabas

Use qabas when you want bomb summary on archives to fail loudly in CI instead of quietly in production.

Bomb summary checks for archives (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/k/releases) and [wiki](https://github.com/tahuq/k/wiki)

## Quick start

```sh
python -m qabas sample.zip
```

From code:

```python
from main import run

code = run(["--json", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: timestamps in zip have two-second resolution and no time zone; and separately, entries with ../ in the name can write outside the target directory (zip slip).

## Setup

```sh
pip install git+https://github.com/tahuq/k
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Tar stores Unix permissions and owners that zip usually does not.
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.
- The central directory at the end of a zip is the authoritative index.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N entrys |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Large inputs?**
It reads entrys incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Timestamps in zip have two-second resolution and no time zone. Entries with ../ in the name can write outside the target directory (zip slip). Tar stores Unix permissions and owners that zip usually does not. ZIP file names have no fixed encoding unless the UTF-8 flag is set. The central directory at the end of a zip is the authoritative index. A small archive can expand to a huge size (decompression bombs).

## Example run

```
[OK] qabas entry=1 timestamps in zip have two-second resolution and no time zon
[FIXABLE] qabas entry=2 entries with ../ in the name can write outside the target di
[FIXABLE] qabas entry=3 tar stores Unix permissions and owners that zip usually does
[FIXABLE] qabas entry=4 ZIP file names have no fixed encoding unless the UTF-8 flag 
[WARN] qabas entry=5 the central directory at the end of a zip is the authoritati
[OK] qabas entry=6 a small archive can expand to a huge size (decompression bom
[OK] qabas entry=7 timestamps in zip have two-second resolution and no time zon
[FIXABLE] qabas entry=8 entries with ../ in the name can write outside the target di
[OK] qabas entry=9 tar stores Unix permissions and owners that zip usually does
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
