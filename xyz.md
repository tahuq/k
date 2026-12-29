# nodax

Use nodax when you want iso stats on monetary amounts to fail loudly in CI instead of quietly in production.

Iso stats checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/k/releases) and [wiki](https://github.com/tahuq/k/wiki)

## The problem

Edge cases drive this project. Example one: rounding rules (half-even vs half-up) change totals. Example two: floating-point arithmetic cannot represent most decimal cents exactly.

## Setup

```sh
pip install git+https://github.com/tahuq/k
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m nodax sample.money
```

From code:

```python
from main import run

code = run(["--json", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |

## Checks

- Splitting an amount three ways must place the leftover cent somewhere.
- ISO 4217 codes change when currencies are redenominated.
- A symbol like $ is shared by many currencies.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads amounts incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Not supported

No automatic repair of broken amounts; they are listed instead.

## Reporting issues

Open an issue with the smallest amount that shows the problem.

## Reference

Rounding rules (half-even vs half-up) change totals. Floating-point arithmetic cannot represent most decimal cents exactly. Splitting an amount three ways must place the leftover cent somewhere. ISO 4217 codes change when currencies are redenominated. A symbol like $ is shared by many currencies. Currencies have different minor units: JPY has none, KWD has three.

## Example run

```
[FIXABLE] nodax amount=1 rounding rules (half-even vs half-up) change totals
[WARN] nodax amount=2 floating-point arithmetic cannot represent most decimal cent
[OK] nodax amount=3 splitting an amount three ways must place the leftover cent 
[OK] nodax amount=4 ISO 4217 codes change when currencies are redenominated
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

nodax only handles iso stats for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
