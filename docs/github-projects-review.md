# AI 短剧 GitHub 开源项目清单

> 审查日期：2026-12-23。只读审查：未安装、未运行陌生仓库代码、未填任何密钥、未花钱。
> 硬件基准：Colab 单卡 T4 15GB 生图，Kaggle 双卡 T4 跑 Wan2.2，免费额度、会话会断，目标竖屏短剧量产。
> 星标为 2026-12-22 抓取仓库页的数据；仓库页未直接显示最近推送时间的标注「未核实」，二手日期单独注明，不作推测。
> 许可证分代码与模型权重两层看；「能下载」不等于「能商用」。

## 总览表

| 类别 | 首选 | 结论 | 一句话理由 |
|---|---|---|---|
| 剧本生成 | zenstory-ai/drama-skills | 直接可用 | 12 个 Agent Skills 覆盖小说→分集→分镜→提示词，MIT，不占 GPU，跳过其付费生成段即可 |
| 分镜/故事板 | neopen/story-shot-agent（PenShot） | 直接可用（拆镜层） | 剧本→≤5 秒片段→双语提示词，规则路径零密钥，片段时长与 Wan2.2 对齐 |
| ComfyUI 一致性 | SDXL + IP-Adapter Plus + ControlNet Aux | 直接可用 | T4 15GB 显存最省的一致性主线；Flux 在 T4 无 FP8/BF16 硬件支持 |
| Wan2.2 图生视频 | ComfyUI 原生节点 + TI2V-5B；关键镜头 I2V-A14B GGUF Q4 + LightX2V 4 步 LoRA | 直接可用 | 5B 原生竖屏 704×1280；14B 靠 GGUF 量化上单 T4；双卡开双实例并行 |
| 配音 | CosyVoice 3.0（主）/ GPT-SoVITS（备） | 直接可用 | 本地、权重可商用、中文强；edge-tts 仅过渡 |
| 字幕 | faster-whisper | 直接可用 | MIT 全栈、CPU 可跑、词级时间戳 |
| 剪辑 | ffmpeg 直调 + auto-editor 粗剪 | 直接可用 | 避开 MoneyPrinterTurbo 的素材/字体权利与密钥依赖 |

---

## 一、剧本生成 / 短剧剧本 Agent

剧本层不应占用 GPU，重点看是否把用户锁进付费 LLM/生图/生视频 API、产出能否喂给 Colab/Kaggle 链路。

### 1. zenstory-ai/drama-skills ⭐6,127 — 直接可用（首选）

- **仓库**：https://github.com/zenstory-ai/drama-skills ；ZenStory AI（组织）
- **最近更新**：2026-12-22（第三方追踪页 last push）；458 commits、33 releases，本批最活跃
- **许可证**：MIT
- **权限/密钥/联网**：12 个 Agent Skills（小说分析→分集剧本→视觉设定→分镜→图片/视频提示词→确认后生产→剪辑→审查），写作使用宿主 Agent（Claude Code / Codex 等）的模型，技能本身不绑平台密钥。缺点：宿主 Agent 本身通常是付费订阅/额度（隐性成本）；可选 `short-drama-produce` 内置 Seedance、GPT Image、MiniMax 接口，调用按平台计费——设计上「预览→明确确认→才生成」，可整段跳过，只取文字稿与提示词喂自有 Wan2.2
- **硬件**：明确不需要 GPU；带脚本的技能需 Python 3.9+，剪辑/拆解需 ffmpeg
- **适配结论**：**直接可用**。五份 Markdown（剧本/视觉设定/分镜/图片提示词/视频提示词）+ 连戏锁（锁定词原样贴入提示词）+ 跨文档一致性检查，正对量产跨镜穿帮；竖屏 9:16 一等公民。需自做适配：视频提示词 profile 偏 MiniMax 等，喂 Wan2.2 前按其时长/首帧图生视频方式改写

### 2. PlotPartyAI/screenplay-skills ⭐2 — 借鉴方法（轻量可试）

- **仓库**：https://github.com/PlotPartyAI/screenplay-skills ；PlotParty（商业短剧站）
- **最近更新**：精确日期未核实；创建于 2026-12-17，仅 2 commits，非常新
- **许可证**：MIT
- **权限/密钥/联网**：两个纯 Markdown Skill（script-writer、script-breakdown），README 明示不依赖 Plot Party、可离线运行。注意仓库自带 `.mcp.json`，在 Claude Code 打开会提议连接 Plot Party MCP（按 credit 计费），不用则无成本，别误连。写作仍消耗宿主 Agent 额度
- **硬件**：无 GPU、无运行时依赖
- **适配结论**：**借鉴方法/可直接试**。资产编号（C1/L1/P1）+ 逐镜提示词结构适合接 Colab/Kaggle；星标个位数、无社区验证，只当提示词模板参考

### 3. Eleven1111/shortdrama-producer-agent ⭐7 — 借鉴方法

