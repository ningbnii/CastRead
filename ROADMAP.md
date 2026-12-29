# CastRead Roadmap

<p align="center"><strong>English</strong> · <a href="ROADMAP.zh-CN.md">简体中文</a></p>

> Status: 🚧 early development. Phases will evolve as work progresses; each item gets checked off when done.

## One-line goal

Android local audiobook reader with NeuTTS — offline, streaming, multi-role narration.

## Phase 0: Project placeholder and public plan (in progress)

- [x] Confirm the name `CastRead` and create the repository
- [x] Publish README, roadmap, and positioning
- [ ] Decide the tech stack and module boundaries
- [ ] Bootstrap the Android project

## Phase 1: Text understanding

- [ ] EPUB / TXT import and chapter splitting
- [ ] Narration and dialogue detection
- [ ] Character extraction and speaker attribution
- [ ] Parse-result preview and manual corrections

## Phase 2: Speech engine

- [ ] Integrate on-device NeuTTS inference
- [ ] Streaming synthesis and first-audio latency benchmarks (target: 47ms)
- [ ] Reference audio management and voice cloning
- [ ] Character-to-voice mapping and scheduling

## Phase 3: Android experience

- [ ] Library and reader UI
- [ ] Player and playback controls
- [ ] Background playback, MediaSession, notification and lock-screen controls
- [ ] Real-time voice switching across characters

## Phase 4: Release

- [ ] Installable APK and first public demo
- [ ] Contribution guidelines and license
- [ ] Supported-device list and performance data

## Non-goals (for now)

- Cloud TTS dependencies (local-first)
- Online book sources and community features
- iOS / desktop (focus on Android first)
