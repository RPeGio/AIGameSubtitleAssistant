# MOSS 引擎显存与调优：本项目 vs finesub

本文回答一个问题：**「8G 显存转 13 分钟音频爆显存」到底是本项目缺了哪个调优开关？**

结论先行：**本项目没有、也不需要「显存档位（profile）」这种开关**。截图里说的 `standard` 档
是 [finesub](https://github.com/caca2331/finesub) 自己的 GPU 档位概念，它管控的是
finesub **进程内 Python 推理**的显存预算；本项目走的是 `moss-transcribe.exe` CLI，
两者不是同一套东西，**不存在「档位设错了」这条原因**。

真正的差距在别处（见 §4），其中最关键的**分段策略本项目已经做对了**。

---

## 1. 两套「profile」是完全无关的概念

| 名称 | 属于谁 | 含义 | 本项目有吗 |
|---|---|---|---|
| GPU 档位 `entry/standard/standard_large_vram/high/cpu` | finesub | 按**空闲**显存（3 / 6.5 / 10 / 10 GiB）决定能跑多长的音频 | ❌ 没有，也不需要 |
| `--asr-stabilize-profile` / `--postprocess-profile` | finesub | 字幕清理档位，与显存无关 | ❌ 无关 |
| `moss_device` / `moss_threads` | 本项目 | 后端选择（`MTD_DEVICE` / `MTD_THREADS`） | ✅ 有，但**不是**显存档位 |

`docs/gpu-profiles.md`（finesub）原文强调档位要求的是**空闲**显存而非卡容量，并写道：

> 把卡的容量当成要求，正是「我的卡有 8GB 所以装得下」变成 OOM 的那条路。

finesub 的 `standard` 档在 8GB 卡上峰值约 **5.9 GiB**，这个数字来自它自己的预算公式
（`usable_gib − CONTEXT_GIB(0.3)`，再用 `torch.cuda.set_per_process_memory_fraction`
把进程硬卡在该预算内）。**本项目的 exe 里没有任何预算机制**，所以「设成 standard」
这件事从接口上就不存在——它连 `--profile` 参数都没有。

实测本项目 exe 的完整 CLI：

```
moss-transcribe info <model.gguf>
moss-transcribe quantize <in.gguf> <out.gguf> <q4_0|q5_0|q8_0|q4_k|q5_k|q6_k>
moss-transcribe transcribe <model.gguf> <audio.wav> [--max-new N] [--format text|srt|ass|json]
```

自定义环境变量只有两个：`MTD_DEVICE`、`MTD_THREADS`。

---

## 2. 「13 分钟爆显存」复现结论

本机实测（RTX 4060 Laptop，8188 MiB，q5_k 模型，CUDA）：

| 音频 | `--max-new` | 峰值显存 | 耗时 | 结果完整性 |
|---|---|---|---|---|
| 2 min | 5120 | 2427 MiB | 9.4 s | ✅ lastEnd=119.95 |
| 3 min | 5120 | 2829 MiB | 16.1 s | ✅ lastEnd=179.98 |
| 4 min | 5120 | 3346 MiB | 26.1 s | ✅ lastEnd=240.01 |
| 5 min | 5120 | **3910 MiB** | 39.5 s | ✅ lastEnd=300.01 |
| 6 min | 5120 | 4560 MiB | 53.3 s | ✅ lastEnd=359.95 |
| 7 min | 5120 | 5286 MiB | 111.1 s | ✅ lastEnd=418.91（末句「嗯，去休息吧」完整，尾部为静音） |
| 8 min | 7200 | 6538 MiB | 136 s | ✅ lastEnd=480.01 |
| **13 min** | 11700 | **7807–7914 MiB** | 274–332 s | ✅ lastEnd=779.81 |
| **20 min** | 5120 | 7871 MiB | 671.6 s | ❌ **lastEnd=618.71（后 10 分钟丢失）** |

**13 分钟一次性转写并没有 OOM**（exit 0），峰值 7914 MiB / 8188 MiB —— **余量只剩 274 MiB（3.3%）**。

这就解释了截图里的分歧：对方的 13 分钟是在**空闲的**卡上跑通的，只剩 3% 余量；
而实际使用中只要有任何其他程序占几百 MiB 显存（浏览器、QQ、游戏客户端），
**同一份 13 分钟音频就会 OOM**。所以「8G 显存转 13 分钟爆显存」是**真的**，
但原因不是档位设错，而是**一次性转写本身就贴着显存上限在跑**。

### 2.0 一次性转写在 20 分钟上是「假的成功」

20 分钟一次转写看起来 exit 0、峰值 7871 MiB 也没 OOM，但**只转出到 618.71 s，
后面 10 分钟整段丢失**，且**没有任何告警**。铁证是末句被硬切断
（`执行官在回收神之心的相关事务上` 后面没了），而同样的句子在分段路径里是完整的
（`…享有自主权，但与之相对…`）。原因见 §4.8：`greedy_generate` 撞 `max_new` 直接静默 break。

**这不是"最大长度限制"，而是无告警的数据丢失**——比 OOM 更危险，因为 OOM 至少会失败。

### 2.1 峰值由 prefill 的 seq 决定，不是 `--max-new` 决定

这是最容易搞反的一点，实测澄清：

| 音频 | `--max-new` | 峰值 | 差异 |
|---|---|---|---|
| 5 min | 5120 | 3910 MiB | — |
| 5 min | 20000 | **7158 MiB** | +83%（KV 预分配项主导） |
| 13 min | 5120 | 7914 MiB | — |
| 13 min | 20000 | 7906 MiB | **几乎不变** |
| 13 min | 1024 | **7911 MiB** | **几乎不变，但只转出 173.65 s** |

- **短音频**（seq 小）：KV 预分配的 `(seq+max_new+16)` 项是大头，调大 `max_new` 直接吃显存。
- **长音频**（seq 大）：prefill 的注意力激活把 KV 项盖过去了，`max_new` 怎么调峰值都不动。
- **压小 `max_new` 是双重错误**：省不了显存（13 min 仍 7911 MiB），还会**静默丢内容**
  （`--max-new 1024` 只转出 173 s 就停，`greedy_generate` 撞上限时无任何告警）。

⇒ **想省显存只有一条路：减小 seq，也就是分段。** 这正是本项目已经在做的事。

### 2.2 显存曲线的拐点

```
2min 2427 → 3min 2829 → 4min 3346 → 5min 3910 → 6min 4560 → 7min 5286 → 8min 6538
                    约 +550 MiB/min        ↑ 斜率陡增 (+1252)  → 13min 7914（贴顶）
```

**7 分钟是显存和耗时的双重拐点**（耗时 53 s → 111 s，2.1×）。
8GB 卡的**安全**段长是 5–6 分钟。

---

## 3. 本项目当前的分段策略是正确且有效的

`src-tauri/src/asr/mod.rs:126-169`，`SEGMENT_SECONDS = 300`（`ai_runtime/moss.rs`）：

- 音频 ≤ 300 s → 单段直转；
- 否则按整秒切成 300 s 段，逐段起 `moss-transcribe.exe` 转写、偏移合并、逐段上报进度。

**实测每段峰值稳定在 3910 MiB**（5 min 段），即无论源多长，**本项目在 8GB 卡上永远不会 OOM**。

### 3.1 分段反而更快

13 分钟音频，同一台机器：

| 方式 | 墙钟耗时 | 峰值 | 完整性 |
|---|---|---|---|
| 一次性转写（one-pass） | 274.7–332 s | 7914 MiB | ✅ |
| **300 s × 3 段（本项目现状）** | **88.9 s** | 3910 MiB | ✅ |
| 180 s × 5 段 | 67.1 s | ~2830 MiB | ✅（但质量差，见 §5） |

**分段比一次性快 3.1–3.7 倍**，因为 prefill 的注意力是 `O(seq²)`——
把 780 s 拆成 3 个 300 s 段，总注意力计算量降到约 1/6.7。

20 分钟音频更悬殊：

| 方式 | 墙钟耗时 | 峰值 | 完整性 |
|---|---|---|---|
| 一次性转写 | 671.6 s | 7871 MiB | ❌ 只到 618.71 s |
| **300 s × 4 段（本项目现状）** | **152 s** | 3910 MiB | ✅ 覆盖到 1180.94 s |

**4.4 倍加速，且一次性那条路径是残缺的。**

⇒ **不要把「分段」当成显存妥协，它是性能与正确性的双重正解。** finesub 也这么做
（`fill.py` 的 `PART_SECONDS`/`OVERLAP` 机制）。

---

## 4. 真正的差距（按影响排序）

### 4.1 【高】段间硬切、无重叠 —— 接缝处句子被切断

本项目 `asr/mod.rs:144-167` 在 300/600/900 整秒处**硬切**，段间**零重叠**，
且切点不找停顿。实测 13 分钟切 3 段的接缝：

**接缝 1（300 s）** —— 句子被从中间切断并重复了一个字：

```
s1 尾  [296.51-300.01] 只要若那瓦的死之诅咒还在，我们
s2 头  [  0.03-  3.54] 们便没办法推进实验，以及获取实验结果。
```

一次性转写在这里是正确的 «…我们便没办法推进实验…»。切分后变成 «我们**们**便没办法…»，
多出一个「们」字——这是 difflib 在 300 s 切分里唯一一处 `insert` 型差异。

**验证：跨接缝的窗口能修好它。** 单独转写 `[250 s, 350 s]` 这一百秒（即让窗口跨过 300 s 切点）：

```
[296.52-298.72] 只要若那瓦的死之诅咒还在，
[299.80-303.62] 我们便没办法推进实验，以及获取实验结果。   ← 无重复字、断句正确
```

⇒ 段间只要**有几十秒重叠**，接缝问题即可消除。这是 P1 的直接依据。

**finesub 的做法**（`speech/joint/fill.py:38-51`）：切点在限位前 120 s 内**找停顿**
（`REACH = 120.0`），相邻两块**重叠 60–90 s**（`OVERLAP = (60.0, 90.0)`），
再按 MOSS Pro 的方式 stitch。

### 4.2 【高】说话人 ID 不跨段一致 —— 同一人被拆成两个标签

MOSS 的 `S01/S02/S03/S04` 是**每段独立估计**的，本项目分段后直接拼接，没有任何重映射：

| | S01 | S02 | S03 | S04 |
|---|---|---|---|---|
| 一次性（13 min） | 17 | 28 | 32 | 35 |
| 切 3 段后 | 28 | 40 | 47 | **14** |
| ├ s1 | 6 | 12 | 27 | 7 |
| ├ s2 | 8 | 22 | 14 | 7 |
| └ s3 | 14 | 6 | 6 | **0** |

第 3 段（600–780 s）**根本没有 S04 标签**，而一次性转写在该区间有 7 条 S04。
`src-tauri/src/asr/mod.rs` 里对 `speaker` 没有任何 remap/relink 逻辑
（全仓 grep `speaker` 只在解析和打印处出现）。

finesub 有专门一步：解码结束后用 `relink.VOICEPRINTS_CUDA` 做**声纹合并**，
把各段标签统一（B³ 说话人 0.917）。

### 4.3 【中】KV cache 是 F32 且按 `max_seq` 全量预分配

上游 `src/qwen3_decoder.cpp:65-68`：

```cpp
k_cache_[l] = ggml_new_tensor_4d(kv_ctx_.get(), GGML_TYPE_F32,
                                 hp_.head_dim, hp_.n_kv_heads, max_seq_, 1);
```

每位置每层 **2 × 128 × 8 × 4 B = 8 KiB**，28 层 → **224 KiB / 位置**。
13 分钟一次要 ~21500 个位置 → **4.7 GiB 的 KV**。

finesub（`moss_local/decoder.py:84-88`）**KV 格式自适应**：

```python
{"bf16": row * cfg.head_dim * 2, "fp8": row * (cfg.head_dim + 4)}
```

装得下用 bf16，装不下退 fp8（e4m3 + 每头每位置一个 fp32 scale），位置数约翻倍。
选择顺序有实测依据，注释原文：

> bf16 first because 8-bit K/V is not only noise: int8 flipped an English talk into
> Spanish; fp8 with a one-forward prefill flipped nothing on the 11

### 4.4 【中】flash-attn 检测函数写了，但没接进前向（死代码）

上游 `src/backend.cpp:180-219` 有完整的 `backend_supports_flash_attn()`
（读 `MTD_FLASH_ATTN`、构造 dummy FA op 问 `ggml_backend_supports_op`、缓存、打日志），
但**全仓没有任何调用者**。真正的注意力在 `src/qwen3.cpp:130-142` 走 eager 路径：

```cpp
scores = ggml_mul_mat(ctx, k_p, q_p);
ggml_mul_mat_set_prec(scores, GGML_PREC_F32);
attn = ggml_soft_max_ext(ctx, scores, mask, scale, 0.0f);   // ← 非融合
attn = ggml_mul_mat(ctx, v_t, attn);
```

`ggml-cuda.dll` 里其实**有** `flash_attn_ext_f16`/`flash_attn_tile` 各 tile 特化，
但引擎只调 `ggml_soft_max_ext` + `ggml_mul_mat`。

⇒ **`MTD_FLASH_ATTN=1` 不会生效**，本地 exe 里连这个字符串都没有
（未引用函数被链接器裁掉）。这是上游的半成品，不是本项目配置问题。

### 4.5 【中】注意力 mask 是 F32 稠密矩阵

`src/qwen3_decoder.cpp:104-108`：`mask = ggml_new_tensor_2d(ctx, GGML_TYPE_F32, kv, T)`，
每步在 host 侧填 `kv × T` 个 float。13 分钟一次约 `21500 × 9750 × 4 B ≈ 800 MiB` 临时 mask，
是峰值的一部分。FA 接线后会消失。

### 4.6 【低】token embedding 每步回 CPU 反量化

`ggml_get_rows` 对 q5_K 在 CUDA 上不支持，引擎退到 host 侧反量化，每次都打：

```
[mt W] embed lookup: q5_K GET_ROWS unsupported on CUDA0 backend, using host-side dequant
```

finesub 用自己写的 Triton kernel 把「残差+RMSNorm」「q/k 的 RMSNorm+RoPE+写 K/V」
各融成一个，一步 kernel 1800 → 400 个（24k 位置 11.9 → 6.1 ms）。

### 4.7 【低】每段起新进程，无跨段复用

`CMakeLists.txt` 有 `MT_SHARED` 选项可产出 DLL（模型可 load 一次复用），
但 `scripts/build_moss.ps1` **没传 `-DMT_SHARED=ON`**，分发的是 CLI exe。
每段音频重新 load 684 tensors + 重新分配 KV。

实测固定开销：10 s 音频总耗时 **1.16 s**（含模型加载）。
13 分钟 3 段 ⇒ 约 3.5 s 浪费，占比 < 4%，**不构成主要问题**，但改成 DLL 能顺带拿到。

### 4.8 【低】无救援/补窗/时间戳矫正

finesub 的 `rescue.py` 有一整套「K/V 已在缓冲里、退回 token 边界重解」的机制：
复读检测（重复惩罚 1.3 重解 → 温度 0.7 采样重解）、时间戳整秒矫正、跳段补测、
时间回跳、提前收尾、语种翻转重解、**撞预算时显式记 `cap` 事件**。

本项目对应的是：撞 `max_new` 时 `greedy_generate` **静默 break**
（`src/generate.cpp:197-231`），上层完全不知情——这就是 20 分钟只转出 618 s 的原因。

### 4.9 【低】`max_new` 余量与 `SEGMENT_SECONDS` 的匹配（这一项是对的）

`MossProvider::transcribe`（`ai_runtime/moss.rs:667-669`）**对每一次转写都按音频时长算
`max_new`**——分段路径下每段各自调用一次，所以每段拿到 `compute_max_new(300)`：

```
compute_max_new(300) = max(ceil(300 × 15.0), 5120) = max(4500, 5120) = 5120
```

300 s 段实测约 12 token/s ⇒ 需 ~3600 输出 token，**5120 有 42% 余量，够用**。
实测印证：300 s 段 lastEnd=300.01、360 s 段 lastEnd=359.95，都完整。

`MAX_NEW_TOKENS_PER_SECOND = 15.0` 相对实测 7.4–12 token/s 偏保守（约 1.25–2×），
但因 `DEFAULT_MAX_NEW_TOKENS = 5120` 这个下限兜着，300 s 段永远是 5120，
偏保守的系数在当前段长下**不会产生副作用**——只是如果将来有人把段长调到
> 341 s，这个系数才会真正开始决定 `max_new`。

---

## 5. 分段长度的质量代价（实测）

把 13 分钟切成 300 s / 180 s 两种粒度，与一次性转写做字符级对照：

| 切分 | 段数 | 字符数 | 相似度 | 标点差异 | **实词差异** |
|---|---|---|---|---|---|
| 一次性 | 112 | 2888 | — | — | — |
| **300 s（现状）** | 129 | 2867 | **0.9922** | 30 | **4** |
| 180 s | 140 | 2865 | 0.9835 | 29 | **13** |

- **300 s 的实词差异只有 4 处**，其中 3 处是同一个专有名词的错字变体
  （「至冬」→「智东」/「是东」），1 处是接缝重复字（见 §4.1）。
- 180 s 的实词差异涨到 **13 处**（3.2×），包括「愚人众」→「于仁重」（2 次）、
  「严冬」→「炎冬」、「魂魂师」→「亡魂师」等**明显的专名崩坏**。

⇒ **300 s 是质量与速度的更好平衡点；不建议为了再快 24%（88.9 s → 67.1 s）
把段长压到 180 s。** 若要加速，优先做 §4.1 的重叠+stitch，而不是缩短段长。

---

## 6. 建议动作（按性价比排序）

| 优先级 | 动作 | 收益 | 风险 |
|---|---|---|---|
| **P1** | 段间**重叠 15–30 s** + 接缝去重/stitch | 消除接缝断句与重复字 | 低（纯 Rust 层） |
| **P1** | 段间**说话人 ID 重映射**（按段内首句嵌入或声纹聚类） | 修掉 S04 在一段内整体消失 | 中（需 embed 后端） |
| **P2** | 撞 `max_new` 时**显式告警/重试**（现为静默 break） | 修掉 20 min 类静默丢内容 | 低 |
| **P2** | `moss_timeout_minutes` 之外再按「输出 token 数 ≪ 预期」做完整性校验 | 兜住所有截断类缺陷 | 低 |
| P3 | 引擎侧给 `qwen3.cpp` 接上 FA（上游已有检测函数）并开 fp8 KV | 峰值降 ~40%，长音频可行 | 高（要改源码+重建） |
| P3 | 构建时加 `-DMT_SHARED=ON` 出 DLL，进程常驻 | 省每段 ~1.2 s | 中 |
| — | **不需要**「显存档位 profile」 | — | — |

### 明确不做

- ❌ **不要调小 `--max-new`**：省不了显存（§2.1 实测），还会静默丢内容。
- ❌ **不要把段长压到 180 s**：实词差异 3.2×，得不偿失（§5）。
- ❌ **不要指望 `MTD_FLASH_ATTN=1`**：上游没接线，设了无效（§4.4）。

---

## 附：复现方法

测量脚本在 `temp/mossprobe/`（未入库）：

```powershell
# 单次标定：起 200ms 采样器 → 跑 transcribe → 汇总峰值
.\temp\mossprobe\measure.ps1 -Wav temp\mossprobe\a13min.wav -Tag myrun -MaxNew 5120
```

测试素材由 `examples/benchmark_examples/quality_bench_test_corpus(voiced)_48min.mp4`
用 ffmpeg 切出（16 kHz / 单声道 / pcm_s16le）。

上游引擎源码在 `F:\RPeGio\Rust_Project\_ref_moss`（pin `190a569c13b4b247450f2fb3b2a431244e84833e`），
finesub 在 `F:\RPeGio\Rust_Project\_ref_finesub`。
