# cekuj

Lint-style list fix checks for locale identifiers, implemented in Python with zero dependencies.

List fix checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/k/releases) and [wiki](https://github.com/tahuq/k/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/k
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m cekuj sample.locale
```

From code:

```python
from main import run

code = run(["--json", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N locales |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |

## The problem

Edge cases drive this project. Example one: number formatting swaps comma and period between locales. Example two: BCP 47 tags use hyphens while POSIX locales use underscores.

## Checks

- Plural rules vary: some languages have six plural forms.
- Script subtags like zh-Hant matter more than region for Chinese.
- Sorting order depends on locale, not on code point order.

## Common questions

**Large inputs?**
It reads locales incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest locale that shows the problem.

## Reference

Number formatting swaps comma and period between locales. BCP 47 tags use hyphens while POSIX locales use underscores. Plural rules vary: some languages have six plural forms. Script subtags like zh-Hant matter more than region for Chinese. Sorting order depends on locale, not on code point order. Fallback chains decide what a user sees when a translation is missing.

## Example run

```
[WARN] cekuj locale=1 number formatting swaps comma and period between locales
[WARN] cekuj locale=2 BCP 47 tags use hyphens while POSIX locales use underscores
[WARN] cekuj locale=3 plural rules vary: some languages have six plural forms
[FIXABLE] cekuj locale=4 script subtags like zh-Hant matter more than region for Chin
[FIXABLE] cekuj locale=5 sorting order depends on locale, not on code point order
[OK] cekuj locale=6 fallback chains decide what a user sees when a translation i
[OK] cekuj locale=7 number formatting swaps comma and period between locales
[OK] cekuj locale=8 BCP 47 tags use hyphens while POSIX locales use underscores
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
