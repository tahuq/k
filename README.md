# howeq

howeq exists because multipart summary on media types kept going wrong in our scripts.

Multipart summary checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/k/releases) and [wiki](https://github.com/tahuq/k/wiki)

## Setup

```sh
npm install github:tahuq/k
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx howeq sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N types |

## The problem

Edge cases drive this project. Example one: browsers sniff content and may ignore a declared type unless nosniff is set. Example two: multipart boundaries must not appear inside any part body.

## Checks

- File extensions map to types differently across operating systems.
- Parameters like charset are part of the media type and change its meaning.
- Application/octet-stream is the safe default for unknown binary data.
- Type and subtype are case-insensitive, parameter values may not be.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads types incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Browsers sniff content and may ignore a declared type unless nosniff is set. Multipart boundaries must not appear inside any part body. File extensions map to types differently across operating systems. Parameters like charset are part of the media type and change its meaning. Application/octet-stream is the safe default for unknown binary data. Type and subtype are case-insensitive, parameter values may not be.

## Example run

```
[FIXABLE] howeq type=1 browsers sniff content and may ignore a declared type unless
[OK] howeq type=2 multipart boundaries must not appear inside any part body
[FIXABLE] howeq type=3 file extensions map to types differently across operating sy
[FIXABLE] howeq type=4 parameters like charset are part of the media type and chang
[OK] howeq type=5 application/octet-stream is the safe default for unknown bin
[FIXABLE] howeq type=6 type and subtype are case-insensitive, parameter values may 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
