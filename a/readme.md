# puviv

A tiny TypeScript checker: meta count for HTML pages, readable in one sitting.

Meta count checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/k/releases) and [wiki](https://github.com/tahuq/k/wiki)

## Setup

```sh
npm install github:tahuq/k
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx puviv sample.html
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
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N pages |
| `--no-output` | only the exit status matters |

## The problem

What goes wrong in practice: a canonical link only helps when it points to a reachable page; and separately, browsers repair broken markup differently than strict parsers.

## Checks

- Inline event handlers block a strict content security policy.
- The lang attribute affects hyphenation and screen reader voice.
- Relative links resolve against the base element when one is present.
- Heading levels are often skipped, which hurts navigation for screen readers.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads pages incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

A canonical link only helps when it points to a reachable page. Browsers repair broken markup differently than strict parsers. Inline event handlers block a strict content security policy. The lang attribute affects hyphenation and screen reader voice. Relative links resolve against the base element when one is present. Heading levels are often skipped, which hurts navigation for screen readers.

## Example run

```
[OK] puviv page=1 a canonical link only helps when it points to a reachable pa
[FIXABLE] puviv page=2 browsers repair broken markup differently than strict parser
[FIXABLE] puviv page=3 inline event handlers block a strict content security policy
[WARN] puviv page=4 the lang attribute affects hyphenation and screen reader voi
[FIXABLE] puviv page=5 relative links resolve against the base element when one is 
[OK] puviv page=6 heading levels are often skipped, which hurts navigation for
[FIXABLE] puviv page=7 a canonical link only helps when it points to a reachable pa
[FIXABLE] puviv page=8 browsers repair broken markup differently than strict parser
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
