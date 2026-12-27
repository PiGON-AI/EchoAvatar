# Third-Party Notices

EchoAvatar bundles the following third-party software and media. Full license
texts are reproduced or linked below as their licenses require.

## three.js

The webview renderer bundles [three.js](https://threejs.org/)
(npm package `three`), used under the MIT License:

```
The MIT License

Copyright © 2010-2024 three.js authors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```

## ONNX Runtime (Milo's Ear)

The wake-word listener runs its models on
[ONNX Runtime](https://github.com/microsoft/onnxruntime) (© Microsoft
Corporation), used under the **MIT License**. It ships as `media/ear/ort/`
(`ort.node.min.js`, `ort-wasm-simd-threaded.mjs`,
`ort-wasm-simd-threaded.wasm`).

Licence text: `media/ear/ort/LICENSE-onnxruntime.txt`. Upstream's own
third-party notices (protobuf, zlib, ONNX, Eigen and others) are reproduced
verbatim in `media/ear/ort/LICENSE-onnxruntime-thirdparty.txt`.

## openWakeWord feature models (Milo's Ear)

Milo's Ear is built on the [openWakeWord](https://github.com/dscripka/openWakeWord)
architecture (© David Scripka), and **bundles two of its shared feature
models unmodified**, under the **Apache License 2.0**:

- `media/wake/melspectrogram.onnx` — the audio front end
- `media/wake/embedding_model.onnx` — the shared speech-embedding model

Licence text: `media/wake/LICENSE-openwakeword-apache-2.0.txt`.

These two files are general-purpose feature extractors and contain no
wake-word of their own. Everything they feed is first-party: `media/wake/milo.onnx`
(the "Milo" wake word) and every model under `media/wake/commands/` were
trained by PiGON EVOLUTIVE AI LLC on original recordings, are © PiGON EVOLUTIVE AI LLC, and are
not derived from openWakeWord's pre-trained models.

## Silero VAD (Milo's Ear)

`media/ear/silero_vad.onnx` is [Silero VAD](https://github.com/snakers4/silero-vad)
(© Silero Team), unmodified, under the **MIT License**. It tells Milo's Ear when
you stop speaking, so a clip ends about a second after your words instead of
waiting out a fixed limit. It runs on your machine and recognizes no words.
Licence text: `media/ear/LICENSE-silero-vad.txt`.

## Downloaded at runtime, only if you turn on Milo's Ear

- **FFmpeg** — [ffmpeg.org](https://ffmpeg.org/). Milo's Ear needs FFmpeg to
  read the microphone. If the machine doesn't already have one on PATH,
  EchoAvatar offers to fetch a pinned build; the archive and the extracted
  binary are both SHA-256-verified against hard-coded digests before use, and
  declining leaves the ear off.

  FFmpeg is **executed as a separate downloaded program**, not linked into or
  shipped with this extension — so its licence never reaches this package. A
  copy of the licence text for the exact build in use is written beside the
  binary as `FFMPEG-LICENSE.txt` at install time, and that file is the
  authority on its terms.

## Bundled music and audio

**Royalty-free audio from Pixabay**, used and redistributed under the
[Pixabay Content License](https://pixabay.com/service/license-summary/):

- The season's music inside the package, `media/dance/dance-christmas.mp3`,
  `dance-christmas-2.mp3`, `dance-newyear.mp3`, `dance-newyear-2.mp3`, and
  `media/relax/relax-christmas.mp3`, `relax-christmas-2.mp3`,
  `relax-newyear.mp3`, `relax-newyear-2.mp3`: royalty-free tracks from
  [Pixabay Music](https://pixabay.com/music/).
- Milo's music library (downloaded only when you ask, from
  `github.com/PiGON-AI/Echotools-Runtime`, release `avatar-archive-v4`):
  `dance-1.mp3`, `dance-2.mp3`, `dance-3.mp3`, `dance-4.mp3`,
  `dance-halloween.mp3`, `dance-summer.mp3`, `dance-thanksgiving.mp3`,
  `relax-1.mp3`, `relax-2.mp3`, `relax-3.mp3`, `relax-4.mp3`, `relax-flow.mp3`,
  `relax-halloween.mp3`, `relax-low_beats.mp3`, `relax-thanksgiving.mp3` and Xie's drift soundtrack `xie-space.mp3`:
  royalty-free tracks from [Pixabay Music](https://pixabay.com/music/). The
  library's four Austin Green originals are listed below.
- PiGON's night-shift films and soundtracks (`media/screensaver/pigon-2027.mp4`,
  `pigon-2027.mp3`, and the older `pigon.mp4`, `pigon.mp3`) and
  Wispie's soundtrack (`wispie-air.mp3`, in the music library) are PiGON's
  own and not third-party.
- The Midnight Surprise's fireworks and crowd (`media/newyear/midnight.mp3`):
  royalty-free sound effects from [Pixabay](https://pixabay.com/sound-effects/),
  Pixabay Content License.
- Reaction sound effects under `media/reactions/` (excluding
  `media/reactions/MILO/`) — royalty-free effects from
  [Pixabay Sound Effects](https://pixabay.com/sound-effects/).

**Original music used with the artist's permission — Austin Green (Lord
Austin), NOT under the Pixabay license:**

- `dance-5.mp3`, `dance-austin.mp3`, `relax-5.mp3` and
  `relax-halloween-la.mp3`, in Milo's music library, are original works by
  Austin Green, included with his permission. The same `dance-5` track is also the soundtrack of
  Milo's intro film on echotools.dev (the film no longer ships in the
  package), under the same permission. See
  [CREDITS.md](CREDITS.md) for attribution and links; the tracks play only
  inside the extension and are not offered for standalone download.

The full audio inventory, including which assets are original PiGON EVOLUTIVE AI LLC
works (voice recordings under `media/chatter/`, `media/breaks/`,
`media/intro/`, `media/scrolling/`, `media/reactions/MILO/`, and the visuals and narration of the "Meet EchoAvatar" film —
its soundtrack is Austin Green's, above), is listed in
[CREDITS.md](CREDITS.md).