- **仓库**：https://github.com/Eleven1111/shortdrama-producer-agent ；个人
- **最近更新**：约 13 天前（精确日期未核实）；96 commits、v5.5.0
- **许可证**：MIT
- **权限/密钥/联网**：宣称 100% 离线、零 API 密钥，本地 Python 3 标准库 + FFmpeg；剧本创作仍靠宿主 AI 助手。视频模型方言覆盖 Wan 等，只是提示词校验不代调用
- **硬件**：Python 3.10+、FFmpeg；零 GPU 预演（animatic）对省额度友好
- **适配结论**：**借鉴方法**。Stage 0–9 全闭环过重，但三件可摘用：剧本双盲审读（默片版/台词版）、`script_lint` 拦截旁白化剧本、批量渲染前 2 镜金丝雀试拍止损。社区极小，不宜整套依赖

### 4. Anning01/novelvids（猫影短剧）⭐438 — 借鉴方法

- **仓库**：https://github.com/Anning01/novelvids ；个人（另有商业站）
- **最近更新**：约 14 天前（精确日期未核实）；860 commits、41 releases
- **许可证**：MIT（第三方依赖见 NOTICE.md）
- **权限/密钥/联网**：完整可视化工作台：小说导入自动分集转剧本、故事记忆、角色/配音管理、故事板、生图生视频、剪辑导出。README 未明示模型能否接免费/本地、要哪些 API Key，**未核实**；生成环节大概率依赖外部付费 API，采用前逐项核对 `.env.example`
- **硬件**：uv + Node.js 20+ + FFmpeg 或 Docker；GPU 要求未核实；不适合塞进 Colab/Kaggle 临时环境
- **适配结论**：**借鉴方法**。抄小说转剧本/跨集故事记忆/角色资产复用的数据结构；或只导出其剧本改编/资产设定/分镜三个 Skills 单独用

### 5. hzerther-hub/drama（Local AI Writer）⭐未核实 — 借鉴方法

- **仓库**：https://github.com/hzerther-hub/drama ；最近更新/星标/许可证均未核实；自述 v0.1
- **权限/密钥/联网**：桌面 Tkinter 应用，任意 OpenAI 兼容后端，无账号无捆绑云；可指向本地 Ollama/vLLM（推断，README 未逐一列明）；默认 DeepSeek 走云需自备 Key
- **硬件**：Python 3.12+；桌面 GUI 不适合无头量产
- **适配结论**：**借鉴方法**。文件化稿件、多根知识库 RAG 保设定、上下文压缩保长连载，值得自研参考；不作量产底座

### 6. BhaveshV23/ScriptifyAI ⭐1 — 不推荐直接用

- **仓库**：https://github.com/BhaveshV23/ScriptifyAI ；IBM AI Builders Challenge 参赛作品，创建于 2026-07-18，7 commits
- **许可证**：MIT
- **权限/密钥/联网**：本批唯一真正零付费 LLM 依赖：本地 Ollama 跑 IBM Granite 2B，LangGraph 多 Agent，SQLite + ChromaDB
- **硬件**：2B 模型 T4/CPU 毫无压力；中文短剧质量大概率不够（未实测）
- **适配结论**：**不推荐直接用**。英文电影剧本+歌曲黑客松作品，无竖屏分集钩子/分镜概念。仅多 Agent 分工+持久记忆骨架可参考

### 剧本类淘汰项

- **KirisameRyan/Short_video_agent**：Dify 全家桶（Docker+PostgreSQL+Redis+Weaviate，内存 8GB+、磁盘 50GB+），文本/配图走付费 API，许可证 Dify+MITNC 混合，非纯开源
- **stimQQ/ai-short-drama**：Seedance 2.0 + Nano Banana + MiniMax 全部经其 API Key 按次计费，与免费 Wan2.2 基准冲突
- **SakethramSathish/AI_Movie_Script_Generator**：强制 Gemini API Key，GPL-3.0，电影剧本非竖屏分集

> 共同注意：Skill 类项目的「免费」建立在宿主 Agent 模型额度之上，量产前先估单集 token 消耗；真正零成本的本地小模型质量未经验证。

---

## 二、分镜 / 故事板生成

### 1. neopen/story-shot-agent（PenShot）⭐259 — 直接可用（拆镜层）

- **仓库**：https://github.com/neopen/story-shot-agent ；neopen；创建于 2025-10-23，718 commits、33 releases；最近更新未核实
- **许可证**：Apache-2.0（仓库页核实）
- **权限/密钥/联网**：规则路径不需要 LLM 密钥；LLM 路径需 OpenAI 兼容接口（OpenAI/DeepSeek/通义/Ollama）。社区版默认不生成视频、不调用视频 API
- **硬件**：纯文本规划，CPU 即可，不占 T4
- **适配结论**：**直接可用**。短剧本→镜头→≤5 秒片段→双语画面/负面/音频提示词，统一 `FilmPlan` JSON + Schema/连续性校验，片段时长与 Wan2.2 对齐；支持 SDK/CLI/REST/MCP。注意只产计划不产图；竖屏参数可控性未核实，下游锁定 9:16。免费优先走规则路径或本地小模型

