# muzez

This compact utility, written in TypeScript, checks the v prefix on version numbers and prints results you can keep under source control and compare.

muzez: TypeScript helper dealing with the leading v of release strings

## More docs

- [Operating it](./USAGE.md)
- [How it was designed](./DESIGN.md)

## Running it

```sh
npx muzez tags.semver
```

Programmatic access:

```ts
import { run as check } from "./index";

process.exitCode = check(["--fail-fast", "tags.semver"]);
```

Status values: zero for no issues, one when issues appear, four if reading fails.

## Motivation

In brief, a numeric component may not start with a padding zero. Additionally, the ^ operator behaves unlike itself once the major number is zero.

## Getting it

```sh
npm i github:gomyx/muzez
```

One module that leans on nothing external. Works on Node 20 or newer.

## Problems it spots

- A candidate build ranks lower than the final one sharing its core numbers.
- Build metadata after + is ignored for precedence.
- A leading v is common in tags but not part of the semver grammar.
- Digit-only identifiers after the hyphen are ordered as numbers, the rest as text.

## Command options

| Switch | Behaviour |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | examine no more than N entries |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Limits

Broken version strings get reported and are left unfixed.

## Asked and answered

**Does it edit the file I give it?**
Never. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Leading zeros in numeric fields are invalid. Under major zero, the ^ operator is noticeably stricter. Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence. The v prefix is customary for tags and absent from the formal syntax. After the hyphen, numbers order by value and words order alphabetically.

## Example report

```
muzez [repair] version #1: leading zeros in numeric fields are invalid
muzez [pass] version #2: caret ranges treat 0.x versions differently from 1.x and abo
muzez [note] version #3: pre-release versions sort before the release with the same c
muzez [repair] version #4: build metadata after + is ignored for precedence
```

## Verification

Fixtures in tests/ sit beside expected output for each check, and any byte of difference fails. Repairing a defect means adding one more fixture.

## Choices made

Results keep a fixed order, so reruns match. Where something is unclear, it says so instead of assuming. Everything is configured on the command line.

## Releases

- v0.1.0: initial tagged release.
