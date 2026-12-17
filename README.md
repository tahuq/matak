# matak

Lint-style suffix trace checks for media types, implemented in TypeScript with zero dependencies.

Suffix trace checks for media types (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about suffix trace
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/matak/releases) and [wiki](https://github.com/tahuq/matak/wiki)

## Quick start

```sh
npx matak sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Multipart boundaries must not appear inside any part body. That alone justifies a check. Add the fact that application/octet-stream is the safe default for unknown binary data.

## Setup

```sh
npm install github:tahuq/matak
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Browsers sniff content and may ignore a declared type unless nosniff is set.
- File extensions map to types differently across operating systems.
- Type and subtype are case-insensitive, parameter values may not be.
- Parameters like charset are part of the media type and change its meaning.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N types |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Large inputs?**
It reads types incrementally, so memory use stays low.

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Open an issue with the smallest type that shows the problem.

## Reference

Multipart boundaries must not appear inside any part body. Application/octet-stream is the safe default for unknown binary data. Browsers sniff content and may ignore a declared type unless nosniff is set. File extensions map to types differently across operating systems. Type and subtype are case-insensitive, parameter values may not be. Parameters like charset are part of the media type and change its meaning.

## Example run

```
[WARN] matak type=1 multipart boundaries must not appear inside any part body
[WARN] matak type=2 application/octet-stream is the safe default for unknown bin
[OK] matak type=3 browsers sniff content and may ignore a declared type unless
[OK] matak type=4 file extensions map to types differently across operating sy
[FIXABLE] matak type=5 type and subtype are case-insensitive, parameter values may 
[FIXABLE] matak type=6 parameters like charset are part of the media type and chang
[FIXABLE] matak type=7 multipart boundaries must not appear inside any part body
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