### 2. zzVictorz/manye-storyboard-kit ⭐2 — 直接可用（校验层）

- **仓库**：https://github.com/zzVictorz/manye-storyboard-kit ；创建于 2026-10-09，8 commits，成熟度低；最近更新未核实
- **许可证**：MIT
- **权限/密钥/联网**：CLI 零第三方依赖、Node.js ≥18；lint/compile 无密钥无联网。仓库内 LLM 拆镜提示词若用需自备外部模型
- **硬件**：无 GPU 要求
- **适配结论**：**直接可用（仅校验/编译层）**。价值在工程规范：character-bible 把固定视觉锚点与临时状态分离、8 字段分镜 Schema、10 项连续性 Linter、fixedTraits 注入每镜编译为 ComfyUI 提示词。面向静态漫画，气泡类规则需禁用；项目很新，只借规范不押维护

### 3. mazleyou/continuity-board ⭐0 — 借鉴方法

- **仓库**：https://github.com/mazleyou/continuity-board ；创建于 2026-10-18，34 commits；最近更新未核实
- **许可证**：Apache-2.0；基座 FLUX.2 [klein] 4B 亦 Apache-2.0
- **权限/密钥/联网**：本地 ComfyUI、开放权重、无云 API 无密钥；首次下载模型约 16GB；需 Node.js 23.6+ 与 uv
- **硬件**：fp8 扩散文件 3.9GB + Qwen3 4B 编码器 + VAE；实测在 M4 24GB。**T4 15GB 上 fp8 速度未核实**（T4 无原生 fp8 单元）
- **适配结论**：**借鉴方法/小规模试**。方法论好：角色基线版本化、每镜从已批准原始参考图生成不链式漂移、已批准镜头哈希锁定、只修错镜、导出种子/提示词/工作流可复现。硬伤：固定 6 格、单角色、默认横屏 1344×768、韩文 UI、0 星。抽取其工作流与「批准锁定」机制移植

### 4. Forget-C/Jellyfish ⭐7,752 — 借鉴工作流

- **仓库**：https://github.com/Forget-C/Jellyfish ；创建于 2026-03-06；二手称 v1.1.1 于 2026-12-09、仓库更新 2026-12-15（未在仓库页核实）
- **许可证**：Apache-2.0
- **权限/密钥/联网**：本地 Docker Compose；README 明示生成前先配置模型，赞助商为按量付费 API 平台。**能否指向本地 ComfyUI/自建 Wan 端点未核实**，未确认前按需付费 API 处理
- **硬件**：本地 Web 服务，算力在所配模型侧；本机 GPU 要求未核实
- **适配结论**：**借鉴工作流，免费管线不直接推荐**。章节→场次拆解、共享资产库、分镜画布生成候选帧比较，与场景最贴合；但重型全栈与 Colab+Kaggle 拆分架构不天然契合。核实可接本地端点后可作人工审镜台

### 5. HVision-NKU/StoryDiffusion ⭐6,535 — 借鉴方法

- **仓库**：https://github.com/HVision-NKU/StoryDiffusion ；NeurIPS 2024 Spotlight 官方实现；创建于 2024-04-21；最近更新未核实
- **许可证**：Apache-2.0
- **权限/密钥/联网**：无密钥；下载 SD1.5/SDXL 权重
- **硬件**：低显存版在 24GB（A10）+30GB RAM 测试，预期 >20GB，**超单 T4 15GB**；一致性注意力需 ≥3 个提示词同批，进一步推高显存
- **适配结论**：**借鉴方法，单 T4 不直接跑**。Consistent Self-Attention 是经典思路，但基座停留在 SDXL 代际；量产一致性更适合参考图锚定

### 6. DavidDinkevich/Story2Board ⭐358 — 借鉴方法

- **仓库**：https://github.com/DavidDinkevich/Story2Board ；arXiv:2508.09983 官方实现；changelog 最新 2025-08-21
- **许可证**：仓库 MIT；基座 FLUX.1-dev 非商业许可（二手标注），商用单独核实
- **权限/密钥/联网**：无密钥；下载 FLUX.1-dev 权重；Linux + Python 3.12 + CUDA 12.x
- **硬件**：显存要求未核实；FLUX.1-dev 全量多面板同批，单 T4 适配存疑
- **适配结论**：**借鉴方法，不推荐 T4 量产**。Latent Panel Anchoring + RAVM 思路可迁移到参考图锚定提示词设计；研究代码无工程化

### 分镜类淘汰项

