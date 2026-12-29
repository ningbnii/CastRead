<p align="center">
  <img src="docs/assets/banner-zh-CN.svg" alt="CastRead banner" width="100%">
</p>

# CastRead

> 安卓本地听书，基于 NeuTTS 的分角色实时朗读  
> Android local audiobook reader with NeuTTS — offline, streaming, multi-role voice.

<p align="center">
  <img alt="Status: early development" src="https://img.shields.io/badge/status-early%20development-orange">
  <img alt="Platform: Android" src="https://img.shields.io/badge/platform-Android-3DDC84">
  <img alt="TTS: NeuTTS" src="https://img.shields.io/badge/TTS-NeuTTS-7DD3FC">
</p>

<p align="center"><a href="README.md">English</a> · <strong>简体中文</strong></p>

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

完整阶段计划见 [ROADMAP.zh-CN.md](ROADMAP.zh-CN.md)。

### 演示

<p align="center">
  <img src="docs/assets/demo-placeholder-zh-CN.svg" alt="CastRead demo placeholder" width="80%">
</p>

<p align="center"><sub>效果演示 GIF 待补，开发进展会第一时间更新在这里。</sub></p>

### 参与

- 有想法或需求：欢迎开 Issue。
- 想跟进进展：点一个 ⭐ Star。
- 贡献指南与许可证将在首个可用版本前补充。

---

<p align="center"><a href="README.md">Read the English README →</a></p>
