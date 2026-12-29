# duzep

duzep validates media types for charset audit and reports problems in a stable, sortable format.

Charset audit checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/k/releases) and [wiki](https://github.com/tahuq/k/wiki)

## The problem

What goes wrong in practice: file extensions map to types differently across operating systems; and separately, multipart boundaries must not appear inside any part body.

## Quick start

```sh
npx duzep sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Type and subtype are case-insensitive, parameter values may not be.
- Browsers sniff content and may ignore a declared type unless nosniff is set.
- Application/octet-stream is the safe default for unknown binary data.

## Setup

```sh
npm install github:tahuq/k
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## Not supported

No automatic repair of broken types; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

File extensions map to types differently across operating systems. Multipart boundaries must not appear inside any part body. Type and subtype are case-insensitive, parameter values may not be. Browsers sniff content and may ignore a declared type unless nosniff is set. Application/octet-stream is the safe default for unknown binary data. Parameters like charset are part of the media type and change its meaning.

## Example run

```
[OK] duzep type=1 file extensions map to types differently across operating sy
[FIXABLE] duzep type=2 multipart boundaries must not appear inside any part body
[FIXABLE] duzep type=3 type and subtype are case-insensitive, parameter values may 
[OK] duzep type=4 browsers sniff content and may ignore a declared type unless
[WARN] duzep type=5 application/octet-stream is the safe default for unknown bin
[FIXABLE] duzep type=6 parameters like charset are part of the media type and chang
[WARN] duzep type=7 file extensions map to types differently across operating sy
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

duzep only handles charset audit for media types. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
