<p align="center">
  <img src="docs/assets/banner-en.svg" alt="CastRead banner" width="100%">
</p>

# CastRead

> 安卓本地听书，基于 NeuTTS 的分角色实时朗读  
> Android local audiobook reader with NeuTTS — offline, streaming, multi-role voice.

<p align="center">
  <img alt="Status: early development" src="https://img.shields.io/badge/status-early%20development-orange">
  <img alt="Platform: Android" src="https://img.shields.io/badge/platform-Android-3DDC84">
  <img alt="TTS: NeuTTS" src="https://img.shields.io/badge/TTS-NeuTTS-7DD3FC">
</p>

<p align="center"><strong>English</strong> · <a href="README.zh-CN.md">简体中文</a></p>

---

## English

> 🚧 **Early development — stars welcome.** Code is not public yet; this repository is the project placeholder and public roadmap.

### What is CastRead?

CastRead is an **Android local audiobook reader** powered by **NeuTTS**. Import your EPUB or TXT books and CastRead parses the text and synthesizes speech entirely on-device. Narration and dialogue are assigned to distinct voices, so a book is read as a **multi-role performance** instead of a single monotone voice. Everything runs **offline** with **local TTS** — no cloud service, no account, no network required — plus background playback and lock-screen controls for listening with the screen off.

### Features

- **Offline by default** — library, text parsing, and speech synthesis all run on-device.
- **Streaming speech** — NeuTTS streams audio as it is generated, targeting a 47 ms time-to-first-audio.
- **Multi-role narration** — detects narration and dialogue characters, maps each to a voice, and lets you edit the cast.
- **Voice cloning** — clone voices from reference audio so every character sounds distinct.
- **Background playback** — notification and lock-screen controls, with continuous playback while the screen is off.

### Status

Early planning and bootstrapping. There is no installable build yet. Star the repo to follow progress, or open an Issue to share your use case.

### Roadmap

- [ ] **Text parsing**: chapter splitting, narration / dialogue detection, character extraction
- [ ] **Role mapping**: character-to-voice presets, manual overrides, multi-voice scheduling
- [ ] **NeuTTS integration**: on-device inference, streaming synthesis, first-audio latency benchmarks
- [ ] **Android core**: EPUB / TXT import, reader UI, player
- [ ] **Background playback**: MediaSession, notification and lock-screen controls
- [ ] **Voice cloning**: reference audio capture / import and voice management
- [ ] **First release**: installable APK and demo video

See [ROADMAP.md](ROADMAP.md) for the phased plan.

### Requirements (planned)

- An Android phone (minimum Android version to be announced with the first release)
- Local book files in EPUB or TXT format
- No network connection required for playback

### Demo

<p align="center">
  <img src="docs/assets/demo-placeholder-en.svg" alt="CastRead demo placeholder" width="80%">
</p>

<p align="center"><sub>Demo GIF coming soon — progress updates will land here first.</sub></p>

### Contributing

- Ideas and use cases: open an Issue.
- Follow progress: give the repo a ⭐ Star.
- Contribution guidelines and license will be added before the first release.

### License

TBD — to be added before the first public release.

---

<p align="center"><a href="README.zh-CN.md">阅读中文版 README →</a></p>
