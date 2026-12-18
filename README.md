<div align="center">

<img src="docs/assets/app_icon.png" width="120" alt="Local Cue Word" />

# Local Cue Word · 楚白川

**手机上的离线 AI 图片打标签 + 本地大模型对话工具**

*On-device image tagger & local LLM chat for Android*

<br/>

<img alt="Android" src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white" />
<img alt="ONNX" src="https://img.shields.io/badge/Tagger-ONNX-005CED?style=for-the-badge&logo=onnx&logoColor=white" />
<img alt="llama.cpp" src="https://img.shields.io/badge/Chat-llama.cpp-7C3AED?style=for-the-badge" />
<img alt="Version" src="https://img.shields.io/badge/Version-3.9.4-FF6B35?style=for-the-badge" />
<img alt="License" src="https://img.shields.io/badge/License-GPLv3-D22128?style=for-the-badge" />

<br/>

[⬇️ 下载最新版](https://github.com/p8735489-prog/ChuBaichuan-TagAI/releases/latest) ·
[📜 更新日志](CHANGELOG.md) ·
[💬 QQ 群](https://qm.qq.com/q/6jViPcR9le) ·
[✈️ Telegram](https://t.me/Local_Cue_Word) ·
[☕ 赞助](https://www.ifdian.net/a/cubaicuan)

</div>

---

## ✨ 它是什么

选一张图，几秒钟得到可直接用于 AI 绘画的标签和提示词。**识别全程在手机本地完成，不上传图片，没网也能用。**
还能在手机上直接跑 GGUF 大模型聊天，也能接入任何 OpenAI 兼容的云端接口。

> 适合：分析参考图、整理角色设定、提取画面元素、积累常用标签库。

---

## 🧩 功能一览

### 🖼️ 图片识别
| | |
|---|---|
| 🔒 **离线本地识别** | ONNX 模型直接在手机上运行，识别角色、服装、动作、场景与画面元素 |
| 🧠 **多模型融合** | WD Tagger、Camie、PixAI、AnimeTimm 联合推理，标签覆盖更广 |
| ⚖️ **智能提示词权重** | 按识别置信度动态计算权重，不再是固定数值 |
| 🎯 **智能标签筛选** | 置信度 + 模型共识 + 重要性 + 相似度 + 冗余度，五个维度挑出最有用的标签 |
| 🔀 **全图 / 局部融合** | 整图与区域识别融合，带来源区分、语义风险评估与冲突检测 |
| 🔬 **精准模式** | YOLO 检测 + 分割 + 裁剪 + WD Tagger 联合推理，精确定位主体 |
| 🌐 **标签翻译** | 中 / 日 / 韩 / 俄等多语言翻译 |
| 📚 **批量识别 · 历史 · 收藏** | 连续识别多张图；保存历史；收藏常用标签，建立角色 / 画风 / 构图库 |

### 💬 对话与本地大模型
| | |
|---|---|
| 🤖 **本地 GGUF 推理** | 基于 llama.cpp，模型直接在手机上运行，逐字流式输出 |
| ☁️ **云端 API** | 兼容 OpenAI 格式；支持 DeepSeek 等官方联网搜索；可导入 Cherry Studio / RikkaHub 的配置 |
| 🔍 **联网搜索与引用** | Bing、DuckDuckGo、Tavily、Brave、Exa 等；回答带 `[n]` 引用与来源；支持 AI 找图 |
| ⚡ **推理优化（3.9.4）** | KV 缓存复用、按 token 管理上下文、按设备内存自动调整、KV 量化（Q8_0 / Q4_0）、GGUF 模板自动识别 |
| 📊 **实时监控** | 提示词处理速度、生成速度、KV 占用、内存，一目了然 |
| 🧰 **模型中心** | 按标签搜索 Hugging Face，官方站 / hf-mirror 多线程下载，断点续传，也可导入本地 `.gguf` |
| 💾 **历史对话** | 搜索、置顶、重命名、复制、批量管理；支持 zip 备份与还原 |

### 🛠️ 其他
- 🎨 深色模式、动态取色、自定义背景图与主题色
- 🌍 六种语言：简体中文 · 繁體中文 · English · 日本語 · 한국어 · Русский
- 🌐 局域网 HTTP API（默认关闭）：其他应用 / 设备可调用识别能力，见 [docs/LAN_API.md](docs/LAN_API.md)

---

## 🚀 快速开始

1. 下载并安装 APK
2. 打开「模型」页，下载识别模型（首次需要联网，之后完全离线）
3. 回到「识别」页，选择图片，点击识别
4. 复制、翻译、收藏、保存或分享生成的提示词

> **📦 升级到 3.9.4 必读：** 本版起更换了签名密钥，Android 不允许覆盖安装。
> 请先在旧版 **设置 → 连接与数据 → 备份** 导出 zip（需要保留 API Key 就勾选「包含密钥」）→ 卸载旧版 → 安装新版 → 在同一位置 **恢复**。

---

## 📱 运行要求

| 项目 | 要求 |
|---|---|
| 系统 | Android 8.0 及以上 |
| 本地对话 | arm64 设备，支持 ARMv8.2 点积指令（约 2018 年后的大多数芯片） |
| GPU | 有 Vulkan 时可用，驱动不接受会自动回退 CPU |
| NPU | 暂不支持高通 Hexagon（需要厂商 SDK），选择后实际使用 GPU / CPU |

其他架构仍可使用识别等全部功能，只是本地大模型对话会提示「不可用」。

---

## 🗂️ 项目结构

```text
app/src/main/java/Shirakawa/LocalCueWord/
├─ MainActivity.kt      主界面（识别 / 记录 / 模型 / 设置）
├─ ChatUi.kt            对话页、模型切换、GGUF 模型中心
├─ Backup.kt            zip 备份与还原
├─ auth/                Hugging Face 令牌、Android Keystore 加密存储
├─ lan/                 局域网 HTTP API（端口 5488）与前台服务
├─ llm/                 纯 Kotlin 核心：HF 客户端、下载器、对话控制、智能体、搜索、llama.cpp 桥接
└─ ml/ model/ ui/       ONNX 打标签、模型、主题
app/src/main/cpp/       llama.cpp JNI（构建时由 CMake 拉取 llama.cpp）
docs/                   局域网 API、开发笔记
```

---

## 🔐 安全与隐私

- 图片识别在本地完成，**不上传任何图片**
- API Key、搜索 Key、Hugging Face Token、局域网口令使用 **Android Keystore** 加密保存
- 公网接口强制 **HTTPS**；Hugging Face 令牌只发往 huggingface.co
- 局域网 API 默认关闭；开启后需要口令，并带有限频、连接数上限与请求体大小限制（注意：局域网模式是明文 HTTP，请只在可信网络使用）
- 正式版统一使用新密钥签名，仓库中不保存任何密钥

---

## 🤖 支持的模型

<details>
<summary><b>打标签模型（ONNX）</b></summary>

| 模型 | 系列 | 大小 | 精度 | 来源 |
| --- | --- | --- | --- | --- |
| WD EVA02 Large Tagger v3 | WD v3 | ~1.4GB | ★★★★★ | [SmilingWolf/wd-eva02-large-tagger-v3](https://huggingface.co/SmilingWolf/wd-eva02-large-tagger-v3) |
| WD ConvNeXt Tagger v3 | WD v3 | ~377MB | ★★★★☆ | [SmilingWolf/wd-convnext-tagger-v3](https://huggingface.co/SmilingWolf/wd-convnext-tagger-v3) |
| WD SwinV2 Tagger v3 | WD v3 | ~342MB | ★★★★ | [SmilingWolf/wd-swinv2-tagger-v3](https://huggingface.co/SmilingWolf/wd-swinv2-tagger-v3) |
| WD ViT Tagger v3 | WD v3 | ~327MB | ★★★☆ | [SmilingWolf/wd-vit-tagger-v3](https://huggingface.co/SmilingWolf/wd-vit-tagger-v3) |
| WD v1.4 MOAT Tagger v2 | WD v1.4 | ~300MB | ★★★☆ | [SmilingWolf/wd-v1-4-moat-tagger-v2](https://huggingface.co/SmilingWolf/wd-v1-4-moat-tagger-v2) |
| WD v1.4 ConvNeXtV2 Tagger v2 | WD v1.4 | ~300MB | ★★★ | [SmilingWolf/wd-v1-4-convnextv2-tagger-v2](https://huggingface.co/SmilingWolf/wd-v1-4-convnextv2-tagger-v2) |
| WD v1.4 ConvNeXt Tagger v2 | WD v1.4 | ~300MB | ★★★ | [SmilingWolf/wd-v1-4-convnext-tagger-v2](https://huggingface.co/SmilingWolf/wd-v1-4-convnext-tagger-v2) |
| WD v1.4 SwinV2 Tagger v2 | WD v1.4 | ~300MB | ★★☆ | [SmilingWolf/wd-v1-4-swinv2-tagger-v2](https://huggingface.co/SmilingWolf/wd-v1-4-swinv2-tagger-v2) |
| WD v1.4 ViT Tagger v2 | WD v1.4 | ~300MB | ★★☆ | [SmilingWolf/wd-v1-4-vit-tagger-v2](https://huggingface.co/SmilingWolf/wd-v1-4-vit-tagger-v2) |
| WD v1.4 ViT Tagger | WD v1.4 | ~300MB | ★★ | [SmilingWolf/wd-v1-4-vit-tagger](https://huggingface.co/SmilingWolf/wd-v1-4-vit-tagger) |
| Camie Tagger v2 | Camie | ~430MB | ★★★★☆ | [Camais03/camie-tagger-v2](https://huggingface.co/Camais03/camie-tagger-v2) |
| PixAI Tagger v0.9 | PixAI | ~380MB | ★★★★ | [deepghs/pixai-tagger-v0.9-onnx](https://huggingface.co/deepghs/pixai-tagger-v0.9-onnx) |
| AnimeTimm ResNet34 DBv4-full | AnimeTimm | ~350MB | ★★★★ | [animetimm/resnet34.dbv4-full](https://huggingface.co/animetimm/resnet34.dbv4-full) |

</details>

<details>
<summary><b>检测与分割模型（精准模式）</b></summary>

| 模型 | 大小 | 说明 |
| --- | --- | --- |
| YOLO11n | ~3MB | 极速检测 |
| YOLO11s | ~9MB | 速度与精度均衡 |
| YOLO11m | ~20MB | 精度更高 |
| YOLOv8n | ~6MB | 经典 v8 Nano 检测 |
| YOLO11n-seg | ~4MB | 实例分割，人物蒙版 |
| YOLO11s-seg | ~11MB | 更精细的蒙版 |
| YOLOv8n-seg | ~6MB | 经典 v8 Nano 分割 |

</details>

<details>
<summary><b>聊天模型（GGUF）</b></summary>

任意 `.gguf` 模型均可：在「模型」页按标签搜索 Hugging Face 下载，或导入本地文件。聊天模板读取自模型本身。

</details>

---

## 📝 更新亮点

**3.9.4**　KV 缓存复用 · token 级上下文管理 · 推理实时监控 · 界面重排与动画 · Keystore 加密凭据 · 局域网 API 加固 · 签名密钥更换
完整历史见 [CHANGELOG.md](CHANGELOG.md)。

---

## 💬 社区

| 平台 | 链接 |
| --- | --- |
| QQ 群 | https://qm.qq.com/q/6jViPcR9le |
| Telegram | https://t.me/Local_Cue_Word |
| GitHub | https://github.com/p8735489-prog/ChuBaichuan-TagAI |
| 赞助 | https://www.ifdian.net/a/cubaicuan |

---

## 🙏 致谢

| 项目 / 服务 | 说明 | 链接 |
| --- | --- | --- |
| ONNX Runtime | 跨平台推理引擎，本地识别的核心 | https://onnxruntime.ai |
| WD Tagger 系列 | SmilingWolf 的 Danbooru 标签识别模型 | https://huggingface.co/SmilingWolf |
| Camie Tagger | Camais03 的标签识别模型 | https://huggingface.co/Camais03/camie-tagger-v2 |
| PixAI Tagger | 动漫插画标签模型（deepghs 的 ONNX 版本） | https://huggingface.co/deepghs/pixai-tagger-v0.9-onnx |
| AnimeTimm | animetimm 的 ResNet34 DBv4 标签模型 | https://huggingface.co/animetimm/resnet34.dbv4-full |
| YOLO11 / YOLOv8 | Ultralytics 的检测与分割模型 | https://github.com/ultralytics/ultralytics |
| MyMemory | 多语言标签翻译服务 | https://mymemory.translated.net/doc/spec.php |
| llama.cpp | 本地 GGUF 推理引擎（MIT，© The ggml authors） | https://github.com/ggml-org/llama.cpp |
| PocketPal AI | 端侧对话交互参考（仅学习思路，未复制代码） | https://github.com/a-ghorbani/pocketpal-ai |
| 今日诗词 | 首页随机古诗词 | https://www.jinrishici.com |

---

## 📄 许可证

本项目采用 **GNU General Public License v3.0**，详见 [LICENSE](LICENSE)。3.7.x 及以前为 Apache-2.0；自 3.8.0 起改为 GPLv3，以便引入 [Agora](https://github.com/newo-ether/Agora) 的 GPLv3 代码。第三方组件保留各自许可证，见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

<details>
<summary><b>English summary</b></summary>

**Local Cue Word** is an Android app that tags images fully on-device (ONNX: WD Tagger, Camie, PixAI, AnimeTimm) and organizes the tags into prompts for AI painting. It also runs GGUF chat models locally through llama.cpp (KV-cache reuse, token-based context management, KV quantization, live performance monitor) and works with any OpenAI-compatible API, including web search with citations. Credentials are stored with Android Keystore, public endpoints require HTTPS, and the optional LAN API is off by default. Android 8.0+, GPLv3. Download from [Releases](https://github.com/p8735489-prog/ChuBaichuan-TagAI/releases/latest).

</details>