- **beatra-ai/ai-storyboard-generator-skill**（16 星，MIT-0）：渲染必须用 Beatra 积分付费
- **jastfkjg/ArcReel**（AGPL-3.0）：依赖 Claude Agent SDK 与 Gemini/Veo/Seedance 付费供应商，部署重
- **0xsline/StoryGen-Atelier**：Gemini + Vertex AI Veo 核心链路付费
- **SuCicada/comfyui-character-consistency**（MIT）：仅动漫风提示词拼接，无拆镜规划；可借权重锁定技巧
- **echoD886/dramacanva**（MIT）：2026-12-18 刚发布，成熟度未核实，后续观察

---

## 三、ComfyUI 工作流：角色一致性、批量出图

**硬件基准结论**：T4 是 Turing（CC 7.5），无 BF16、无 FP8 Tensor Core。SDXL FP16（底模约 6.5–7GB）是主力：底模 + IP-Adapter/InstantID/PuLID + 一个 ControlNet + LoRA 推算约 9–12GB，1024、batch=1 可行，靠队列逐张出图。Flux.1 只能 GGUF 量化（Q4_K_S 约 6.8GB + 量化 T5，推算 10–12GB），dev 20 步在 T4 很慢，批量更适合 schnell 4 步。Colab 断线重连要重下权重，批量必须有跳过已完成/断点续跑。Flux.1-dev 权重 HF gated 需登录接受许可（schnell 无门槛）。

**本体 Comfy-Org/ComfyUI**（https://github.com/Comfy-Org/ComfyUI ，约 152.5k 星，GPL-3.0）：直接可用（地基）。权重许可证随模型（SDXL CreativeML OpenRAIL++-M 允许商用有限制；Flux.1-dev 非商用，schnell Apache-2.0）。新版带可选付费 Partner 节点，Colab 上用 `--offline`/`--disable-partner-nodes` 禁用。

### 1. cubiq/ComfyUI_IPAdapter_plus ⭐约 6.2k — 直接可用（一致性首选）

- **仓库**：https://github.com/cubiq/ComfyUI_IPAdapter_plus ；cubiq；2025-04-14 起 maintenance-only
- **许可证**：代码 GPL-3.0。IP-Adapter 权重（HF h94/IP-Adapter）许可证未核实；**FaceID 依赖 InsightFace 预训练权重，仅限非商用研究**，商用需另行授权（整条 FaceID/InstantID/PuLID 路线共同红线）
- **权限/密钥/联网**：无密钥；下载 IP-Adapter 权重 + CLIP Vision 编码器；FaceID 还需装 insightface 并配对专用 LoRA。支持 SD1.5/SDXL，不支持 Flux
- **硬件**：SDXL + IP-Adapter + CLIP Vision 增量约 1–3GB，T4 余量充足，可再叠一个 ControlNet
- **适配结论**：**直接可用**。SDXL 生态最成熟、显存最省、免训练锁角色/风格。代价：维护停滞需自测兼容；纯 IP-Adapter Plus 不用 InsightFace 时无非商用问题

### 2. cubiq/ComfyUI_InstantID ⭐约 1.8k — 直接可用（人脸更紧时）

- **仓库**：https://github.com/cubiq/ComfyUI_InstantID ；maintenance-only
- **许可证**：代码 Apache-2.0；主模型/ControlNet 权重许可证未核实；InsightFace antelopev2 非商用研究限定
- **权限/密钥/联网**：无密钥；装 insightface + onnxruntime(-gpu)，手动下载 antelopev2、主模型、专用 ControlNet。仅 SDXL。README 要点：分辨率用 1016×1016 防水印、CFG 4–5
- **硬件**：推算约 10–12GB，T4 可跑，再叠第二 ControlNet 需谨慎
- **适配结论**：**直接可用**。代价：依赖链最长、Colab 装配易踩坑、构图受参考图牵引

### 3. PuLID 两条线 — SDXL 版可试，Flux 版不推荐 T4

- **cubiq/PuLID_ComfyUI**（约 0.9k，Apache-2.0，maintenance-only，beta）与 **balazik/ComfyUI-PuLID-Flux**（约 0.73k，Apache-2.0，Alpha v0.1.0，8 commits，最近更新未核实）
- 权重许可证未核实；都依赖 InsightFace antelopev2（非商用）+ EVA-CLIP + facexlib 自动下载，Colab 断线后重复下载
- Flux 版 README 明示 FP8 路径在 CUDA compute < 8.0 时因需 bfloat16 不工作——**T4 正是 7.5**；只剩 GGUF 8bit，作者称 prototype
- **适配结论**：SDXL 版借鉴/可试用；Flux 版不推荐 T4 直接用

### 4. Fannovel16/comfyui_controlnet_aux ⭐约 4.3k — 直接可用

- **仓库**：https://github.com/Fannovel16/comfyui_controlnet_aux ；近 5 天内有更新（活跃）；代码 Apache-2.0
- 只做预处理器（OpenPose/DWPose/深度/线稿 hint 图），不含 ControlNet 权重；annotator 权重许可证未逐项核实；配对 ControlNet 权重另行下载（xinsir SDXL Union 为 Apache-2.0）。ControlNet 必须与底模家族匹配
- 无密钥；首次用某预处理器联网下载模型；DWPose 默认 CPU 慢，ONNX 版上 GPU 对 CUDA 版本有要求需实测
- **适配结论**：**直接可用**。与 IP-Adapter 组合是 T4 经典主线：脸靠 IP-Adapter，姿态/构图靠它

