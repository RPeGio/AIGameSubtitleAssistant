# 开发文档

[English](development_EN.md) | 中文

本文面向想理解代码结构或参与开发的协作者。项目愿景与分阶段计划见 [GameSubtitleAssistant_Plan.md](GameSubtitleAssistant_Plan.md)，上手使用见 [README](../README.md)。

## 技术栈

| 层 | 技术 |
|---|---|
| 桌面壳 | Tauri 2（`protocol-asset`、dialog / opener 插件） |
| 前端 | Vue 3 + TypeScript + Pinia + Vue Router + Naive UI + Tailwind CSS 4 + Vite 6 |
| 后端 | Rust 2021（tauri / serde / image / uuid） |
| AI | PaddleOCR（Python worker）、MOSS（ASR，唯一引擎）、multilingual-e5-small + 统一转移 DP（融合）。<br>FunASR 与 llama.cpp + Qwen2.5-3B 已退役、不参与分发（代码保留，见下文「已退役组件」） |

约束：**完全离线**。Rust 侧无 HTTP 客户端，应用不做任何网络请求；所有 AI 能力通过本地子进程实现。

## 总体架构

```
┌─────────────────────────────────────────────────────────────┐
│ 前端 (Vue 3)                                                │
│  ProjectLayout = AppSidebar + 工作区视图 + ReviewPane        │
│  stores: project(项目态+自动保存) / timeline(多实例,inject)  │
└──────────────┬──────────────────────────────────────────────┘
               │ invoke() 命令 / listen() 事件（ocr-progress 等）
┌──────────────▼──────────────────────────────────────────────┐
│ Rust 后端 (src-tauri)                                       │
│  video ── ffmpeg/ffprobe（内嵌 resources/ffmpeg/，回退 PATH）  │
│  ocr / asr / llm / fuse ── 各自的 pipeline + 进度事件        │
│  ai_runtime ── provider trait + manager + runtime 配置      │
│  project / export ── <项目名>.gsa 持久化 / 字幕导出          │
└──────────────┬──────────────────────────────────────────────┘
               │ 子进程 + stdio（无端口/HTTP）
┌──────────────▼──────────────────────────────────────────────┐
│ runtime/（bootstrap 脚本生成）                                │
│  python/ + deps/            ← PaddleOCR worker（常驻）       │
│  deps_funasr/ + models/     ← funasr_worker.py（一次性）     │
│  deps_embed/ + models/embed/ ← embed_worker.py（一次性，融合）│
│  bin/moss-transcribe.exe    ← MOSS CLI（一次性）             │
│  bin/llm/llama-cli.exe      ← llama.cpp（一次性，测试台）    │
└─────────────────────────────────────────────────────────────┘
```

## 后端模块地图

