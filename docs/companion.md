# From the Mac to the phone

The Mac makes the narration and puts the finished package in a shared iCloud Drive folder. The iPhone finds it through Files, downloads it into its own storage and plays it with the words highlighted.

Tapping a word moves playback to it. Playback carries on in the background, with pause and skip-back in the Dynamic Island, and the phone keeps your place after the app closes. Once a narration is downloaded, it plays without the shared folder. Removing it from the phone leaves the original alone, and downloading it again brings your place back.

## Why the package is a completed snapshot

The scanner can discover small manifests without hashing large cloud audio. Import then validates the entire package, copies it into a staging directory, validates that copy and commits it with one rename. An incomplete cloud transfer never becomes a ready local experience.

Content identity uses exact text plus audio, and a package whose timings differ is rejected rather than overwriting a completed one. The tradeoff is extra copying and validation in exchange for a stable local copy.

The browser lookup assumes ordered, nonoverlapping intervals. The Swift package also accepts overlapping starts, because the Mac's word timings are estimates.
