# phonon-31m

Redistributed files of [Phonon 31m](https://huggingface.co/gradium/phonon-31m-en), an on-device English text-to-speech model by Gradium, and its runtime [xn-ptts](https://github.com/gradium-ai/xn-ptts). The files are in the Releases.

## Release `phonon-31m-1`

| File | Contents | License |
| --- | --- | --- |
| `PhononCore-0.8.0-ios17.xcframework.zip` | xn-ptts 0.8.0 (`ptts-ffi`) built for iOS 17 and later (arm64), with the Rust crates in `THIRD-PARTY-RUST-CRATES.txt` | MIT OR Apache-2.0 |
| `PhononModel-phonon-31m-en-25voices.zip` | Phonon 31m in Core ML, compiled, with 25 en-US and en-GB voices | Apache-2.0 |
| `phonon-31m-en-coreml-export-25voices.zip` | The same before compiling (`.mlpackage`) | Apache-2.0 |
| `xn-ptts-0.8.0.tar.gz` | Source of xn-ptts v0.8.0 | MIT OR Apache-2.0 |
| `hf-gradium-phonon-31m-en-92741c5b.zip` | gradium/phonon-31m-en at `92741c5b07d085ff840e26fea8ce43110b87852f` | Apache-2.0 |
| `hf-gradium-phonon-voices-da6c9ec0-en-us-gb.zip` | gradium/phonon-voices at `da6c9ec0d47be8df5c87c730a3aa97187f3229c3` (en-US, en-GB) | Apache-2.0 |
| `LICENSE-APACHE-2.0.txt`, `LICENSE-MIT.txt` | License texts | — |
| `NOTICE.txt` | Attribution and changes | — |
| `THIRD-PARTY-RUST-CRATES.txt` | License and notice of each Rust crate in the runtime | — |

The Rust crates are under MIT, Apache-2.0, Zlib, Unicode-3.0 and other permissive licenses; none is under the GPL or the LGPL.

See the [model card](https://huggingface.co/gradium/phonon-31m-en) for intended use, limitations and responsible use.
