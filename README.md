# peduf

peduf validates monetary amounts for ledger guard and reports problems in a stable, sortable format.

Ledger guard checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/k/releases) and [wiki](https://github.com/tahuq/k/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/k
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m peduf sample.money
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
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |

## The problem

ISO 4217 codes change when currencies are redenominated. That alone justifies a check. Add the fact that currencies have different minor units: JPY has none, KWD has three.

## Checks

- Splitting an amount three ways must place the leftover cent somewhere.
- Floating-point arithmetic cannot represent most decimal cents exactly.
- Rounding rules (half-even vs half-up) change totals.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

ISO 4217 codes change when currencies are redenominated. Currencies have different minor units: JPY has none, KWD has three. Splitting an amount three ways must place the leftover cent somewhere. Floating-point arithmetic cannot represent most decimal cents exactly. Rounding rules (half-even vs half-up) change totals. A symbol like $ is shared by many currencies.

## Example run

```
[OK] peduf amount=1 ISO 4217 codes change when currencies are redenominated
[OK] peduf amount=2 currencies have different minor units: JPY has none, KWD has
[OK] peduf amount=3 splitting an amount three ways must place the leftover cent 
[OK] peduf amount=4 floating-point arithmetic cannot represent most decimal cent
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

peduf only handles ledger guard for monetary amounts. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest amount that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
