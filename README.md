<p align="center">
  <img src="docs/assets/banner.svg" alt="CastRead banner" width="100%">
</p>

# CastRead

> 安卓本地听书，基于 NeuTTS 的分角色实时朗读  
> Android local audiobook reader with NeuTTS — offline, streaming, multi-role voice.

<p align="center">
  <img alt="Status: early development" src="https://img.shields.io/badge/status-early%20development-orange">
  <img alt="Platform: Android" src="https://img.shields.io/badge/platform-Android-3DDC84">
  <img alt="TTS: NeuTTS" src="https://img.shields.io/badge/TTS-NeuTTS-7DD3FC">
</p>

<p align="center"><a href="#中文">简体中文</a> · <a href="#english">English</a></p>

---

## 中文

> 🚧 **早期开发中，欢迎 Star 关注进展。** 代码尚未公开，当前仓库用于项目占位与公开路线图。

### 这是什么

CastRead 是一款**安卓本地听书**应用：把 EPUB / TXT 书籍导入手机，在设备上完成文本解析和语音合成，把旁白与对白分给不同音色，做成真正的**分角色朗读**。全程使用**本地 TTS**、支持**离线朗读**，不依赖云端服务，断网或飞行模式下也能听。后台播放与锁屏控制让你可以熄屏继续听下去。

### 核心特性

- **本地离线**：书库、文本解析、语音合成都留在设备端，隐私不出手机。
- **流式实时**：基于 NeuTTS 流式输出，边合成边播放；首音延迟目标是 47ms。
- **分角色朗读**：识别旁白与对话角色，为每个角色分配不同音色，也支持手动修正。
- **音色克隆**：用参考音频克隆音色，让每个角色拥有专属声音。
- **后台播放**：息屏或切换应用后继续播放，支持通知栏与锁屏控制。

### 当前状态

项目处于早期规划与起步阶段，还没有可安装的版本。欢迎点 Star 跟进进展，也欢迎在 Issue 里聊聊你的听书场景。

### 路线图

- [ ] **文本解析**：章节切分、旁白 / 对话识别、角色抽取
- [ ] **角色映射**：角色到音色配置、手动修正、多角色调度
- [ ] **NeuTTS 集成**：本地推理、流式合成与首音延迟测试
- [ ] **安卓核心**：EPUB / TXT 导入、阅读界面、播放器
- [ ] **后台播放**：MediaSession、通知栏与锁屏控制
- [ ] **音色克隆**：参考音频录制 / 导入、音色管理
- [ ] **首个版本**：可安装 APK 与演示视频

完整阶段计划见 [ROADMAP.md](ROADMAP.md)。

### 演示

<p align="center">
  <img src="docs/assets/demo-placeholder.svg" alt="CastRead demo placeholder" width="80%">
</p>

<p align="center"><sub>效果演示 GIF 待补，开发进展会第一时间更新在这里。</sub></p>

### 参与

- 有想法或需求：欢迎开 Issue。
- 想跟进进展：点一个 ⭐ Star。
- 贡献指南与许可证将在首个可用版本前补充。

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
  <img src="docs/assets/demo-placeholder.svg" alt="CastRead demo placeholder" width="80%">
</p>

<p align="center"><sub>Demo GIF coming soon — progress updates will land here first.</sub></p>

### Contributing

- Ideas and use cases: open an Issue.
- Follow progress: give the repo a ⭐ Star.
- Contribution guidelines and license will be added before the first release.

### License

TBD — to be added before the first public release.