### 5. city96/ComfyUI-GGUF ⭐约 4.4k — 条件可用（Flux 量化）

- **仓库**：https://github.com/city96/ComfyUI-GGUF ；代码 Apache-2.0；WIP；最近更新未核实（Wan 审查称 2026-01-12 后近一年无提交，见第四节）
- 量化权重许可证随原模型：Flux.1-dev 非商用且 gated，schnell Apache-2.0；GGUF 上 LoRA 加载为 experimental
- 无密钥（dev 权重需 HF 登录）；依赖仅 gguf 包
- T4 选型：Q4_K_S 约 6.8GB + 量化 T5 约 2.5–3.4GB，1024 出图约 10–12GB；Q8_0 必然超 15GB 不选。只适合 DiT 类（Flux/SD3.5），不适合 SDXL
- **适配结论**：**借鉴/条件可用**。T4 试 Flux 画质的唯一现实路径；一致性主线仍 SDXL。ComfyUI 本体对 GGUF 节点有负面提示，锁版本自测

### 6. ltdrdata/ComfyUI-Impact-Pack ⭐约 3.4k — 直接可用（修脸收尾）

- **仓库**：https://github.com/ltdrdata/ComfyUI-Impact-Pack ；GPL-3.0；V9.x 活跃，确切更新未核实
- FaceDetailer 需 Impact-Subpack 的 YOLO 检测器，权重许可证未核实（Ultralytics 生态有 AGPL 因素，商用前核对）；.pt 只从可信来源下载
- 无密钥；部分模型自动下载；与主采样串行，批量总时长显著增加
- **适配结论**：**直接可用**作收尾修脸；批量时只对入选图启用。它修细节不解决身份一致性

### 7. ComfyUI-Kelin/ComfyUI_Image_Anything ⭐8 — 借鉴模式

- **仓库**：https://github.com/ComfyUI-Kelin/ComfyUI_Image_Anything ；2025-11-09 创建，87 commits；MIT；无权重
- 文件夹迭代 + Auto Queue + 已有产物跳过 + metadata/workflow.json。含本地文件夹选择器路由，隧道暴露 ComfyUI 时注意无鉴权裸奔风险
- **适配结论**：**借鉴模式为主**。「迭代+跳过已完成+产物带元数据」正对 Colab 断线痛点；星标极低未经验证，可用原生 API 队列 + 自写跳过逻辑替代

### ComfyUI 类淘汰项

- **MushroomFleet/DJZ-Workflows**：1000+ 工作流合集，依赖与许可证未逐项核实，审查成本高于收益
- **Flux.2 一致性新仓 / InfiniteYou**：约 24GB 显存门槛，T4 排除
- **Flux FP8 一致性路线整体**：T4 无 FP8/BF16 硬件支持，排除

> **商用红线**：InsightFace 权重非商用、Flux.1-dev 非商用，任一进入流水线即需先解决授权。

---

## 四、Wan2.2 图生视频

**结论先行**：主线 ComfyUI 原生节点 + TI2V-5B（竖屏原生 704×1280）跑量产；要首尾帧强控制时 I2V-A14B GGUF Q4_K_M + LightX2V 4 步 LoRA 在单 T4 跑 480P 竖屏。**双 T4 不能合并显存**（ComfyUI 单进程只用一张卡），正确用法是双实例并行跑不同镜头。会话会断，必须逐条落盘、模型下载量越小越好。
**T4 硬约束**：无 BF16、无 FP8 Tensor Core、无 FlashAttention-2。官方 fp8_scaled 权重在 T4 只能反量化到 FP16，省显存不省算力，单专家约 14.3GB 贴上限易 OOM。**GGUF 量化（Q4/Q5）+ FP16 计算是 T4 正解。**

### 1. Wan-Video/Wan2.2（官方）⭐20,533 — 权重必用，官方脚本淘汰

- **仓库**：https://github.com/Wan-Video/Wan2.2 ；阿里通义万相团队；最近更新 2026-09-21（第三方汇总，未在仓库页核实）
- **许可证**：代码 Apache-2.0；**权重（TI2V-5B / I2V-A14B / T2V-A14B）同为 Apache-2.0，可商用**
- **权限/密钥/联网**：权重 HF/ModelScope 下载，无门控无需 token；可选提示词扩写走 DashScope API 需密钥，量产不用
- **硬件**：官方 generate.py 要求 5B ≥24GB、A14B ≥80GB + flash_attn，**T4 不可直跑**；经 ComfyUI/GGUF 降到 T4 可行。TI2V-5B 密集 5B、720P@24fps、原生竖屏 704×1280；I2V-A14B 双专家 MoE，支持首尾帧
- **适配结论**：**借鉴方法（权重与规格权威来源）**

