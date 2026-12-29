# romur

romur exists because escape guard on INI and config files kept going wrong in our scripts.

Escape guard checks for INI and config files (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/k/releases) and [wiki](https://github.com/tahuq/k/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/k
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m romur sample.ini
```

From code:

```python
from main import run

code = run(["--apply", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |

## The problem

What goes wrong in practice: keys outside any section are accepted by some parsers and rejected by others; and separately, section names may or may not be case-sensitive.

## Checks

- Repeated keys either override, append or raise, depending on the library.
- Line continuation with leading whitespace is a Python configparser feature.
- Inline comments after a value are part of the value for some parsers.
- There is no INI standard; every parser picks its own comment and escape rules.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original INI and config files?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads settings incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Open an issue with the smallest setting that shows the problem.

## Reference

Keys outside any section are accepted by some parsers and rejected by others. Section names may or may not be case-sensitive. Repeated keys either override, append or raise, depending on the library. Line continuation with leading whitespace is a Python configparser feature. Inline comments after a value are part of the value for some parsers. There is no INI standard; every parser picks its own comment and escape rules.

## Example run

```
[WARN] romur setting=1 keys outside any section are accepted by some parsers and re
[OK] romur setting=2 section names may or may not be case-sensitive
[FIXABLE] romur setting=3 repeated keys either override, append or raise, depending on
[WARN] romur setting=4 line continuation with leading whitespace is a Python config
[OK] romur setting=5 inline comments after a value are part of the value for some
[FIXABLE] romur setting=6 there is no INI standard; every parser picks its own comment
[WARN] romur setting=7 keys outside any section are accepted by some parsers and re
[FIXABLE] romur setting=8 section names may or may not be case-sensitive
[WARN] romur setting=9 repeated keys either override, append or raise, depending on
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
