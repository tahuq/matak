# nejok

Feed nejok your YAML and it returns the repeated keys it discovers; that is the whole job.

nejok: TypeScript finder of duplicated mapping keys in YAML

## More docs

- [How to drive it](./USAGE.md)
- [Why it is built so](./DESIGN.md)
- [Downloads](../../releases)
- [Wiki space](../../wiki)

## Running it

```sh
npx nejok deploy.yaml
```

Inside a script:

```ts
import { run as find } from "./index";

process.exitCode = find(["--write", "deploy.yaml"]);
```

Status: 0 nothing found, 1 issues present, 2 file could not be read.

## Motivation

People often suppose the matter is closed. Hardly: one file may hold a series of documents split by a triple dash, and there is Norway, where a bare NO, off or y counts as true/false under the 1.1 rules.

## Getting it

```sh
npm install github:gomyx/nejok
```

One module needing only what the platform ships. Works on Node 20 or newer.

## What it catches

- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Anchors and aliases can expand exponentially (the billion laughs pattern).
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Mainstream variants are understood, while rare ones are labelled unrecognised.

## Questions

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

A document can hold several streams separated by ---. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern). YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Indent with spaces; a tab is not permitted.

## Sample output

```
nejok [note] document #1: a document can hold several streams separated by ---
nejok [pass] document #2: the Norway problem: unquoted NO, off and y become booleans u
nejok [repair] document #3: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
nejok [pass] document #4: anchors and aliases can expand exponentially (the billion la
nejok [repair] document #5: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
nejok [repair] document #6: tabs are not allowed for indentation, only spaces
nejok [pass] document #7: a document can hold several streams separated by ---
nejok [note] document #8: the Norway problem: unquoted NO, off and y become booleans u
nejok [note] document #9: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