### 2. Comfy-Org/ComfyUI 原生 Wan 节点 ⭐152,518 — 直接可用（首选）

- **仓库**：https://github.com/Comfy-Org/ComfyUI ；2026-12-22 更新（周更）
- **许可证**：代码 GPL-3.0（自用量产产出不受影响；打包分发注意传染性）；权重 Apache-2.0
- **权限/密钥/联网**：核心离线，`--offline` 禁付费 Partner 节点；5B 全套约 18GB（fp16 扩散 10.0GB + UMT5 + VAE 1.4GB）
- **硬件**：动态卸载下 **TI2V-5B 官方称 8GB 显存可跑**，单 T4 跑 704×1280 绰绰有余；原生模板含 5B TI2V、14B I2V、14B 首尾帧 FLF2V（与 I2V 共用权重）。**5B 只有首帧无尾帧**，首尾帧是 14B 能力。官方推荐原生 int8 convrot 替代 GGUF，但 Wan2.2 int8 文件是否存在、T4 内核是否可用**未核实**
- **适配结论**：**直接可用**。缺点：5B 无尾帧、50 步默认在 T4 偏慢（降步数/帧数，T4 实测耗时未核实）

### 3. kijai/ComfyUI-WanVideoWrapper ⭐6,878 — 备选

- **仓库**：https://github.com/kijai/ComfyUI-WanVideoWrapper ；2026-11-13 更新；代码 Apache-2.0，HF 权重再打包 Apache-2.0
- 需 pip 依赖 + HF 权重，无密钥。block swap 对低显存友好，主加载器支持 GGUF；作者自述个人沙盒 WIP，**明确建议原生能跑就用原生**；其主推 fp8_scaled 不适合 T4
- **适配结论**：**借鉴/备选**。仅需原生没有的功能时引入，否则只增断会话重装与版本漂移风险

### 4. city96/ComfyUI-GGUF + Wan2.2 GGUF 权重 ⭐4,363 — 14B 上 T4 的必需件

- **仓库**：https://github.com/city96/ComfyUI-GGUF ；**2026-01-12 后近一年无提交（风险项）**；代码 Apache-2.0；GGUF 权重为 Apache-2.0 权重量化衍生（QuantStack/bullerwins 模型卡许可未逐一核实，商用前看卡面）
- 只需 pip install gguf + HF 下 .gguf，无密钥；LoRA 加载官方标注实验性（与 LightX2V 叠加需实测）
- **硬件**：I2V-A14B 单专家 Q4_K_M 约 9.65GB、Q5_K_M 约 10.8GB、Q3_K_M 约 7.2GB，单 T4 可驻留；双专家合计约 19.3GB 磁盘；社区 T4 实测建议 ≤480P、≤81–120 帧。TI2V-5B GGUF Q8_0 约 5.4GB、Q4_K_M 约 3.2GB，适合反复重下
- **适配结论**：**直接可用但锁版本**。ComfyUI 官方建议弃 GGUF 转原生量化，插件停更可能与新版不兼容，量产固定版本组合勿追新

### 5. ModelTC/LightX2V（只取 Distill LoRA）⭐3,110 — 直接可用

- **仓库**：https://github.com/ModelTC/LightX2V ；2026-12-18 更新；代码 Apache-2.0，Distill LoRA 权重卡 apache-2.0
- HF 下 LoRA（高噪+低噪一对，rank64，各约 0.6–0.7GB），无密钥；在线 Studio 付费不用
- 4 步蒸馏 LoRA（CFG=1）把 A14B 从 20–40 步压到 **4 步**，是 T4 上 14B 量产可行的前提；**5B 无对应 4 步 LoRA**（官方 Todo）。框架本体加速面向 Ada/Blackwell，T4 吃不到
- **适配结论**：**直接可用（只取 LoRA）**。与 GGUF Q4 叠加是社区 16GB 卡标准配方；T4 兼容性首跑验证，不行退预合并蒸馏权重

### 6. deepbeepmeep/WanGP ⭐13,478 — 借鉴/备选

- **仓库**：https://github.com/deepbeepmeep/WanGP ；2026-12-20 更新 v22.00，更新极频繁
- **许可证**：**非标准开源** WanGP Community License 2.0：免费自用/公司内用、可卖产出（直接售卖需署名），禁止转售/白标/嵌入付费产品/付费托管；权重各自原许可
- 自动按硬件下权重；可选 Civitai 需 API key（不用即可）；有 Kaggle T4 专用 notebook 社区方案
- mmgp 低显存（宣称部分模型 4–6GB、支持 T4 同代架构），headless 批处理适合量产队列
- **适配结论**：**借鉴/备选**。T4 适配经验值得参考；体积大、更新过快、许可非 OSI，流水线产品化是隐患，个人量产自用无碍

### Wan 类淘汰项

