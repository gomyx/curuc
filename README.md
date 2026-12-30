# lowum

Use lowum when you want lang summary on HTML pages to fail loudly in CI instead of quietly in production.

Lang summary checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/curuc/releases) and [wiki](https://github.com/gomyx/curuc/wiki)

## Setup

```sh
npm install github:gomyx/curuc
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx lowum sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N pages |

## The problem

Edge cases drive this project. Example one: inline event handlers block a strict content security policy. Example two: relative links resolve against the base element when one is present.

## Checks

- The lang attribute affects hyphenation and screen reader voice.
- A canonical link only helps when it points to a reachable page.
- Browsers repair broken markup differently than strict parsers.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Inline event handlers block a strict content security policy. Relative links resolve against the base element when one is present. The lang attribute affects hyphenation and screen reader voice. A canonical link only helps when it points to a reachable page. Browsers repair broken markup differently than strict parsers. Heading levels are often skipped, which hurts navigation for screen readers.

## Example run

```
[WARN] lowum page=1 inline event handlers block a strict content security policy
[OK] lowum page=2 relative links resolve against the base element when one is 
[FIXABLE] lowum page=3 the lang attribute affects hyphenation and screen reader voi
[OK] lowum page=4 a canonical link only helps when it points to a reachable pa
[OK] lowum page=5 browsers repair broken markup differently than strict parser
[WARN] lowum page=6 heading levels are often skipped, which hurts navigation for
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

lowum only handles lang summary for HTML pages. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
