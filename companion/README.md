# ReadAlongKit

The Swift package shared by the Read Along Mac app, which makes narrations, and the iPhone and iPad companion, which plays them.

It needs Swift 6 and macOS 14 or iOS 17. It uses AVFoundation to check that audio plays and CryptoKit for hashes, with no third-party dependencies.

```sh
npm run fixtures
READALONG_CONTRACT_FIXTURES="$PWD/.tmp/contract-fixtures" swift test --package-path companion/ReadAlongKit
```

`npm run fixtures` writes one package from Python and one from TypeScript, so the tests can check that Swift accepts packages written elsewhere.

Read [the package format](FORMAT.md), [the implementation](ReadAlongKit/Sources/ReadAlongKit/ReadAlongBundle.swift), [the tests](ReadAlongKit/Tests/ReadAlongKitTests/ReadAlongBundleTests.swift) and [how a narration gets to the phone](../docs/companion.md).