- **官方 generate.py 直跑**：24GB/80GB 门槛 + flash_attn，T4 不可行
- **fp8_scaled 权重路线**：T4 无 FP8 单元，14.3GB/专家易 OOM 无速度收益
- **LightX2V 框架本体/NVFP4 模型**：面向 5090/H100，只取 LoRA
- **个人「T4 优化」权重仓**（如 geceff）：参数建议可借鉴，量产权重来源优先 QuantStack/bullerwins 标准量化
- **5B 首尾帧自定义节点**：星标/许可/维护未核实，列实验项不进主线

---

## 五、配音 / 字幕 / 剪辑自动化

### 配音

**1. GPT-SoVITS ⭐65,312 — 直接可用**
- https://github.com/bilibili/GPT-SoVITS ；bilibili 组织（原 RVC-Boss）；最近更新未核实（二手称 2026-11 有推送、README 含 V5）
- 代码 MIT；预训练权重二手称 MIT（商用前查 HF 模型卡原文）。克隆他人声音需本人授权，与许可证无关
- 本地运行无密钥，首次下载模型后离线。CPU 可跑，微调建议 NVIDIA GPU。5 秒零样本、1 分钟微调，中/英/日/韩/粤
- 多角色固定音色靠微调最稳；代价部署重、每角色需参考音频

**2. CosyVoice 3.0 ⭐24,858 — 直接可用（质量优先）**
- https://github.com/QwenAudio/CosyVoice ；阿里通义语音团队；约 2026-12 中旬更新
- 代码 Apache-2.0，权重模型卡同 Apache-2.0，可商用保留声明
- 本地推理无密钥，下载 0.5B 量级权重后离线。官方示例 NVIDIA GPU，纯 CPU 可行性未核实。9 语言 + 18+ 方言、零样本克隆、情感/语速指令
- 中文自然度与方言/情感控制优于 GPT-SoVITS，适合主角对白；两者二选一为主力

**3. edge-tts ⭐12,907 — 过渡可用，商用有风险**
- https://github.com/rany2/edge-tts ；最近更新未核实（二手称 2026-11-30 v7.4.2）
- GitHub 显示 NOASSERTION（二手称库代码 LGPL-3.0）。**关键：客户端许可证不授予微软 Edge 在线语音商用权**，批量变现无明确授权
- 无密钥但每次合成必须联网调微软非官方接口，可能限流/变更，无 SLA；自带 SRT 字幕。纯 CPU 极轻量
- 适合原型与非变现；量产变现不作唯一配音源

### 字幕

**4. faster-whisper ⭐27,707 — 直接可用**
- https://github.com/SYSTRAN/faster-whisper ；SYSTRAN；最近更新未核实（二手称 v1.2.1 于 2025-10-31，2026-11 仍有推送）
- 代码 MIT，Whisper 权重 MIT，CTranslate2 MIT，全栈可商用
- 本地无密钥，首次下载权重后离线。CPU 可跑（small int8），GPU large-v2 int8 约 2.9GB。词级时间戳、VAD
- 台词已知时优先文本对齐而非识别，避免错别字进字幕

**5. WhisperX ⭐27,060 — 借鉴方法**
- https://github.com/m-bain/whisperX ；最近更新未核实（二手称 2026-11 有提交，v3.8.6 于 2026-05）
- 代码 BSD-2-Clause；pyannote 模型 CC-BY-4.0 需署名（二手）
- 转写+对齐本地无密钥；说话人分离需免费 HF token 并接受条款。GPU 优先（<8GB），CPU 可跑速度未核实
- 词级强制对齐精度高，但默认对齐模型不含中文，中文对齐需自寻模型实测，未核实。先用 faster-whisper，不够再上

### 剪辑

**6. MoneyPrinterTurbo ⭐约 15 万（二手，未直接核实）— 借鉴结构**
- https://github.com/harry0703/MoneyPrinterTurbo ；二手称 v1.3.13 于 2026-12-14/15 发布
- 代码 MIT，但内置字体含微软/苹果专有字体、内置音乐来源 YouTube（README 自承版权问题），MIT 不覆盖素材
- 需联网+密钥：LLM API（或本地 Ollama）、Pexels/Pixabay API、edge-tts 在线配音。竖屏 1080×1920 原生，CPU 可跑
- 素材拼贴型工具非 AI 短剧；借鉴「文案→配音→字幕→合成」模块划分，替换素材字体音乐

**7. auto-editor ⭐6,552 — 直接可用（粗剪）**
- https://github.com/WyattBlue/auto-editor ；约 2026-12-20 更新；Unlicense 公有领域
- 本地 CLI 无密钥无联网，纯 CPU。按音量切除静音，配音拼接后节奏粗剪；不做字幕烧录，需配 ffmpeg

**8. MoviePy ⭐15,391 — 借鉴/备选**
- https://github.com/Zulko/moviepy ；MIT；v2.0 有破坏性变更，维护人力紧张，最近更新未核实
- 本地库无密钥，纯 CPU，README 自承慢于直接 ffmpeg
- 原型拼装友好；量产渲染走 ffmpeg 直调

