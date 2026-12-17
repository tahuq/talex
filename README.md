# talex

talex exists because cdata lint on XML documents kept going wrong in our scripts.

Cdata lint checks for XML documents (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/talex/releases) and [wiki](https://github.com/tahuq/talex/wiki)

## The problem

External entities can read local files if the parser resolves them (XXE). That alone justifies a check. Add the fact that whitespace between elements may or may not be significant.

## Quick start

```sh
npx talex sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- Attribute order is not significant, so canonical form needs sorting.
- CDATA sections and escaped text are equivalent after parsing.

## Setup

```sh
npm install github:tahuq/talex
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N elements |
| `--stop` | halt after the first failing check |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest element that shows the problem.

## Reference

External entities can read local files if the parser resolves them (XXE). Whitespace between elements may or may not be significant. Namespace prefixes are arbitrary; only the URI identifies the namespace. Attribute order is not significant, so canonical form needs sorting. CDATA sections and escaped text are equivalent after parsing. An XML declaration's encoding must match the actual bytes.

## Example run

```
[FIXABLE] talex element=1 external entities can read local files if the parser resolve
[FIXABLE] talex element=2 whitespace between elements may or may not be significant
[WARN] talex element=3 namespace prefixes are arbitrary; only the URI identifies th
[OK] talex element=4 attribute order is not significant, so canonical form needs 
[WARN] talex element=5 CDATA sections and escaped text are equivalent after parsing
[WARN] talex element=6 an XML declaration's encoding must match the actual bytes
[OK] talex element=7 external entities can read local files if the parser resolve
[FIXABLE] talex element=8 whitespace between elements may or may not be significant
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

talex only handles cdata lint for XML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
