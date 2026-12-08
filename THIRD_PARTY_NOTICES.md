# Third-party notices

## Vibe

Reference project: https://github.com/thewh1teagle/vibe

Inspected revision: `8de9b2181c4c65f8c06e68732d5352c91ea27436`.

This is an independent, unofficial Android adaptation. It is not an Android release published or endorsed by the original Vibe maintainers. The desktop application's complete source and server are not embedded in this application.

The Vibe license is reproduced verbatim below:

```text
MIT License

Copyright (c) 2024 thewh1teagle

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## whisper.cpp and GGML

Source: https://github.com/ggml-org/whisper.cpp

Version: `v1.8.2`. The complete source and license notices are included under `vendor/whisper.cpp`. whisper.cpp and its bundled GGML components are MIT-licensed; preserve the individual license files when redistributing.

The app uses whisper.cpp through a small JNI bridge. The Android runtime and standard platform codecs are supplied by the device operating system.

## Whisper model weights

The built-in model choices download multilingual GGML conversions from the `ggerganov/whisper.cpp` model repository on Hugging Face. They are based on OpenAI Whisper. Model weights are downloaded separately and are not part of the APK or this source archive. For provenance and model-specific terms, consult:

- https://huggingface.co/ggerganov/whisper.cpp
- https://github.com/openai/whisper

No rights to arbitrary user-imported models or media are conveyed by the Android source-code license.

## Lokale Änderung an whisper.cpp, 30.11.2026

Der Scheduler-Helper in src/whisper.cpp reicht ggml_abort_callback samt Benutzerdaten an die registrierten Backend-Abbruchfunktionen weiter. Encoder, Convolution, Cross-Attention und Decoder übergeben ihre jeweiligen Callbacks. Die Änderung ist in patches/whisper-cpu-abort.patch dokumentiert und bereits angewandt. Upstream-Lizenz und Attribution bleiben unverändert.