### 配音字幕剪辑淘汰项

- **Fish Speech**（34,280 星）：Community License 年营收 <50 万美元才可免费商用且禁托管服务；S2-Pro 权重仅非商用；新旗舰 35B-A3B 门槛高。与免费量产变现冲突，淘汰
- **edge-tts 作长期主力**：条款未授权 + 非官方接口稳定性，仅过渡
- **MoneyPrinterTurbo 整包部署**：密钥依赖 + 素材权利不清，仅借鉴结构

---

## 六、推荐组合流水线（适配 Kele 硬件）

| 环节 | 选型 | 运行位置 | 理由 |
|---|---|---|---|
| 剧本/分集/视觉设定 | zenstory-ai/drama-skills（跳过付费 produce 段） | 宿主 Agent，零 GPU | MIT、连戏锁+一致性检查、竖屏一等公民 |
| 拆镜 | PenShot 规则路径/本地小模型 | CPU | ≤5 秒片段与 Wan2.2 对齐，零密钥 |
| 分镜质检 | manye-storyboard-kit Schema+Linter（裁剪漫画规则） | CPU | 生图前拦截翻车分镜，零成本 |
| 质检止损 | 摘 Eleven1111 的双盲审读 + 2 镜金丝雀试拍 | — | 别在 Wan2.2 上盲抽烧额度 |
| 生图/首帧 | ComfyUI + SDXL + IP-Adapter Plus + ControlNet Aux（DWPose）+ 角色 LoRA 推理 + FaceDetailer 收尾 | Colab 单 T4 | 9–12GB 可控；队列逐张 + 跳过已完成续跑；参考图基线版本化、已批准镜头锁定 |
| 图生视频（量产） | ComfyUI 原生 + Wan2.2 TI2V-5B 704×1280 | Kaggle 双 T4 双实例并行 | 8GB 可跑、原生竖屏、逐条落盘 |
| 图生视频（关键镜头） | I2V-A14B GGUF Q4_K_M + LightX2V 4 步 LoRA，480×832、81 帧起步 | Kaggle 单卡 | 首尾帧强控制，4 步速度可行 |
| 配音 | CosyVoice 3.0 为主，GPT-SoVITS 备 | 本地 GPU | 权重可商用、中文强、零边际成本 |
| 字幕 | faster-whisper 词级时间戳，台词文本对齐为准 | CPU/GPU 均可 | MIT、离线 |
| 粗剪/合成 | auto-editor 去静音 + ffmpeg 直调合成烧字幕（1080×1920） | CPU | 免费、快、权利干净 |

**工程纪律**
1. 锁死 ComfyUI + GGUF 插件版本组合，勿追新（GGUF 插件已停更近一年）。
2. 每条视频生成完立即写出持久位置；队列可断点续跑；生图侧同样跳过已完成。
3. 不用任何需密钥的扩写/在线服务进入量产主线（DashScope 扩写、edge-tts、付费 produce 段）。
4. 模型下载量最小化：5B 优先，必要时 5B GGUF Q8/Q4 减小重下成本。
5. 商用前逐项核权重许可证原文：InsightFace（非商用）、Flux.1-dev（非商用）、GPT-SoVITS 权重、GGUF 量化仓模型卡。

## 七、风险提示与未核实清单

**风险**
- 许可证地雷：InsightFace 权重非商用、Flux.1-dev 非商用、Fish Speech 权重非商用、edge-tts 服务未授权、MoneyPrinterTurbo 内置字体/音乐权利、WanGP 非 OSI 许可（产品化隐患）、ComfyUI GPL-3.0（打包分发传染）。
- 维护风险：cubiq 一致性三件套 maintenance-only、ComfyUI-GGUF 停更近一年、多个 Skill 仓库星标个位数无社区验证。
- 隐性成本：Skill 类项目消耗宿主 Agent 额度；Jellyfish/novelvids 生成环节大概率付费 API，未核实前按付费处理。
- 硬件误判：T4 无 FP8/BF16，凡主推 fp8_scaled/BF16 的工作流在 T4 上要么报错要么慢速模拟；双 T4 不能合并显存。

**未核实（需首跑实测或查原文）**
- T4 上 TI2V-5B 704×1280 与 A14B Q4+LoRA 的实际单条耗时；GGUF+LoRA 叠加稳定性；ComfyUI 原生 int8 Wan 权重是否存在且支持 T4。
- PenShot 竖屏参数可控性；continuity-board 在 T4 的 fp8 性能与竖屏改造；Jellyfish/novelvids 本地模型端点支持。
- GPT-SoVITS 权重 MIT 原文；CosyVoice 纯 CPU 推理；WhisperX 中文对齐质量；IP-Adapter/PuLID/InstantID 权重许可证；各仓库确切最近推送日（已逐项标注）。
