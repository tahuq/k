# keput

Lint-style list trace checks for locale identifiers, implemented in Python with zero dependencies.

List trace checks for locale identifiers (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/k/releases) and [wiki](https://github.com/tahuq/k/wiki)

## The problem

Edge cases drive this project. Example one: sorting order depends on locale, not on code point order. Example two: BCP 47 tags use hyphens while POSIX locales use underscores.

## Quick start

```sh
python -m keput sample.locale
```

From code:

```python
from main import run

code = run(["--stop", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Script subtags like zh-Hant matter more than region for Chinese.
- Plural rules vary: some languages have six plural forms.
- Fallback chains decide what a user sees when a translation is missing.

## Setup

```sh
pip install git+https://github.com/tahuq/k
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N locales |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Sorting order depends on locale, not on code point order. BCP 47 tags use hyphens while POSIX locales use underscores. Script subtags like zh-Hant matter more than region for Chinese. Plural rules vary: some languages have six plural forms. Fallback chains decide what a user sees when a translation is missing. Number formatting swaps comma and period between locales.

## Example run

```
[WARN] keput locale=1 sorting order depends on locale, not on code point order
[FIXABLE] keput locale=2 BCP 47 tags use hyphens while POSIX locales use underscores
[OK] keput locale=3 script subtags like zh-Hant matter more than region for Chin
[OK] keput locale=4 plural rules vary: some languages have six plural forms
[OK] keput locale=5 fallback chains decide what a user sees when a translation i
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

keput only handles list trace for locale identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest locale that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
