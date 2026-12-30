# nivim

nivim exists because cdata watch on XML documents kept going wrong in our scripts.

Cdata watch checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/curuc/releases) and [wiki](https://github.com/gomyx/curuc/wiki)

## Setup

```sh
npm install github:gomyx/curuc
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx nivim sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## The problem

What goes wrong in practice: namespace prefixes are arbitrary; only the URI identifies the namespace; and separately, whitespace between elements may or may not be significant.

## Checks

- An XML declaration's encoding must match the actual bytes.
- Attribute order is not significant, so canonical form needs sorting.
- CDATA sections and escaped text are equivalent after parsing.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Namespace prefixes are arbitrary; only the URI identifies the namespace. Whitespace between elements may or may not be significant. An XML declaration's encoding must match the actual bytes. Attribute order is not significant, so canonical form needs sorting. CDATA sections and escaped text are equivalent after parsing. External entities can read local files if the parser resolves them (XXE).

## Example run

```
[FIXABLE] nivim element=1 namespace prefixes are arbitrary; only the URI identifies th
[OK] nivim element=2 whitespace between elements may or may not be significant
[WARN] nivim element=3 an XML declaration's encoding must match the actual bytes
[WARN] nivim element=4 attribute order is not significant, so canonical form needs 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

nivim only handles cdata watch for XML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest element that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
