# Readalong Core

Two pieces of Read Along, a reader that keeps text and narration together. One finds the word being spoken at any moment. The other is the Swift package that carries a finished narration from the Mac to iPhone and iPad.

[Story and demo](https://hendeaux.dev/projects/read-along) · [From the Mac to the phone](docs/companion.md) · [Package format](companion/FORMAT.md)

## Run the browser example

Use Node.js 22.18 or newer and Python 3. There is nothing to install.

```sh
npm run demo
npm test
```

## Run the Swift package

Use Swift 6 on macOS 14 or newer.

```sh
npm run fixtures
READALONG_CONTRACT_FIXTURES="$PWD/.tmp/contract-fixtures" swift test --package-path companion/ReadAlongKit
```

The tests build small audio packages and then break them: wrong hashes, forged IDs and durations, missing files, unknown formats, unsafe paths, symlinks and text ranges that don’t line up. Packages written in Python and TypeScript go through the same Swift importer.

## Start reading here

| File | Question it answers |
| --- | --- |
| [src/lookup.ts](src/lookup.ts) | Which word contains the current audio time? |
| [src/normalize.ts](src/normalize.ts) | How can whitespace change while text offsets remain traceable? |
| [test/core.test.ts](test/core.test.ts) | What happens at starts, ends, gaps and mapped text? |
| [ReadAlongBundle.swift](companion/ReadAlongKit/Sources/ReadAlongKit/ReadAlongBundle.swift) | When is a downloaded package complete, valid and safe to play? |
| [ReadAlongBundleTests.swift](companion/ReadAlongKit/Tests/ReadAlongKitTests/ReadAlongBundleTests.swift) | Which corruption, Unicode and filesystem failures are rejected? |
| [Fixture interoperability test](test/fixtures.test.ts) | Do independent publishers agree on the content identity and source ranges? |

## How the two pieces differ

Browser lookup uses binary search over valid, ordered, nonoverlapping intervals. Starts are included, ends excluded, and gaps have no active word. Normalization returns an original-script index for each output UTF-16 code unit; that is not spoken-word alignment or a grapheme map.

The Swift package holds a finished narration: exact text, playable audio, word timings and metadata. It checks content and payload hashes, validates source ranges, and commits a copied package atomically. It allows overlapping timing estimates, and each package says whether its timings were estimated or measured.

## About

Both pieces come from the Read Along app, which I built with coding agents. [MIT license](LICENSE).
