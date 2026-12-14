<div align="center">

# GameSubtitleAssistant

[![Rust](https://img.shields.io/badge/build_with-Rust-orange)](https://rust-lang.org/)
[![Vue](https://img.shields.io/badge/Vue-3.5+-4FC08D.svg)](https://vuejs.org/)
[![Tauri](https://img.shields.io/badge/Tauri-2.0-yellow)](https://tauri.app/)
[![Platform](https://img.shields.io/badge/Platform-Windows-blue.svg)](https://www.microsoft.com/zh-cn/windows/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](https://mit-license.org/)

**完全离线运行的 AI 游戏剧情字幕生产工作站。**

**中文** | [English](README_EN.md)

</div>

GameSubtitleAssistant 面向游戏剧情实况翻译（烤肉）、切片和字幕组创作者，把「观看录播 → （截图 OCR → 复制文本 → 找角色名）（此三步可概括为游戏语料收集） → 人工打轴 → 翻译整理 → 导出字幕」的人工流程，压缩为一条 AI 辅助流水线：

```
视频输入 ──► 剧情文字识别(OCR) + 打轴+转写(语音 ASR / 画面嵌字 OCR)
        ──► AI 融合(文本替换) ──► 人工校正 ──► SRT / ASS / LRC / TXT
```

### **无需账号、无需 API Key、不上传视频、不依赖云端服务**——所有 AI 推理（OCR / ASR / 说话人分离 / 多语言向量召回对齐）**均在本地完成**。
### [（点击跳转使用指南）](#使用指南)

> ⚠️ 当前版本 **v1.0.0**，仅支持 Windows 10/11 x64。**安装包见 [Releases](https://github.com/RPeGio/AIGameSubtitleAssistant/releases)**：首次启动会进入「准备工作」页，自动下载并校验 AI 运行时（内嵌 Python + OCR / MOSS / 向量融合模型，约 4 GB 下载、约 5 GB 占用，支持镜像与断点续传），装完即可用。源码开发见[快速开始](#快速开始)。

## 功能特性

- **文本语料收集（OCR）**：对剧情录屏框选游戏字幕区域，通过变化检测跳过未变化帧，PaddleOCR 识别 + 多数投票合并，产出与时间轴解耦的「可靠游戏文本」；在其它平台已有游戏语料的情况下也支持直接识别字幕截图或粘贴/导入纯文本。
- **打轴+转写**：切片视频的转写侧（时间轴来源）有**两种可选方案**（并列，可同时存在于同一工程，融合侧统一消费）——**语音 ASR**（有配音：时间轴来自语音活动）：引擎为 MOSS-Transcribe-Diarize 0.9B（说话人分离自动，cpu / cuda / vulkan 三后端自动选优；FunASR 已弃用、不再分发）；一键把每条说话人轨标记为「游戏内容」（提供时间轴参与融合）或「主播语音」（仅供字幕转写导出）。
- **嵌字 OCR（embed_ocr）**（无配音：时间轴来自画面文字变化）：对切片视频框选画面内嵌字幕区域跑 OCR，产出嵌字轨——与 ASR 轨并存，供融合作为游戏内容段。
- **AI 融合**：用可靠语料替换转写侧文本、时间轴沿用转写侧。实现为**本地多语言向量召回（multilingual-e5-small qint8，ONNX / CPU）+ 统一转移 DP**：逐段在语料中召回候选，再由全局单调 DP（前进 / 复用 / 回退 / 不配）求整体最优路径，命中段由代码**逐字复制语料原文**（不产出角色名）。四案例计分段 **210/236**，开启「该不配」掩码后 **226/236（95.8%）**。融合后同页给出**置信度审计表**——按风险分层罗列可疑段（掩码 / 回退 / 复用 / 未命中 / 低分），支持**保留 / 候选替换 / 全语料选择 / 不配**四种人工裁决，改判结果随工程持久化。历史 LLM 路线（llama.cpp + Qwen2.5-3B 按编号对应）实测**未做跨语言语义对齐**（见 [benchmark/FUSE_PIPELINE_DEFECTS.md](benchmark/FUSE_PIPELINE_DEFECTS.md) F13），已退役。
- **时间轴编辑**：多轨时间轴（分割 / 合并 / 拖拽 / 吸附 / 分段互换）、视频预览联动、撤销重做、逐条校对列表。
- **导出**：单轨导出 SRT / ASS / LRC / TXT。
- **工程化**：项目数据（`<项目名>.gsa` 单文件：魔数头 + JSON）1 秒防抖自动保存 + Ctrl+S 手动保存，最近项目列表。

## 工作流

应用按「四页工作台」组织，侧边栏按序导航：

```
① 文本语料 Corpus ──► ② 打轴+转写 ────────► ③ AI 融合 Fuse ──► ④ 时间轴编辑 Editor
  剧情录屏 OCR /        ASR（有配音）/        可靠文本替换      校对 + 导出
  截图 OCR / 手动文本   嵌字 OCR（无配音）     转写文本(留时间轴) 最终字幕
```

项目挂载**两个视频源**：`source`（剧情录屏，语料 OCR 的对象，与时间轴解耦）与 `clip`（要烤制的切片视频，全局时间轴基准）。融合产物写入唯一的「最终字幕」轨，在编辑页校对后导出。

## 环境要求

| 依赖 | 说明 |
|---|---|
| Windows 10/11 x64 | 目前唯一支持平台（内嵌 Python 为 win_amd64，脚本为 PowerShell） |
| [Node.js](https://nodejs.org/) 18+（建议 20 LTS）+ [pnpm](https://pnpm.io/) | 前端构建 |
| Rust stable（MSVC 工具链） | 桌面端编译，见 [Tauri 前置要求](https://tauri.app/zh-cn/start/prerequisites/) |
| FFmpeg + ffprobe | **已内嵌**（LGPL 共享构建，随安装包分发，见 [THIRD_PARTY.md](THIRD_PARTY.md)）——`src-tauri/resources/ffmpeg/` 不入库，源码检出后**必须先跑** `scripts/fetch_ffmpeg.ps1`，否则 `cargo build` / `cargo test` 会在构建脚本阶段失败；只有运行时装不上内嵌二进制才回退系统 `PATH` |
| NVIDIA GPU（可选） | MOSS 支持 cpu / cuda / vulkan 三种后端（首次启动自检自动选最优，无 GPU 用 cpu，转写时间延长数倍） |

各 AI 模块合计占用 13.9 GB 左右磁盘空间（模型 + Python 依赖）；向量融合的 E5-small qint8 模型另约 113 MB。

## 快速开始

### 方式一：安装包（推荐）

从 [Releases](https://github.com/RPeGio/AIGameSubtitleAssistant/releases) 下载 `GameSubtitleAssistant_1.0.0_x64-setup.exe`（NSIS）安装后直接启动。首次启动会停在「准备工作」页自动装齐运行时；失败可「先跳过」进受限模式，之后在欢迎页「重新准备」或在设置面板里重试、搬家或换下载源。

### 方式二：源码

```powershell
git clone https://github.com/RPeGio/AIGameSubtitleAssistant.git
cd AIGameSubtitleAssistant
pnpm install
```

AI 运行环境由 `scripts/bootstrap_runtime.ps1` 按 `src-tauri/resources/runtime/manifest.json` 统一装到 `runtime/` 目录（已 gitignore）——内嵌 Python、OCR 依赖、MOSS 二进制与模型、e5-small 向量模型一次装齐，并自动校验 SHA256、分段续传、多源择优：

```powershell
powershell -ExecutionPolicy Bypass -File scripts/bootstrap_runtime.ps1
```

常用参数：`-Items moss,models-moss,deps-ocr,deps-embed`（只装部分条目）、`-Flavor auto|cpu|cuda|vulkan`（默认 `auto`，按本机探测）、`-Source auto|mirror|direct`、`-Mirror ""`（直连；默认走 gh-proxy 镜像）、`-PipMirror <index-url>`（CUDA 运行库的 PyPI 源）、`-SegmentMB <n>`（分段大小）、`-Force`（重装/重下）、`-NoResume`（丢弃已下分段）。详见脚本头部注释与 [docs/RUNTIME_BOOTSTRAP_CONTRACT.md](docs/RUNTIME_BOOTSTRAP_CONTRACT.md)。

> 已弃用、不参与分发：FunASR（`bootstrap_funasr.ps1`）与本地 LLM（`bootstrap_llm.ps1`，llama.cpp + Qwen2.5-3B）。
> 两个脚本仍留在仓库里，仅用于开发期复现历史问题；产品构建与运行时清单都不会引用它们。

启动开发模式或构建：

```powershell
pnpm tauri dev     # 开发模式
pnpm tauri build   # 产出 NSIS / MSI 安装包到 src-tauri/target/release/bundle/
```

## 使用指南

1. **创建项目**：欢迎页「创建新项目」，选择保存文件夹（项目数据保存在其中的 `<项目名>.gsa`；同一文件夹可共存多个项目）。
2. **导入视频**：语料页导入剧情录屏（source）；打轴+转写页导入切片视频（clip）。
3. **① 文本语料**：框选字幕区域 + 时间段，跑 OCR 收集可靠文本；或识别字幕截图 / 粘贴纯文本。
4. **② 打轴+转写**：按素材选方案（两者可并用）——有配音跑 ASR（选引擎 / 说话人上限 / 语言），把含游戏语音的轨标记为「游戏内容」；无配音（或画面本身有嵌字）时框选内嵌字幕区域跑嵌字 OCR。
5. **③ AI 融合**：语料与时间轴双就绪后开始融合，得到以转写 / 内嵌时间轴为准、文本来自可靠语料的最终字幕段；同页**审计表**按风险分层复核（保留 / 候选替换 / 全语料选择 / 不配）。
6. **④ 时间轴编辑**：逐条校对（改文本 / 角色、分割、合并、删除），导出 SRT / ASS / LRC / TXT。

## 项目结构

```
├── src/                    # Vue 3 前端（视图 / 组件 / stores / 路由）
├── src-tauri/              # Rust 后端
│   └── src/
│       ├── video/          # ffprobe 元数据、帧/音频提取
│       ├── ocr/            # OCR 流水线（抽帧→变化检测→识别→合并）
│       ├── asr/            # ASR 调度（双引擎）
│       ├── llm/            # llama.cpp 调用（融合能力测试台）
│       ├── fuse/           # AI 融合（向量召回 + 统一转移 DP）
│       ├── export/         # SRT/ASS/LRC/TXT 导出
│       ├── project/        # 项目数据模型与持久化
│       └── ai_runtime/     # AI 运行时（provider 抽象、配置、worker 子进程）
├── scripts/                # 环境引导脚本（bootstrap_*.ps1）与 Python worker
├── runtime/                # 本地 AI 运行环境（脚本生成，gitignored）
└── docs/
│   ├── GameSubtitleAssistant_Plan.md  # 项目计划书
```

## 文档

- [GameSubtitleAssistant_Plan.md](docs/GameSubtitleAssistant_Plan.md) — 项目定位、架构设计与分阶段计划
- [docs/development.md](docs/development.md) — 开发文档（架构 / 数据模型 / 流水线细节 / 测试）
- [benchmark/README.md](benchmark/README.md) — 质量基准与融合对齐路线的验证记录
- [CONTRIBUTING.md](CONTRIBUTING.md) — 参与贡献
- [THIRD_PARTY.md](THIRD_PARTY.md) — 第三方组件与模型许可证

## 路线图

**已完成**：四页工作台全链路（语料 → 打轴+转写 → 融合 → 编辑导出）、OCR 流水线（区域框选 / 变化检测 / 多数投票 / 多帧合并）、MOSS ASR 引擎与说话人分离（cpu / cuda / vulkan 自动选优）、嵌字 OCR 轴、AI 融合（本地向量召回 + 统一转移 DP，含**融合后置信度审计表**）、多轨时间轴编辑与撤销重做、单轨多格式导出、自动保存、**运行时安装器与首启准备页（v1.0.0 起提供安装包）**。

**进行中 / 待改进**：融合置信度信号的进一步标定——`score` 不是正确性判据，审计表分层只作提示（依据见 [benchmark/FUSE_THRESHOLD_CALIBRATION.md](benchmark/FUSE_THRESHOLD_CALIBRATION.md) §7.9⑥）。

**未来计划**：翻译辅助与双语字幕、更多导出格式（Premiere XML / DaVinci Resolve XML / Aegisub）、应用内模型管理、TTS 与声音克隆（见计划书 Phase 7）。

## 已知限制

- 仅支持 Windows；macOS / Linux 需要移植引导脚本与运行时。
- 安装包内置的是引导脚本与运行时清单，**AI 运行时（Python + 模型 + CUDA 运行库）在首次启动时下载**（约 4 GB 下载 / 约 5 GB 占用），离线机器需自行准备 `runtime/` 目录；运行时可在设置面板里整体搬家到其它盘。
- FFmpeg/ffprobe 已内嵌（LGPL 共享构建，随安装包分发）；`src-tauri/resources/ffmpeg/` 不入库，源码检出后**必须先跑** `scripts/fetch_ffmpeg.ps1`——缺了它 `cargo build` / `cargo test` 会在构建脚本阶段直接失败；只有运行时找不到内嵌二进制才回退 `PATH`。
- 融合产出仍需逐条人工校对：`score` 在任何阈值下的精确率都接近错误基准率（4.2%），**不能作为正确性判据**，审计表只提供结构化分层提示（依据见 [benchmark/FUSE_THRESHOLD_CALIBRATION.md](benchmark/FUSE_THRESHOLD_CALIBRATION.md) §7.9⑥）；「同台词跨说话人」场景（[F14](benchmark/FUSE_PIPELINE_DEFECTS.md)）错绑行的文本逐字相同、字幕内容不受影响，但审计表的说话人归属展示可能不准，该场景经实验否决算法侧修复、走人工裁决。
- 本地 LLM（llama.cpp + Qwen2.5-3B-Instruct）**已退役、不参与分发**：历史实现仅保留在代码里作融合能力测试台，Qwen 采用 **Qwen Research 许可**（商用需另行授权），详见 [THIRD_PARTY.md](THIRD_PARTY.md)。

## 许可证

本项目源代码以 [MIT License](LICENSE) 发布。第三方依赖与模型（PaddleOCR、FunASR、MOSS、llama.cpp、Qwen 等）各自保留其原始许可证——若你在 `runtime/` 中下载使用它们，请遵守对应条款，详见 [THIRD_PARTY.md](THIRD_PARTY.md)。

## 致谢

本项目的 AI 能力建立在以下优秀开源项目之上：
- [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)
- [FunASR](https://github.com/modelscope/FunASR)
- [MOSS-Transcribe-Diarize](https://github.com/OpenMOSS/MOSS-Transcribe-Diarize) / [moss-transcribe.cpp](https://github.com/mudler/moss-transcribe.cpp)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [WeSpeaker](https://github.com/wenet-e2e/wespeaker)
- [Silero VAD](https://github.com/snakers4/silero-vad)