# nojon

nojon exists because noscript audit on HTML pages kept going wrong in our scripts.

Noscript audit checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/k/releases) and [wiki](https://github.com/tahuq/k/wiki)

## The problem

What goes wrong in practice: a canonical link only helps when it points to a reachable page; and separately, browsers repair broken markup differently than strict parsers.

## Setup

```sh
npm install github:tahuq/k
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx nojon sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |

## Checks

- Inline event handlers block a strict content security policy.
- The lang attribute affects hyphenation and screen reader voice.
- Heading levels are often skipped, which hurts navigation for screen readers.
- Relative links resolve against the base element when one is present.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.


## Not supported

No automatic repair of broken pages; they are listed instead.

## Reporting issues

Open an issue with the smallest page that shows the problem.

## Reference

A canonical link only helps when it points to a reachable page. Browsers repair broken markup differently than strict parsers. Inline event handlers block a strict content security policy. The lang attribute affects hyphenation and screen reader voice. Heading levels are often skipped, which hurts navigation for screen readers. Relative links resolve against the base element when one is present.

## Example run

```
[OK] nojon page=1 a canonical link only helps when it points to a reachable pa
[FIXABLE] nojon page=2 browsers repair broken markup differently than strict parser
[FIXABLE] nojon page=3 inline event handlers block a strict content security policy
[WARN] nojon page=4 the lang attribute affects hyphenation and screen reader voi
[WARN] nojon page=5 heading levels are often skipped, which hurts navigation for
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

nojon only handles noscript audit for HTML pages. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
