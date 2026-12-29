# tobaf

Use tobaf when you want priority guard on calendar files to fail loudly in CI instead of quietly in production.

Priority guard checks for calendar files (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/k/releases) and [wiki](https://github.com/tahuq/k/wiki)

## The problem

Edge cases drive this project. Example one: all-day events use DATE values, not midnight date-times. Example two: VTIMEZONE blocks can disagree with the current IANA rules.

## Quick start

```sh
npx tobaf sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- Lines longer than 75 octets must be folded.
- Recurrence rules with time zones expand differently across DST changes.

## Setup

```sh
npm install github:tahuq/k
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N events |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest event that shows the problem.

## Reference

All-day events use DATE values, not midnight date-times. VTIMEZONE blocks can disagree with the current IANA rules. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. Lines longer than 75 octets must be folded. Recurrence rules with time zones expand differently across DST changes. UID collisions make clients merge unrelated events.

## Example run

```
[WARN] tobaf event=1 all-day events use DATE values, not midnight date-times
[FIXABLE] tobaf event=2 VTIMEZONE blocks can disagree with the current IANA rules
[FIXABLE] tobaf event=3 exceptions to a recurrence are stored as separate RECURRENCE
[OK] tobaf event=4 lines longer than 75 octets must be folded
[OK] tobaf event=5 recurrence rules with time zones expand differently across D
[OK] tobaf event=6 UID collisions make clients merge unrelated events
[FIXABLE] tobaf event=7 all-day events use DATE values, not midnight date-times
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

tobaf only handles priority guard for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
