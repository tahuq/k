# jomot

jomot exists because section stats on INI and config files kept going wrong in our scripts.

Section stats checks for INI and config files (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/k/releases) and [wiki](https://github.com/tahuq/k/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/k
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m jomot sample.ini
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
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N settings |
| `--stop` | halt after the first failing check |

## The problem

Keys outside any section are accepted by some parsers and rejected by others. That alone justifies a check. Add the fact that repeated keys either override, append or raise, depending on the library.

## Checks

- Inline comments after a value are part of the value for some parsers.
- There is no INI standard; every parser picks its own comment and escape rules.
- Section names may or may not be case-sensitive.

## Common questions

**Large inputs?**
It reads settings incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Keys outside any section are accepted by some parsers and rejected by others. Repeated keys either override, append or raise, depending on the library. Inline comments after a value are part of the value for some parsers. There is no INI standard; every parser picks its own comment and escape rules. Section names may or may not be case-sensitive. Line continuation with leading whitespace is a Python configparser feature.

## Example run

```
[WARN] jomot setting=1 keys outside any section are accepted by some parsers and re
[FIXABLE] jomot setting=2 repeated keys either override, append or raise, depending on
[WARN] jomot setting=3 inline comments after a value are part of the value for some
[WARN] jomot setting=4 there is no INI standard; every parser picks its own comment
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

jomot only handles section stats for INI and config files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
