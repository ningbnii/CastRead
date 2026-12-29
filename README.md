<p align="center">
  <img src="docs/assets/banner.svg" alt="CastRead banner" width="100%">
</p>

<h1 align="center">CastRead</h1>

<p align="center"><strong>CastRead — 安卓本地听书，基于 NeuTTS 的分角色实时朗读。</strong></p>

<p align="center">
  <em>Android local audiobook reader with NeuTTS — offline, streaming, multi-role voice.</em>
</p>

<p align="center">
  <img alt="Status: early development" src="https://img.shields.io/badge/status-early%20development-orange">
  <img alt="Platform: Android" src="https://img.shields.io/badge/platform-Android-3DDC84">
  <img alt="TTS: NeuTTS" src="https://img.shields.io/badge/TTS-NeuTTS-7DD3FC">
</p>

> 🚧 **早期开发中，欢迎 Star 关注进展。** 代码尚未公开，当前仓库用于项目占位与公开路线图。

## 这是什么

CastRead 是一个**安卓本地听书应用**：把 EPUB / TXT 等书籍导入手机，在设备端完成文本解析与语音合成，并把旁白、对话角色自动映射到不同音色，实现真正的**分角色朗读**。不依赖云端 TTS，断网也能听。

## 核心特性

- **本地离线**：书库、文本解析、语音合成全部在设备端完成，保护隐私、无需联网。
- **流式实时**：基于 NeuTTS 流式输出，边合成边播放；首音延迟目标是 **47ms**。
- **分角色朗读**：识别旁白与对话角色，为每个角色分配不同音色，可手动校正。
- **音色克隆**：用参考音频克隆音色，让角色拥有专属声音。
- **后台播放**：息屏 / 切换应用后继续播放，支持通知栏与锁屏控制。

## 状态

🚧 **早期开发中** —— 项目处于规划和起步阶段，尚未发布可用版本。欢迎通过 Star、Issue 或讨论区提出建议与使用场景。

## 路线图

- [ ] **文本解析**：章节切分、旁白 / 对话识别、角色抽取
- [ ] **角色映射**：角色到音色配置、手动修正、多角色调度
- [ ] **NeuTTS 集成**：本地推理、流式合成与首音延迟测试
- [ ] **安卓核心**：书库导入（EPUB / TXT）、阅读界面、播放器
- [ ] **后台播放**：MediaSession、通知栏与锁屏控制
- [ ] **音色克隆**：参考音频录制 / 导入、音色管理
- [ ] **首个版本**：可安装 APK 与演示视频

更详细的阶段计划见 [ROADMAP.md](ROADMAP.md)。

## 演示

<p align="center">
  <img src="docs/assets/demo-placeholder.svg" alt="CastRead demo placeholder" width="80%">
</p>

<p align="center"><sub>效果演示 GIF 待补，开发进展会第一时间更新在这里。</sub></p>

## 搜索关键词

安卓听书 · 本地 TTS · 离线语音合成 · NeuTTS Air · 分角色朗读 · 角色配音 · 音色克隆 · 后台播放 · 锁屏控制 · Android audiobook · local TTS · offline text-to-speech · multi-role narration · voice cloning

## 参与

- 有想法或需求：欢迎开 Issue。
- 想跟进进展：点一个 ⭐ Star。
- 贡献指南与许可证将在首个可用版本前补充。