| 模块 | 职责 |
|---|---|
| `src-tauri/src/video/mod.rs` | ffprobe 元数据（`get_video_metadata`）；帧提取 / 音频提取供 OCR / ASR 复用；FFmpeg 定位在 `video/ffmpeg_locator.rs`：内嵌 `resources/ffmpeg/`（随安装包分发）→ 系统 PATH，找不到报 `FFMPEG_NOT_FOUND` |
| `src-tauri/src/ocr/`（`mod.rs` 门面 + `params`/`pipeline`/`merge`/`refine`/`correct`/`commands` 子模块） | 完整 OCR 流水线 `run_ocr`（后台线程 + `ocr-progress` 事件）：抽帧 → 变化检测 → 窗口精化 → OCR → 合并；`run_ocr_images` 直接识别截图；`approve_corpus_diff` 采纳语料纠正（替换规则的单一实现，与基准共用） |
| `src-tauri/src/ai_runtime/dhash.rs` | 帧裁切区域的 64-bit dHash + 汉明距离变化判定 |
| `src-tauri/src/ai_runtime/mod.rs` | AI Runtime 骨架：OCR/ASR/LLM 的 provider trait + manager + NoneProvider 占位（环境未就绪时保证可编译、返回"未就绪"） |
| `src-tauri/src/ai_runtime/paddle.rs` | PaddleOCR worker provider：常驻子进程，JSON lines over stdio（`{"id":1,"images":[...]}` / `ping` / `shutdown`） |
| `src-tauri/src/ai_runtime/funasr.rs` | FunASR provider：一次性 `funasr_worker.py <wav>`，stdout 输出 JSON 段数组；启动前清理孤儿 worker 进程 |
| `src-tauri/src/ai_runtime/moss.rs` | MOSS CLI provider：`moss-transcribe transcribe <model.gguf> <audio.wav> --format json`；转写前清理残留进程 |
| `src-tauri/src/ai_runtime/llm.rs` | llama.cpp provider：一次性 `llama-cli -m <model> -p <prompt> -st -n <tokens> --no-display-prompt`（融合能力测试台用，产品融合不再依赖） |
| `src-tauri/src/ai_runtime/embed.rs` | 向量融合 provider：一次性 `embed_worker.py <in.json> <out.json>`（E5-small 编码 + 统一转移 DP）；出参逐段含 `ocr_index` / `score` / `product_text` / `candidates` / `masked` / `transition` / `reused` / `source_text` 与统计 |
| `src-tauri/src/ai_runtime/config.rs` | `RuntimeConfig`：runtime 目录与各 provider 路径/参数的解析与校验（见下文） |
| `src-tauri/src/asr/mod.rs` | `run_asr`：音频提取（RAII 临时目录）→ 按参数选引擎 → `AsrSegment` 列表；重入守卫 + 取消（`asr_cancel`） |
| `src-tauri/src/llm/mod.rs` | `run_llm`：单次 prompt 推理（前端测试台用）；`llm-progress` 事件 |
| `src-tauri/src/fuse/mod.rs` | `run_fuse`：向量召回 + 统一转移 DP 融合，产出最终字幕段与审计元数据（详见[融合流水线](#融合流水线fuse)） |
| `src-tauri/src/project/mod.rs` | Project / Track / TimelineEvent 数据模型、`<项目名>.gsa` 读写（魔数头 `GSA-PROJECT v1` + JSON 主体，原子写）、最近项目列表 |
| `src-tauri/src/export/mod.rs` | `export_track_subtitle`：单轨导出 SRT / ASS / LRC / TXT（SRT/LRC/TXT 带 UTF-8 BOM 防播放器按 GBK 误读；ASS 固定样式并转义 `\` / `{}`） |

`subtitle/`、`timeline/` 是空壳注释模块：字幕生成实际在 `export`，时间轴实际在前端 store。

## AI Runtime 层

### runtime/ 目录

```
runtime/
├── config.json          # 唯一配置文件（bootstrap 脚本合并写入）
├── .installed.json      # 一键安装器的落盘状态（哪些条目装了、hash、时间）
├── python/              # 内嵌 CPython 3.12.10（NuGet 包解压；现随 OCR 包分发）
├── deps/                # OCR pip 依赖（--target 隔离；现随 OCR 包分发）
├── deps_gpu/            # OCR GPU 专有件（可选，随 OCR 的 cuda 包分发；运行时 PYTHONPATH=deps_gpu;deps）
├── deps_funasr/         # 【已退役】FunASR pip 依赖（脚本保留，产品不再安装）
├── deps_embed/          # 向量召回 pip 依赖（onnxruntime CPU + tokenizers；现随 embed 包分发）
├── models/
│   ├── paddleocr/       # PP-OCRv5 缓存（随 OCR 包分发）
│   ├── funasr/          # 【已退役】Fun-ASR-Nano + VAD + 说话人模型
│   ├── embed/           # multilingual-e5-small（ONNX qint8；现随 embed 包分发）
│   ├── moss/            # moss-transcribe-q5_k.gguf（随 runtime manifest 分发）
│   └── qwen/            # 【已退役】qwen2.5-3b-instruct（历史测试台）
├── worker/              # bootstrap 拷贝的 worker 脚本
└── bin/                 # moss-transcribe.exe（+ ggml 后端 DLL）、bin/llm/（【已退役】llama.cpp）
```

> **首次启动即装齐**：`scripts/bootstrap_runtime.ps1` 按 `src-tauri/resources/runtime/manifest.json`
> 下载 `moss`（按设备选 cpu/cuda/vulkan）、`models-moss`（gguf）、OCR 两包
> （`deps-ocr` / `deps-ocr-gpu`；后者 `optional`，非 NVIDIA 机器自动跳过）与向量融合包
> `deps-embed`（26 个 CPU 包 + e5-small 模型 + worker，复用 OCR 包的 `python/`），校验 SHA256 后解压。
> **CUDA/cuDNN 运行库不打包分发**（CUDA EULA 1.2.2 禁止当独立产品公开分发），装完 OCR 后由安装器
> 用 `pip` 从 PyPI 镜像现拉 8 个 `nvidia-*` 轮子（约 1.7 GB，缺省华为云源，`--require-hashes`）。
> 开发期仍可用 `scripts/bootstrap_ocr.ps1` 等分步脚本自行搭建。
> 网络差也不用担心断流：下载器按 64 MB 分段、断点续传（缓存 `<runtime>\.downloads\`），
> 并可 `-SegmentMB` / `-NoResume` / `-MaxAttempts` 调整；多源用清单里的 `urls[]`（见契约 §4.5）。
> **选源靠实测而不是顺序**：`-ProbeMB`（默认 2 MB）先对每个候选发一个小 Range 请求测速、按实测
> 排序再下（白天 ESA 快、夜间 gh-proxy 快，固定顺序会选错），`-ProbeMB 0` 可关掉。
> 发版物的打包方式见 `scripts/package_ocr_runtime.ps1`（§8.11）与
> `scripts/package_embed_runtime.ps1`（§8.12）。
> **国内加速**：清单每条资产的 `urls[]` 是三级冗余 —— 第一项 **ModelScope 魔搭**（2026-11-14 起，
> `https://modelscope.cn/datasets/RPeGio/gsa-runtime/resolve/master/…`，匿名可下、支持 Range、
> 实测夜间 7.88 MB/s 而同期 GitHub/ESA 只有 0.09–0.13 MB/s），第二项阿里云 ESA 镜像
> （`https://dl.rpegio.top/…`，白天 10 MB/s 量级），第三项 GitHub Releases 兜底。
> 详见 §8.13 与 §8.14。

### config.json 关键字段

| 字段 | 说明 |
|---|---|
| `python_path` / `worker_script` / `deps_dir` / `model_dir` | OCR worker 相关（相对 runtime 目录） |
| `ocr_model` | `mobile`（默认）或 `server`（PP-OCRv5 档位） |
| `language` / `dev_debug` | OCR 语言、调试帧落盘（`temp/`） |
| `moss_binary` / `moss_model` / `moss_threads` / `moss_device` | MOSS 配置；`moss_device`：空=auto（ggml 自选）/ cpu / cuda / vulkan（显式请求不可用时硬报错，见下节） |
| `llm_binary` / `llm_model` / `llm_threads` | 【已退役】llama.cpp 配置（仅历史测试台） |
| `asr_provider` | `moss` / 空=自动（`funasr` 已退役，仅作兼容值） |
| `funasr_worker` / `funasr_deps` / `funasr_model_dir` / `funasr_device` / `funasr_language` / `funasr_timeout_minutes` | 【已退役】FunASR 配置 |
| `embed_worker` / `embed_model` / `embed_tokenizer` / `embed_deps_dir` | 融合 worker 脚本 / E5-small 模型 / 分词器 / 依赖路径；由 `bootstrap_embed.ps1` 写入，产品融合与实验台共用；**四个字段整组必配或整组为空** |

### 已退役组件（2026-10-30）

产品只保留 MOSS 一个 ASR 引擎。以下两套实现**不参与分发**，但代码与脚本仍留在仓库里：

| 组件 | 现状 | 保留在哪 |
|---|---|---|
| FunASR（Fun-ASR-Nano + VAD + cam++ 说话人） | 不随安装包发布、不进 `runtime/manifest.json`；前端无入口（`AsrView` / `AppStatusBar` 只渲染 MOSS） | `scripts/bootstrap_funasr.ps1`、`scripts/funasr_worker.py`、`src-tauri/src/ai_runtime/funasr.rs` |
| 本地 LLM（llama.cpp + Qwen2.5-3B） | 同上；融合早已改为「向量召回 + 统一转移 DP」，LLM 只在历史测试台出现过 | `scripts/bootstrap_llm.ps1`、`src-tauri/src/ai_runtime/llm.rs` |

为什么留着：历史缺陷复现（如 [benchmark/FUSE_PIPELINE_DEFECTS.md](../benchmark/FUSE_PIPELINE_DEFECTS.md) F13 的 LLM 路线实验）需要能原样把环境搭起来。**不要**在发布流程、`bundle.resources`、`runtime/manifest.json` 或任何面向用户的文案里再引用它们。

### MOSS 分段策略与显存标定（2026-11-21）

> 完整对照与实测数据见 **`docs/MOSS_TUNING_VS_FINESUB.md`**。摘要：

`SEGMENT_SECONDS = 300` 的依据已用本机实测复核（RTX 4060 Laptop 8188 MiB / q5_k / CUDA）：

- 峰值随音频长度**非线性**上升：2min 2427 / 5min 3910 / 6min 4560 / 7min 5286 / 8min 6538 /
  13min **7914** MiB。**13 分钟一次性转写只剩 274 MiB 余量（3.3%）**，任何其他 GPU 占用都会 OOM。
- 一次性转写在 **20 分钟上是假的成功**：exit 0、无 OOM，但撞 `max_new` 静默截断，
  只转出 618.71 s，后 10 分钟整段丢失且无告警。
- **分段反而快 3.1–4.4×**（13min：一次性 275–332 s vs 300s×3 段 88.9 s；
  20min：一次性 671.6 s vs 300s×4 段 152 s）——prefill 注意力是 `O(seq²)`。
- 段长**不宜再压到 180 s**：与一次性转写做字符级对照，300 s 的实词差异仅 4 处
  （相似度 0.9922），180 s 涨到 13 处（0.9835，专名崩坏如「愚人众」→「于仁重」）。
- `--max-new` **调小省不了显存**（13min 用 1024 仍占 7911 MiB），且会静默丢内容。
- ⚠ 已知差距：段间**零重叠**导致接缝断句（已在 `[250,350]` 窗口实测确认重叠可修复）、
  段间**说话人 ID 不重映射**（同一人在不同段被编成不同 S 号，第 3 段甚至整体缺 S04）。

`MTD_FLASH_ATTN` **无效**：上游 `backend.cpp` 写了检测函数但全仓无调用者，实际走 eager 注意力。

### MOSS 后端与三设备实测（2026-10-19）

后端由 ggml 按 `MTD_DEVICE` 决定（空=自动；双 GPU 实测 auto 偏好独显）；**实际生效后端只认 stderr 的 `[mt I] backend:` 行**——请求不可用的后端会静默降级（exit 0、无警告，`backend.cpp` 对 `vulkan` 这类"合法名"不告警）。

同一基准三设备各跑一次：`examples/benchmark_examples/quality_bench_test(voiced)_5min.mp4` 提取 5:14.99 / 16kHz mono wav（与 `video::extract_audio` 同参），`moss-transcribe-q5_k.gguf`，`--format json`，未设 `MTD_THREADS`：

| 设备（取值） | 实际 backend | 耗时 | 相对 CPU |
|---|---|---|---|
| CPU（`MTD_DEVICE=cpu`） | `CPU` | 680.6 s | 1× |
| Vulkan（空 = auto） | `Vulkan1`（RTX 4060） | 134.7 s | 5.0× |
| CUDA（空 = auto，CUDA 构建） | `CUDA0` | 76.2 s | 8.9× |

- Vulkan 比 CUDA 慢 1.77×，但仍比 CPU 快 5 倍——无 NVIDIA 的机器上 Vulkan 构建收益明确。
- 转写文本三方一致（总字数 3765/3765/3775，首末段逐字相同；段数 84 vs 90 属分界粒度差异）。
- ⚠ 双 GPU 机器上裸 `MTD_DEVICE=vulkan` 落**核显**（枚举序第一块，`Vulkan0`）；产品侧 vulkan 构建的 `moss_device` 应留空（auto），见 `docs/engines_vulkan_design.md` §3.3/§5-11。

### MOSS 后端语义与回退（`backend_probe.rs`，feat/engines-gpu-vulkan）

`moss_device` 取值与语义：`""`（=auto，ggml 自选，双 GPU 实测偏好独显）/ `cpu` / `cuda` / `vulkan`。判定链三级（`ai_runtime/backend_probe.rs`，15 单测）：

- **L2（唯一可信判据）**：spawn 时以与转写**同参**拉起 `info <model>`（显式设备才设 `MTD_DEVICE`），从 stderr 取 `[mt I] backend:` 行——静默降级（exit 0）只有这行能识破；
- **L0/L1**：nvidia-smi + vulkaninfo（机器能力）、`.backend` 标记 + `ggml-{cuda,vulkan}.dll`（已装资产），用于报错文案与"该装哪个后端"建议；
- **回退语义 = 方案 A**：资产层同时只有一套 ggml 后端（`ggml.dll` 同名互斥），故"回退"= 探测已装后端 + 告诉用户装哪个，**不是运行期切换**。显式 cpu/cuda/vulkan 与实测跨族不符 = **硬报错**（提示 `build_moss.ps1 -Backend …` 重装或改回 auto），不自动降级；只有 auto 允许 ggml 下沉（落 `uma:1` 核显时在理由中提示）。

实测生效后端经 `AsrProvider::effective_backend()`（仅 MOSS 实现）→ `check_asr_engines` 的 `effective_backend` 字段 → 欢迎页 ASR 卡显示「设备 · 配置值（实测 …）」。Vulkan 构建：`scripts/build_moss.ps1 -Backend vulkan`（需 Vulkan SDK/glslc；工作根超 ~50 字符会触发 MAX_PATH FTK1011，脚本已默认短根并告警）。详见 `docs/engines_vulkan_design.md`。

### runtime 目录解析顺序

1. 环境变量 `GSA_RUNTIME_DIR`（必须含 `config.json`）
2. 从 exe 目录逐级向上找 `runtime/config.json`（开发期即仓库根）
3. 兜底：Tauri `app_data_dir/runtime`

`validate()` 保证所有相对路径不越出 runtime 目录（防路径穿越）、python / moss / llm 二进制存在；`embed_*` 四项**整组必配或整组为空**（半配视为配置错误，避免运行期才失败），已配置时同样逐项做越界校验；模型文件不做存在性检查（由 provider 报"未就绪"）。

**路径字段分两组**（2026-10-31）：可执行文件 / worker 脚本 / 依赖目录（`worker_script`、`deps_dir`、`moss_binary`、`llm_binary`、`funasr_worker`、`funasr_deps`、`embed_worker`、`embed_deps_dir`）必须落在 runtime 内——它们要跟同目录 DLL、包内 python 绑定；**模型类只读数据**（`model_dir`、`moss_model`、`llm_model`、`funasr_model_dir`、`embed_model`、`embed_tokenizer`）允许写**绝对路径指向别的盘**，相对路径仍查越界。

**运行时/模型放哪个盘**：
- 整目录搬：设环境变量 `GSA_RUNTIME_DIR=<新路径>`（该目录下要有 `config.json`），或直接在安装时把 app 装在非系统盘——兜底路径是 `app_data_dir/runtime`，跟着 `%APPDATA%` 走。
- 只搬模型（省 C 盘空间）：在 `runtime/config.json` 里给 `moss_model` / `embed_model` / `embed_tokenizer` 写绝对路径即可，例如
  `"moss_model": "D:/gsa-models/moss/moss-transcribe-q5_k.gguf"`。
- 就绪判定**不读配置是否为空**，一律走 `moss_paths()` / `ocr_paths()` / `embed_paths()` 的标准布局回退（一键安装只解包、不写 config.json），见 `docs/RUNTIME_BOOTSTRAP_CONTRACT.md` §8.6.2。

## 数据模型（`project/mod.rs`）

```
Project
├── path                     # .gsa 项目文件绝对路径（项目身份 = 文件，同一目录可有多个项目）
├── video                    # 切片视频 —— 全局时间轴基准
├── source_video             # 剧情录屏 —— 语料 OCR 的文本源
├── corpus: Vec<CorpusItem>  # 可靠文本语料（独立于轨道，供融合消费）
├── corpus_ocr_diffs: Vec<Diff>  # 语料 OCR 的待审批文本纠正（术语表纠错；缺省空，旧项目兼容）
└── tracks: Vec<Track>
     ├── track_type: "ocr_region" | "ocr_text" | "asr" | "manual" | "translation"
     ├── track_role:  "streamer" | "game"        # 仅 asr 轨，缺省 game
     ├── scope:       "control" | "output"       # 控制轨(如 OCR 选区) / 产物轨，缺省 output
     ├── page:        "corpus" | "asr" | "fuse" | "editor"   # 仅控制轨
     ├── video:       "source" | "clip"          # 轨道绑定哪个视频源，缺省 clip
     ├── preview_visible / events
```

`TimelineEvent` 是 serde tagged union（`type` 字段区分）六个变体：

| 变体 | 语义 |
|---|---|
| `ocr_text` | 可靠剧情文本（语料来源之一，含置信度） |
| `embed_ocr` | 切片内嵌字幕识别文本（嵌字轴——「待替换的转写文本」，结构同 ocr_text 但语义相反） |
| `ocr_region` | 归一化字幕选区（控制轨） |
| `asr` | 转写段（+ speaker；**character 不再由融合写入**——纯文本契约，仅可人工填写 / 由轨道命名同步） |
| `fused` | 融合产物（最终字幕轨） |
| `manual` | 手动事件 |

前端 `src/types/index.ts` 是与 Rust 结构镜像的 TS 定义，新增字段需两侧同步。

项目以 `<项目名>.gsa` 单文件保存在项目文件夹根：首行为魔数头 `GSA-PROJECT v1`，其后为 JSON 主体（即上方结构，字段不变）。文件名由 `sanitize(项目名)` 生成（替换 Windows 非法字符等），写入采用临时文件 + rename 原子替换。**项目身份 = .gsa 文件路径**：同一目录允许共存多个项目；打开支持两种形态——`.gsa` 文件路径直接打开，目录路径则查找其中唯一 `*.gsa`（兼容旧最近项目列表）；保存永远写回 `path` 指向的文件，项目改名只改 JSON 内字段、文件名不变。

## 前端结构

- **路由**（`src/router/index.ts`）：`/` 欢迎页；`/project/:path` → `ProjectLayout`，子路由 `corpus` / `asr` / `fuse` / `editor`（默认重定向到 editor）。
- **ProjectLayout** 三栏：`AppSidebar`（四步导航 + 保存状态）+ 工作区 `<router-view>` + `ReviewPane`（全局校对区：VideoPlayer + Timeline + TrackOverview）。持有全局快捷键 Ctrl+S / Ctrl+Z / Ctrl+Shift+Z。
- **stores/project.ts**：项目态 + 全部 Tauri 调用编排。深监听整个项目对象，任何变更 1 秒防抖自动保存（`applyingSaved` 防回环、await 期间切项目防竞态）；关闭前 best-effort flush。
- **stores/timeline.ts**：时间轴 store。组件通过 `inject(TIMELINE_STORE_KEY)` 获取实例，找不到才 fallback 到全局 store——同一组件树可挂多个独立时间轴（语料页迷你轴、打轴+转写页嵌字轴、校对区主轴）。
- **stores/fuseAudit.ts**：融合审计表的纯逻辑（零 Vue 依赖）——风险分层（`auditRisk`：已复核 > 结构信号 A 层（掩码 / 回退 / 复用 / 未命中）> 低分 B 层（`score < 0.82`））、行构建与排序、计数、四动作裁决（`applyFusedDecision`：保留 / 候选替换 / 全语料选择 / 不配）与 `reused` 重算；由 `project.ts` 的 `fusedAuditRows` / `applyFusedAuditDecision` 接入项目态并纳入撤销重做（失败零副作用）。
- **视图**：`Welcome`（项目创建/最近项目）、`CorpusView`（三种语料来源）、`AsrView`（② 打轴+转写：ASR（有配音）/ 嵌字 OCR（无配音）两种方案 + 说话人标记）、`FuseView`（双就绪卡片 → 融合 → 审计表：A 层默认展开、低分 B 层折叠标记、全语料弹窗惰性加载）、`Editor`（fused 轨逐条校对 + 导出）。

## 关键流水线

### OCR 流水线（`ocr/mod.rs`）

```
抽帧(ffmpeg) ─► 裁切选区 ─► dHash 变化检测(汉明距离≤阈值跳过OCR)
            ─► PaddleOCR worker(仅变化帧) ─► 帧文本顺延 ─► 合并成段
```

- 参数（前端默认值）：帧间隔 0.5s、dHash 阈值 3、批大小 16、合并相似度 0.3、字幕最短时长 1.5s（`DEFAULT_MIN_SUBTITLE_SEC`）。
- **合并规则**（`merge_frames`）：相邻相似文本归入同一 run；run 内**多数投票**选最终文本（替代"更长者优先"——被噪声污染的更长文本总相似度低，不会被选中）；空帧有 `(interval*1.5).max(0.8)` 的抖动容错窗口；打字机式渐进文本（前缀超集）合并为一条保留最长。
- 产物去向由前端决定：source 模式 → corpus 语料（去时间轴）；clip + page=asr → embed_ocr 嵌字轨。
- **精度纠错 = 只标记不改写**（用户决策，2026-09-24/25）：末步做标点归一化（静默，目标字符可配）
  与术语表模糊匹配，但**只产出** `Diff { old: Vec<String>, new: String }`（`old` 为集合语义：
  同一词条可对应多种误读形态，按 `new` 聚合）。`run_ocr` 返回 `(Vec<OcrSegment>, Vec<Diff>)`，
  文本保持"归一化后、未精化"形态；纠正由前端**逐条审批**（语料页"待审批纠正"列表）——
  采纳 = 对全部 corpus 条目替换并清理撞同文的重复条目，放弃 = 仅移除条目，两者都可撤销。
  术语表为**语料 OCR 独有**（嵌字面板无入口）。采纳规则在基准与前端各一份实现，须同步：
  `tests/common::apply_diffs_to_segments` ↔ `stores/project.ts::approveCorpusOcrDiff`。

### 融合流水线（`fuse/mod.rs`）

- **路线**：本地多语言向量召回（multilingual-e5-small qint8，ONNX / CPU）+ **统一转移 DP**。语料与转写段各自编码后取相似度矩阵，再用全局单调 DP 选整体最优路径——转移含前进 / 复用（`repeat_penalty`）/ 回退（`reset_penalty`，允许语料行被跳过后回跳）/ 不配（`unmatched`）。四案例实测 **210/236 计分段**，开启「该不配」掩码后 **226/236（95.8%）**；阈值与判据标定见 [benchmark/FUSE_THRESHOLD_CALIBRATION.md](../benchmark/FUSE_THRESHOLD_CALIBRATION.md) §7.9。此前基于 llama.cpp 的 LLM 编号对应路线实测**未在做跨语言语义对齐**（缺陷台账 F13），已随本路线退役；`src/llm/` 与 `run_llm` 仅保留给融合能力测试台。
- **纯文本契约**：命中段逐字复制语料原文（含换行与角色名行），未命中段保留转写原文；不改写、不剥离前缀、不做换行归一。**不产出说话人/角色名**——`character` 不再由融合写入（缺陷台账 F1/F2）。
- 输入约定（前端保证）：语料**只来自 corpus**（不回退 ocr_text 轨，防止把"待替换文本"当可靠语料）；转写段 = game 轨 ASR 段 + embed_ocr 嵌字段（**两种转写侧方案可并存，此处统一消费**；与 ASR 重叠占比过高的嵌字段丢弃——有配音处不靠嵌字）。R2 起不再向转写文本注入说话人首行（该注入会干扰前缀注意力，已移除）。
- 「该不配」掩码（可选，按素材开关，前端复选框，默认关）：判据是"该转写段的内容在语料任何一行里都放不下"——`len_sub >= 1` 且 `len_sub <= α · max{len_corpus[j] : j ∈ top-K}`（α=0.95 / K=3 / 相似度并列容差 `tie_eps`=0.0015）。四案例假阳性为 0，但收益依赖语言对（显示语言比语料语言单位内容更省），故按素材开关（当前仅 vesna 开）。**换嵌入模型或素材必须重标**（`tie_eps` 有效窗口仅约 2 倍宽）。
- 输出：时间轴沿用转写段；每段带审计元数据 `ocr_index` / `score` / `product_text` / `candidates` / `masked` / `transition` / `reused` / `source_text`（融合时刻的转写原文）/ `reviewed`（人工已复核），供前端审计表分层与四动作裁决。降级计数：`masked_segments`（掩码判为"不配"的段数）、`reused_segments`（复用语料行的段数）；`ocr_index` 越界直接报错，不静默降级。
- 工具：`scripts/fuse_core.py`（Python 单一真源：编码 / 相似度 / DP / 掩码）、`scripts/embed_worker.py`（产品一次性 worker）、`scripts/fuse_worker_parity.py`（实验室 ↔ worker 对拍）；实验台与判据见 `src-tauri/tests/fuse_lab/` 与 `scripts/fuse_*.py`。

### 进度事件

| 事件名 | 载荷 |
|---|---|
| `ocr-progress` | `{clip_index, clip_count, progress, message}` |
| `asr-progress` | `{progress: 0.0~1.0, message}` |
| `llm-progress` | `{progress: 0.0~1.0, message}`（LLM 测试台与**融合进度共用此事件名**） |

前端事件名常量集中在 `src/types/index.ts`，与 Rust 侧常量需保持一致。

## Tauri 命令清单

| 模块 | 命令 |
|---|---|
| project | `create_project` `open_project` `save_project` `set_project_video` `read_text_file` `list_recent_projects` `rename_project` `remove_recent_project` |
| video | `get_video_metadata` |
| ai_runtime | `check_ocr_runtime` `check_asr_runtime` `check_asr_engines` `check_llm_runtime` `check_embed_runtime` `asr_cancel` |
| ocr | `run_ocr` `run_ocr_images` `approve_corpus_diff` |
| asr | `run_asr` |
| llm | `run_llm` |
| fuse | `run_fuse` |
| export | `export_track_subtitle` |

退出钩子会调用 `asr.cancel()` 清理子进程，避免孤儿进程占满 CPU。

## 测试

`src-tauri/tests/` 下八个集成测试：端到端 `ocr_e2e.rs`、`asr_e2e.rs`、`fuse_e2e.rs`、`llm_e2e.rs`、`ocr_bench_refinement.rs`；质量基准 `bench_corpus.rs`、`bench_hardsub.rs`、`bench_pierro_embed_ocr.rs`（全部 `#[ignore]`，素材与跑法见 [benchmark/README.md](../benchmark/README.md)）。多数为端到端测试，**需要 runtime 环境就绪**（模型、二进制在位）才能通过；各模块内另有不依赖环境的单元测试（如"未就绪时报错且不触发回调"）。

**融合能力基准**（原 `bench_fusion.rs`，`#[ignore]`）随 LLM 融合路线退役而删除：它用自撰的干净用例判别"跨语言语义对齐"是否真的发生——语料顺序打成无不动点排列，使"照抄编号"的恒等映射每条皆错，故内容正确率可直接对比随机基线。实测结论已落档 [benchmark/FUSE_PIPELINE_DEFECTS.md](../benchmark/FUSE_PIPELINE_DEFECTS.md) F13；同一判别器的 Python 版本仍在 `fuse_lab`（下节），可复现该结论。

```powershell
cd src-tauri; cargo test
```

**融合对齐实验台**（`src-tauri/tests/fuse_lab/`，Python，非 `cargo test` 流程）是上述结论的可复现工具，
T4 落地后仍作为融合阈值 / 判据的**标定与回归来源**：LLM 判别器、**向量召回判别器**、**离线验证流水线**（预校对工程 → 召回 + 单调 DP → SRT）。
产品侧另用 `scripts/fuse_worker_parity.py` 做「实验室 ↔ 产品 worker」逐段对拍（8 组零差异）。
依赖 `scripts/bootstrap_embed.ps1` 搭的 CPU 运行时（onnxruntime + E5-small qint8 113MB，不占 GPU）。
详见 [src-tauri/tests/fuse_lab/README.md](../src-tauri/tests/fuse_lab/README.md)；
路线结论见 [benchmark/FUSE_VECTOR_RECALL_VALIDATION.md](../benchmark/FUSE_VECTOR_RECALL_VALIDATION.md)。

## 打包与分发现状

- `tauri.conf.json` 的 `bundle.resources` 现在带两样：安装清单 `resources/runtime/manifest.json` 与内嵌 ffmpeg `resources/ffmpeg/*`。AI 运行时本体（python / deps / 模型，十几 GB）仍不进安装包，由 `scripts/bootstrap_runtime.ps1` 在用户机器上按清单现装（欢迎页 MOSS 卡提供一键安装/更新入口，先做磁盘预检）。
- FFmpeg 已随包分发（LGPL 共享构建，理由见 `THIRD_PARTY.md`）：`src-tauri/src/video/ffmpeg_locator.rs` 先找内嵌目录 `resources/ffmpeg/`，再回退系统 PATH。该目录不入库，**源码检出必须先跑一次** `scripts/fetch_ffmpeg.ps1`（161 MB）——`tauri-build` 每次 cargo 构建都会展开 `bundle.resources` 的 glob（`tauri-build-2.6.3/src/lib.rs:570`，无 dev/prod 之分），目录为空会让 `cargo build` / `cargo test` / `cargo clippy` 全部在构建脚本阶段失败，报 `glob pattern resources/ffmpeg/* path not found or didn't match any files.`。CI 用一个占位文件满足该 glob（见 `.github/workflows/ci.yml`），单测不需要真的 ffmpeg.exe。
- 模型下载只存在于 bootstrap 脚本；应用侧只有就绪检查（`check_*` 命令）。

## 协作约定

见 [AGENTS.md](../AGENTS.md)，要点：Rust 核心逻辑写中文注释、TypeScript 保持简洁；小步提交（conventional commits）；改动只触及任务本身；流程细节见 [CONTRIBUTING.md](../CONTRIBUTING.md)。
