# zitur

Lint-style aria watch checks for HTML pages, implemented in TypeScript with zero dependencies.

Aria watch checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/k/releases) and [wiki](https://github.com/tahuq/k/wiki)

## Quick start

```sh
npx zitur sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: the lang attribute affects hyphenation and screen reader voice. Example two: browsers repair broken markup differently than strict parsers.

## Setup

```sh
npm install github:tahuq/k
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Heading levels are often skipped, which hurts navigation for screen readers.
- Relative links resolve against the base element when one is present.
- Inline event handlers block a strict content security policy.
- A canonical link only helps when it points to a reachable page.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Large inputs?**
It reads pages incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Open an issue with the smallest page that shows the problem.

## Reference

The lang attribute affects hyphenation and screen reader voice. Browsers repair broken markup differently than strict parsers. Heading levels are often skipped, which hurts navigation for screen readers. Relative links resolve against the base element when one is present. Inline event handlers block a strict content security policy. A canonical link only helps when it points to a reachable page.

## Example run

```
[OK] zitur page=1 the lang attribute affects hyphenation and screen reader voi
[FIXABLE] zitur page=2 browsers repair broken markup differently than strict parser
[WARN] zitur page=3 heading levels are often skipped, which hurts navigation for
[FIXABLE] zitur page=4 relative links resolve against the base element when one is 
[OK] zitur page=5 inline event handlers block a strict content security policy
[WARN] zitur page=6 a canonical link only helps when it points to a reachable pa
[FIXABLE] zitur page=7 the lang attribute affects hyphenation and screen reader voi
[FIXABLE] zitur page=8 browsers repair broken markup differently than strict parser
[FIXABLE] zitur page=9 heading levels are often skipped, which hurts navigation for
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
