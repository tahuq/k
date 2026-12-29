# sisih

sisih validates UUIDs and IDs for hex stats and reports problems in a stable, sortable format.

Hex stats checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/k/releases) and [wiki](https://github.com/tahuq/k/wiki)

## Quick start

```sh
npx sisih sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Uppercase and lowercase hex forms denote the same UUID. That alone justifies a check. Add the fact that the nil UUID (all zeros) often slips through validation.

## Setup

```sh
npm install github:tahuq/k
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Byte order of UUIDs differs in some Microsoft formats.
- ULIDs use Crockford base32 and sort lexically by time.
- UUID version 7 is time-ordered, version 4 is random.
- Some systems store UUIDs with braces or without hyphens.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N identifiers |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Uppercase and lowercase hex forms denote the same UUID. The nil UUID (all zeros) often slips through validation. Byte order of UUIDs differs in some Microsoft formats. ULIDs use Crockford base32 and sort lexically by time. UUID version 7 is time-ordered, version 4 is random. Some systems store UUIDs with braces or without hyphens.

## Example run

```
[OK] sisih identifier=1 uppercase and lowercase hex forms denote the same UUID
[FIXABLE] sisih identifier=2 the nil UUID (all zeros) often slips through validation
[OK] sisih identifier=3 byte order of UUIDs differs in some Microsoft formats
[WARN] sisih identifier=4 ULIDs use Crockford base32 and sort lexically by time
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

sisih only handles hex stats for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
