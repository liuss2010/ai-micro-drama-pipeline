# AI 竖屏短剧量产手册

> 适配约束：Colab 单卡 T4 15GB 生图；Kaggle 双卡 T4 跑 Wan2.2 图生视频；免费额度、会话会断；目标持续量产，不是单条炫技。
> 核查时点：2026-12-23。只用公开免费资料，未买课。
> 标注：【官方/法规】法规或平台/模型官方口径；【公开数据】公开文件大小/规格/实测；【经验】创作者与行业文章共识；【估算】按约束推算，须自测校准；【不确定】口径冲突或无实测。

## 0. 总原则

1. **一集 = 一个冲突、一次反转、一个未答问题**；60–90 秒、场景 ≤2、主要人物同框 ≤2 人。
2. **镜头预算先于剧本**：Wan2.2 常见 81 帧/16fps ≈5 秒一条，剪辑可用常 2–4 秒。90 秒全动态需 23–35 个可用镜头；量产设计 **14–20 个生成镜头 + 静态图数码推拉/反应复用**【估算】。
3. **把难生成的动作改写成易生成的反应**：打斗→音效+反应+结果；多人对峙→正反打单人；精细拿取→切在接触前+物件特写；长台词→画外音+听者反应。
4. **一致性靠资产台账，不靠临场提示词**：角色卡、场景卡、服装卡、拆集表、分镜表是唯一事实源；卡内字段逐字复用，只改镜头卡。
5. **先标定再承诺产量**：T4 上 Flux/Z-Image/Wan2.2 的真实单条耗时无可靠公开实测；第一周基准测试替换所有【估算】。

---

## 1. 选题与钩子

### 1.1 题材分级（按 AI 生成成本）【经验/推断】

| 梯队 | 题材 | 理由 |
|---|---|---|
| S 优先 | 现代都市情感/家庭伦理、职场逆袭、单场景悬疑、身份错位喜剧 | 现代服装易一致、1–2 场景复用、冲突靠台词反应 |
| A 可做 | 甜宠/先婚后爱、现代重生复仇、单场景古风情感、年代家庭 | 情绪引擎强；服装发型一致性是成本 |
| B 谨慎 | 多场景探案、穿越、豪门商战 | 道具文件多、文字易崩、换装转场多 |
| C 避开 | 武侠玄幻打斗、末世科幻、战争、体育舞蹈、群像、儿童/动物主角 | 复杂动作+多人交互是 AI 视频弱项 |

### 1.2 立项打分（每项 0–2 分，总分 <12 不立项）【推断】

一句话卖点（谁+想要什么+被什么拦+秘密/期限）／情绪引擎可每集复用／主场景 ≤2 且覆盖 70% 集数／核心 3 人、同框 ≤2／动作以坐站走近回头为主／每人 1 套标志装／能列出 20 个集尾问题／原创脸声与合规。

### 1.3 3 秒钩子公式【经验】

**[反常画面] + [带刺台词/屏显问题] + [答案延迟]**；不介绍人物地点，8–15 秒再加码。

类型：身份反转、关系错位、危机倒计时、秘密被撞见、委屈前置、结果前置、反常事件、选择逼迫、证据反转、规则悬念。

自检：静音看首帧能否猜出冲突？3 秒内是否出现委屈/秘密/期限之一？答案是否被延迟？

> 【不确定】网传“3 秒留存 40–50%、完播高 37%”等数字多为估计，非受控实验，不进立项测算。

### 1.4 标题与封面【经验】

封面管点击、标题管预期、内容须兑现。封面：主体占 ≥1/3、字 ≤8、强表情冲突帧、强对比、系列固定色块字位、**缩到缩略图尺寸检查**；中文后期加、人物用成片帧；同时检查 3:4、1:1 裁切。标题十几字一行：疑问型／反差型／身份型／期限型。

### 1.5 完播与追更设计【经验】

- 完播：0–3 钩 → 3–20 危机加重 → 20–65 小爽点/小反转 → 65–90 下集问题；每 15–20 秒一个信息增量。
- 追更：集尾六类轮换——揭秘前一拍、威胁、抉择、来人、反转、倒计时，切在发生前一拍。
- 前 3 集拉新、后续留存；最强反转不藏到第 10 集后。

### 1.6 低成本测题：三级漏斗【推断】

每级只改一变量：①图文测 5 个卖点+封面字，看是否有人问“然后呢”；②15–30 秒钩子样片（3–6 镜头）测 3 个题材，看 3 秒留存/完播/评论提问/合集点击的**相对值**，以自己账号近 10 条中位数为基线，连续 2 次高于基线才晋级；③3 集试播验证追更，同时记录每集生成镜头数、重抽数、工时——数据好但重抽翻倍的题材量产判死刑。

---

## 2. 剧本与拆集

### 2.1 时长与结构

竖屏剧通常 9:16、单集 1–2 分钟【公开数据】。本手册用 **60–90 秒**，120 秒只给卡点集；先做能收尾的 10–30 集【推断】。

90 秒起承转钩：0–3 起·钩 → 3–20 承·压（目标被拒、代价说清）→ 20–50 转·升（信息增量×2）→ 50–75 转·兑（小反转、权力易手）→ 75–90 钩·断（揭秘前一拍切断）。
60 秒版：0–3 / 3–15 / 15–40 / 40–52 / 52–60。

### 2.2 一集一冲突一反转

冲突 = 主角想要 X、对方以 Y 阻止、期限/代价 Z（写不出 Z 是假冲突）。反转 = 旧信息重排：先给真相一半（观众见 A、人物以为 B），反转时 A 含义改变。每集只解决一件事、只新增一个关键信息。

### 2.3 台词密度

纯对白段 220–260 字/分钟；全集平均（含停顿反应）**130–190 字台词/分钟**，90 秒集 ≈200–280 字台词，单句 ≤20 字，一集最多一句设定说明句【推断，语速区间有公开来源】。写完朗读掐表。

### 2.4 拆集表模板（一行一集）

| 字段 | 说明 |
|---|---|
| 集号/集标题 | 含冲突不含结局 |
| 一句话事件 | 本集发生什么 |
| 开场钩子+类型 | 3 秒内出现 |
| 中段信息增量 | ≥2 个 |
| 本集反转 | 权力/信息易手点 |
| 集尾问题原句 | 未答问题原文 |
| 场景 ID | ≤2 |
| 出场人物 ID | 同框 ≤2 |
| 关键道具 ID | 台账管理 |
| 镜头数预算 | 生成/静态复用分开记 |
| 风险镜头+替代方案 | A–D 分级 |
| 卡点标记 | 是否付费/广告卡点集 |
| 状态+重抽次数 | 产能复盘依据 |

### 2.5 人物小传与一致性管理

小传字段：姓名/年龄感/身份｜欲望｜恐惧软肋｜秘密及揭晓时点｜声口（句长/用词/口头禅）｜视觉锚点 ≤3（发型/标志装/配饰）｜禁止变化｜参考图 ID/种子/权重｜声音 ID｜关系表（表面/真实）。

一致性纪律【经验】：提示词救不了漂移，必须固定参考图锚定；侧脸/3/4 角易崩，少写大转头；分层排查（脸/发型/服装/光线/道具/声音）；场景圣经（定妆空镜+光线方向+道具位置）；服装制服化，换装只在集间并更新参考图版本。

---

## 3. 镜头语言

### 3.1 Wan2.2 总原则【官方指南口径】

图生视频提示词 = **动作 + 运镜**，不复述画面；一条约 5 秒只装一个动作+一个运镜；想静止明写 `fixed camera`；环绕 <45°。

口诀：**一镜一动作、一镜一运镜、动作带速度词，次级运动（发丝/窗帘）最多一个；提示词只写要发生的事。** 小样本实验显示正向词写 “no hands / hand holding phone” 会把手/手机召唤进画面，纯动作描述+负面词更好。

### 3.2 可控性分级【推断】

| 级 | 景别/机位 | 运镜 |
|---|---|---|
| A 量产 | 单人中近景/近景、物件特写、背影剪影、空镜 | 固定、后期数码慢推拉、极慢横移 |
| B 挑片 | 单人中景、双人静态同框（不接触）、过肩虚化 | 慢推/慢拉、小幅摇俯仰、慢侧跟 |
| C 限量 | 全景、3/4 侧脸转头、极端角度 | 环绕<45°、组合运镜、手持微晃（优先后期加） |
| D 避开 | 多人互动、镜面反射、人群俯拍、第一人称手部 | 环绕>45°、甩镜、穿越、长调度 |

竖屏适合单人纵向与上下权力关系（站/坐、俯/仰）；“并排对峙”改前后景深或正反打。

### 3.3 分镜表模板（一行一镜）

| 字段 | 说明 |
|---|---|
| 镜号 | 如 E01-S03 |
| 成片时长 | 生成 5s 取哪段 |
| 景别/机位 | A–D 分级 |
| 画面 | 一人一动作 |
| 台词/声音 | +口型要求 |
| 运镜 | 一镜一个 |
| 首帧图 ID/种子 | 可复现 |
| I2V 提示词 | 动作+速度+运镜 |
| 负面词 | 只放见过的崩坏 |
| 风险等级 | A–D |
| 替代方案 | 崩了怎么拍 |
| 生成记录 | 尝试次数/选中文件/废弃原因 |

### 3.4 易崩清单与替代拍法

| 易崩 | 替代 |
|---|---|
| 多人同框互动 | 正反打单人；双人只静态对峙；第三人画外音+门口背影 |
| 手部精细动作 | 切在接触前→结果特写；手出画；桌面滑入+反应 |
| 打斗/拉扯/拥抱 | 音效+脸侧转近景+散落物件；推搡改单人后退撞桌沿 |
| 口型特写长台词（Wan2.2 I2V 无声） | 中景短句；长台词拆给听者反应+画外音；关键句近景 ≤20 字；字幕担信息 |
| 文字/文件/手机屏 | 只拍无字封面/亮屏，后期贴字；剧本标【屏显】 |
| 转身走远/上下楼/开车/吃喝 | 拆三镜；吃喝改“放下杯子” |
| 集内换装换发型 | 只在集间换，更新参考图版本 |
| 镜面/水面/玻璃 | 避开或虚化背景；镜中人用静态图+后期合成 |
| 背景人群 | 空场景+画外议论声；背景虚化静态图 |

零算力补救：静态图+数码慢推与动态镜交替；每主角预生成惊/怒/忍/笑反应库跨集复用；声音先行替代动作。


---

## 4. 文生图流水线（Colab 单卡 T4 15GB）

### 4.0 T4 硬约束与 Colab 合规

- T4 是 Turing 架构，**无 BF16、无 FP8 硬件加速**，只有 FP16/INT8/INT4 Tensor Core；FP8 权重在 T4 上只省显存不加速，BF16 转 FP16 跑可能溢出/黑图【公开数据】。网上“FP8 快如闪电”教程按 RTX 40/50 系写，速度结论不适用。优先级：**原生 FP16（SDXL）> GGUF/NF4 量化 > FP8（只省显存）> BF16 原版**。
- Colab 免费版单次最长 12 小时，GPU 配额与空闲超时官方不公布、动态变化，不能按“每天 X 小时”排产【公开数据】。
- **合规红线**：Colab 官方 FAQ 明确免费版禁止绕过 notebook 界面、主要通过 Web UI 交互，并点名内容生成类 Web UI【官方】。**不要用隧道开 ComfyUI 网页版当生产方案。** 合规做法：notebook 单元格代码驱动——ComfyUI 无头服务在 runtime 内部启动，单元格用 HTTP API（`POST /prompt`）提交 API 格式工作流、轮询 `/history`、contact sheet 显示回 notebook 筛选。任务队列在代码/CSV 里，断线可恢复。

### 4.1 模型选择

**结论：量产主线 SDXL（fp16）+ 角色 LoRA + IP-Adapter/InstantID 辅助 + ControlNet 锁姿势/场景；Flux.1 schnell GGUF / Z-Image Turbo GGUF 只做定妆图、封面与复杂构图；Flux.1 dev（非商用许可）、Qwen-Image 原版不进批量。**

| 模型 | 显存量级 | 步数 | T4 单图速度 | 中文 | 一致性生态 | 许可 | 定位 |
|---|---|---|---|---|---|---|---|
| SDXL fp16 写实微调 | 权重约 6.5GB，1024² 约 8–10GB【公开数据】 | 25–30（Lightning 4–8） | 【估算】15–25s/张；Lightning 4–8s/张 | 差，英文标签式提示词 | 最全：LoRA/ControlNet/IP-Adapter/InstantID/PuLID | OpenRAIL++ 可商用 | **量产主力** |
| Flux.1 schnell GGUF Q4/Q5 | Q4_K_S 约 6.8GB、Q5_K_S 约 8.3GB + T5 编码器；峰值【估算】10–13GB | 4 | 【估算】20–50s/张【不确定】 | 中等 | 中 | Apache 2.0 | 定妆/封面/复杂构图 |
| Flux.1 dev GGUF/NF4 | 同 schnell | 20–25 | 【估算】2–5 分钟/张 | 中等 | 中 | **非商用** | 不推荐 |
| Z-Image Turbo GGUF | 合计约 10–12GB【公开数据/估算】 | 8，CFG 1.0 | 【估算】15–40s/张【不确定】 | 强（Qwen3 编码器） | 弱–中（新模型） | Apache 2.0 | 中文定妆/场景概念图，第二主力试点 |
| FLUX.2 klein 4B 蒸馏 | 约 8.4GB（FP8、5090 实测）【公开数据】 | 4，CFG 1 | 【不确定】 | 中–强 | 原生多参考图编辑，潜力大但生态新 | Apache 2.0 | 一致性新路线试点 |
| Qwen-Image 20B GGUF | Q4 变换器约 13.1GB + 编码器，须大量卸载 | 20–50 | 【估算】数分钟/张 | 最强，图内中文招牌 | 中 | Apache 2.0 | 个别英雄帧，不进批量 |
| Kolors | UNet 5.16GB + ChatGLM3 编码器，量化后约 10–13GB | 约 50 | 【估算】30–60s/张 | 强 | SDXL LoRA 不兼容 | Apache 2.0 | 中文语义帧备选 |

取舍：首帧最终过图生视频再“重画”一遍，边际画质被稀释，**一致性与出图量才是瓶颈**。图内文字（招牌/信件/手机屏）原则上不在首帧生成，后期贴图解决。SDXL 底模选一个写实微调固定版本，不要中途换。Lightning/Turbo 蒸馏模型须 CFG≈1–2、4–8 步。

### 4.2 部署与断线恢复

目录分工：**代码可重建、资产必持久、队列必落盘**。

```
/content/ComfyUI/            # 每会话 git clone + pip install 重建
/content/drive/MyDrive/drama/
  workflows/   *.json（UI + API 格式，版本化命名）
  prompts/     episodes/ep01_shots.csv（镜头表，唯一事实源）
  assets/      characters/ scenes/ wardrobe/
  loras/       *.safetensors（小文件，必须放 Drive）
  outputs/     ep01/shot012/cand03_seed1234.png + 同名 .json sidecar
  state/       ep01_progress.jsonl
```

- Drive 免费 15GB 且与邮箱共享是真约束：**SDXL 主力模型放 Drive，Flux/Z-Image 按需下载**；模型记录来源 URL + SHA256 校验。不要把 ComfyUI 本体跑在 Drive 上（FUSE 慢且易损坏），本体在 `/content`，只软链接 models/loras、output。
- 版本锁定：ComfyUI 与 custom node 记录 commit hash 写进 notebook 第一格；custom node 只装必需的（ComfyUI-GGUF、IPAdapter_plus、InstantID、ControlNet aux、Impact Pack 可选）。
- 幂等恢复：镜头表 CSV 每行一个候选任务；输出确定性命名；启动扫描已存在 PNG 跳过已完成；每完成一张立即写 sidecar JSON + progress 日志；单元格小块运行（每块 20–40 张【估算】），看完 contact sheet 再跑下一块。
- `--lowvram` 仅显存紧张时开；每会话先记录 `nvidia-smi`/`free -h` 实际规格。

### 4.3 角色一致性

| 方案 | 准备成本 | 效果 | 定位 |
|---|---|---|---|
| 固定种子+提示词模板 | 零 | 弱：换动作/景别脸就漂 | 只能辅助 |
| IP-Adapter Plus Face（SDXL） | 1 张参考图，组件约 3.35GB | 中 | 定妆探索、数据集生成、量产辅助；插件已维护模式，锁版本 |
| IP-Adapter FaceID | 1 张图+InsightFace | 中，锁身份更强 | InsightFace 模型非商用，商用需评估 |
| InstantID（仅 SDXL） | 1 张图，组件约 4.2GB | 中–高，单图保真最高档；关键点 ControlNet 牵制姿势 | 近景/特写、定妆 |
| PuLID（SDXL/Flux） | 1 张图 | 中–高，提示词服从性优于 InstantID | Flux 定妆；与 Flux GGUF 叠加 15GB【不确定】 |
| 参考图编辑（klein/Qwen-Edit） | 1–多张图 | 中–高 | 新路线试点 |
| **角色 LoRA（SDXL）** | 数据集+训练 | **高且稳定**，跨服装/角度/光线最可靠 | **量产定版** |

**LoRA 训练（T4 可行）**：数据集 15–30 张（20–25 甜点），正/45°/侧面、不同表情光线、近景+半身+全身，1024px 级；caption 写触发词+变化部分，不写要锁定的长相。参数：rank 16–32、batch 1、1500–3000 步、学习率约 1e-4 起、cache latents + gradient checkpointing + 8-bit 优化器，显存可压到约 10GB【公开数据】。时长公开说法互相矛盾，排产按【估算】每角色 1–2 小时、单独占一个会话。每 epoch 存 checkpoint 到 Drive 支持续跑；用固定 seed 8 张验收图选 epoch，只看图不看 loss。

数据集来源：Flux schnell/Z-Image/klein 出定妆英雄图 → InstantID/IP-Adapter 扩多角度多表情 → **人工剔除不像的**（决定 LoRA 上限）→ 训 SDXL LoRA。

量产组合：

```
定妆期（每角色一次）：Flux schnell GGUF / Z-Image 英雄图 → 人工定版
                    → InstantID/IP-Adapter 扩数据集 20–25 张 → 训 SDXL 角色 LoRA
量产期（每镜头）：SDXL + 角色 LoRA（权重约 0.7–1.0【估算，逐角色标定】）
                    + IP-Adapter 低权重（约 0.3–0.6【估算】）锁脸
                    + 服装/场景卡提示词 + 需要时 ControlNet
特写：InstantID 加强；远景/背影：只靠 LoRA+服装卡
双人：分开生成再合成/inpaint，或区域提示词；双 LoRA 同图易串脸
```

### 4.4 场景、服装、道具一致性

- **场景圣经**：常用场景做空镜定版图+场景卡（布局、主色调、光源方向、标志物、时段）。复用由弱到强：场景卡提示词逐字复用 → seed 家族 → IP-Adapter style/composition 低权重 → ControlNet Depth/Canny 锁空间 → 空镜底图 img2img/inpaint 只改人物区。**光线一致性比物件一致性更影响观感**，光源方向/色温/时段写死。场景 LoRA 只对贯穿全剧主场景值得训。
- **服装卡**：每套造型一个 ID（`OUTFIT_A01`），描述到可复现粒度（款式+具体色名+材质+领口/纽扣/配饰+发型鞋履），逐字复用。换装 inpaint 比提示词更稳。
- **道具**：标志性道具单独参考图，需要时 inpaint 植入；手持道具镜头预留更高候选数。
- **连续性台账**：镜头表加 `outfit_id / scene_id / props` 列，出图前按台账拼提示词，筛选时按台账验收。

### 4.5 批量出图与筛选：两段式漏斗

```
阶段1 草稿：SDXL Lightning 4–8 步，768×1344，每镜头 4 候选 → contact sheet 选 1
阶段2 精修：入选图 img2img 低 denoise（约 0.25–0.45【估算】）普通版 25 步 → 面部修复 → 定版
阶段3 导出：裁切/放大到交付尺寸，写 sidecar，入选图同步 Drive
```

筛选评分卡（每张 10 秒）：脸像不像 / 服装对不对 / 手与道具 / 构图与安全区 / 有无伪文字水印；任一硬伤直接淘汰。候选可用率【估算】：单人中近景约 1/3–1/2，双人/手持道具/大动作约 1/6–1/10；候选数按难度分档（简单 3、常规 4、困难 6–8）。

### 4.6 首帧图规范（9:16）

- 生成尺寸：**768×1344**（草稿/常规）或 **832×1472**（精修）。交付/图生视频输入 **720×1280** 通用档；Wan 系竖版 480×832 / 720×1280。首帧母版 ≥ 视频输入尺寸，导出一次性裁切与视频输入严格一致，母版 PNG 永久保存（带工作流元数据）。
- 安全区【经验估算】：顶部 8–12% 不放脸；底部 18–25% 字幕区，脸/手/道具/剧情信息禁止进入，首帧不生成文字；右侧约 12% 下半部避开按钮列；眼睛落在上 1/3 附近。
- 为运动留白：朝向/运动方向前方留空间；选动作起始中性姿态；手脚不贴边不出画；单镜头单动作。

### 4.7 提示词模板（角色卡/场景卡/镜头卡）

维护中文设定，程序拼英文提示词（SDXL）；Z-Image/Kolors 可用中文自然句版。

```yaml
# 角色卡 characters/lin_xiaoyu.yaml
id: CHAR_LIN
trigger: "linxiaoyu"
lora: "char_lin_v3.safetensors"
lora_weight: 0.85
face_ref: "assets/characters/lin_face_ref.png"
appearance_en: "28-year-old East Asian woman, oval face, long straight black hair
  with side part, natural makeup, small mole below left eye"
body_en: "slim build, 165cm"
negative_en: "different person, changed hairstyle, heavy makeup, western features"
outfits:
  OUTFIT_A01:
    desc_en: "cream white knit sweater, high-waist beige wide-leg trousers,
      thin gold necklace, white sneakers, hair in low ponytail"

# 场景卡 scenes/living_room.yaml
id: SCENE_LIVING
plate: "assets/scenes/living_room_plate.png"
desc_en: "modern Chinese apartment living room, light oak floor, off-white sofa
  on the left, floor-to-ceiling window on the right, warm afternoon sunlight
  from the right, soft shadows, beige and warm grey palette"
lighting_en: "warm 4500K afternoon light, soft diffused shadows"
negative_en: "night, neon light, cluttered, luxury mansion"

# 镜头卡（镜头表 CSV 一行）
shot_id: EP01_S012
characters: [CHAR_LIN]
outfit: OUTFIT_A01
scene: SCENE_LIVING
shot_type: "medium shot, eye-level, vertical composition"
action_en: "standing by the window holding a mug with both hands,
  looking outside, slight smile, calm mood"
camera_en: "85mm lens look, shallow depth of field, cinematic still"
candidates: 4
seed_base: 2026122300
```

拼装顺序：`trigger + appearance + outfit + action + scene desc + lighting + shot_type + camera + quality 词`；负面词 = 全局负面（畸形手、多指、伪文字、水印、低清）+ 角色负面 + 场景负面。**卡内字段逐字复用、只改镜头卡。**

### 4.8 每集出图量与 Colab 排产【估算模型】

单集 60–90 秒、单镜头成片 3–5 秒 → 15–25 镜头/集。

| 规模 | 草稿候选 | 精修 | 返工预留约 25% | 总出图量 |
|---|---|---|---|---|
| 20 镜头 | 80 | 约 30 | 约 25 | **约 135 张** |
| 30 镜头 | 120 | 约 45 | 约 40 | **约 205 张** |

时间账（草稿 6s/张、精修 20s/张）：20 镜头集纯采样约 25–35 分钟；加启动/装环境/下模型 10–20 分钟、人工筛选 20–40 分钟 → **一个会话约 1.5–2 小时做完一集的图**。草稿用普通版则纯采样约 1 小时；Flux dev 量级跑候选 4 小时以上且大概率被断。

排产纪律：按“会话”排产，一次会话目标 = 一集草稿或一集精修或一个角色 LoRA，三者不混做；固定开局（挂 Drive→拉代码锁版本→冒烟 1 张→小块队列→contact sheet）；优先级队列先跑卡住全集的镜头；筛选与 GPU 并行，结论写回镜头表；不用 GPU 时切 CPU 或断开，不空转占卡。

**第一周只做三件事**：①基准测试（SDXL 普通/Lightning、schnell GGUF、Z-Image GGUF 各 10 张，记录单图时间/峰值显存/成功率）；②主角定妆+LoRA 闭环；③一集的量演练断线恢复（主动断开、重连、续跑）。之后再谈产量。


---

## 5. 图生视频流水线（Kaggle 双卡 T4 + Wan2.2）

### 5.1 版本选择与双 T4 可行性

**主力：I2V-A14B GGUF Q4_K_M（或 Q5_K_S）+ LightX2V 4 步 LoRA（高/低噪配对），竖屏 480×832、16fps、65 帧≈4.1s 或 81 帧≈5.1s，CFG 1.0，euler+simple，shift 5。双卡各跑一个独立 ComfyUI 进程/队列，不要单任务切双卡。走量/预演：TI2V-5B FP16（10.0GB）或 GGUF Q8_0（5.4GB）。**

| 模型 | 结构 | 原生规格 | 官方显存说法 |
|---|---|---|---|
| TI2V-5B | 5B dense，高压缩 VAE，文生+图生 | 704×1280 等 720P，24fps | 官方脚本 ≥24GB；ComfyUI offload 可适配低显存 |
| I2V-A14B | MoE 高/低噪专家各 14B，总 27B 激活 14B；图生+首尾帧 | 480×832 / 720×1280，16fps | 官方脚本单卡 ≥80GB，量化+offload 才能上 T4 |
| T2V-A14B | 同上，文生 | 同上 | 本流水线基本不用 |

量化显存【公开数据】：A14B 每专家 FP16/BF16 28.58GB、FP8 14.29GB（15GB 卡无激活余量，不作默认）、GGUF Q6_K 约 12.0GB、Q5_K_M 10.8GB、Q5_K_S 10.14GB、**Q4_K_M 9.65GB（一对 19.30GB，推荐）**、Q3_K_M 7.18GB（兜底，不做正片）。5B：FP16 10.0GB、GGUF Q8_0 5.4GB、Q4_K_M 3.43GB。共享件 umt5_xxl FP8 版 6.74GB；VAE 不可混用——14B 用 `wan_2.1_vae`、5B 用 `wan2.2_vae`（1.4GB）。

**FP8 在 T4 上不是加速**：T4（Turing sm_75）无 FP8/BF16 硬件 Tensor Core，FP8 只能反量化到 FP16 算【官方规格】。GGUF 在 T4 的价值是装得下、少 offload，不是加速。BF16 转 FP16 有溢出黑帧/NaN 风险（VAE 最敏感），ComfyUI 需 `--force-fp16` 并实测。FlashAttention-2 不支持 Turing，走 PyTorch SDPA；SageAttention 在 sm_75【需实测】勿默认开。

**双卡真约束是系统内存**：Kaggle T4×2 约 4 核、29GB RAM、`/kaggle/working` 约 20GB【公开口径】。两个 A14B 进程同时 offload 可能逼近/超过 29GB。对策实测三选一：a) 双卡都跑 5B；b) 一卡 A14B 正片+一卡 5B 预演/后处理；c) 双卡 A14B 但预编码卸载文本编码器、限缓存、GGUF mmap。模型一对 19.3GB+编码器 6.7GB 已超 20GB 持久盘，**模型不存 working**，挂 Kaggle Dataset 输入或每会话从 HF 拉取到临时盘。

**速度量级（不编造 T4 速度）**：未找到可信“Kaggle 双 T4+Wan2.2”公开计时。锚点：5B 720P 5s 在 4090 官方脚本约 525s；3070Ti 8GB 5B FP16 ComfyUI 832×480/49 帧/20 步约 60s、1280×704/121 帧约 11 分钟；H200 A14B Lightning 4 步 640×640/81 帧约 23–25s/条（只证明 4 步蒸馏是最大杠杆）。规划区间【估算，误差可能 ±2 倍】：T4 480×832/65–81 帧/4 步 A14B-Q4 单卡约 **3–12 分钟/条**；5B 480 级 20 步约 2–6 分钟/条；704×1280/24fps/121 帧可能 10 分钟以上。

标定协议：固定首帧+提示词，矩阵测 {5B, A14B-Q4} × {480×832/65 帧, 81 帧, 704×1280/97 帧} × {4 步, 20 步（仅 5B）}，记加载/每步秒数/VAE 解码/峰值显存与 RAM/双进程衰减，每格 2 次取慢者。

### 5.2 ComfyUI 工作流要点

**A14B I2V 节点链**：`LoadImage→WanImageToVideo`；双专家各一条 `UnetLoaderGGUF→LoraLoaderModelOnly(LightX2V)→ModelSamplingSD3(shift)`；`CLIPLoader(umt5, type=wan)→CLIPTextEncode×2`；`KSamplerAdvanced(高噪 0→2, add_noise 开, leftover 开)→KSamplerAdvanced(低噪 2→4, add_noise 关)→VAEDecode(wan_2.1_vae)→CreateVideo(16fps)→SaveVideo`。双专家共用 conditioning，单专家必坏；shift：Lightning=5、标准 20 步=8。

**5B**：单模型链 `Wan22ImageToVideoLatent→KSampler→VAEDecode(wan2.2_vae)→CreateVideo(24)`。

**首尾帧 FLF2V**：A14B 原生 `WanFirstLastFrameToVideo` 复用 I2V 权重；两图同宽高比、宽高步进 16、帧数 4n+1。5B 需社区节点【需实测】，关键镜优先 A14B FLF。首尾帧机位/光线一致、只变状态，防 morph 溶解。

**提示词**：只写运动+镜头，不复述画面。公式：`[主体简称]+[一个主动作：幅度+速度+结果]+[背景小运动]+[一个镜头运动]+[什么不变]`；FLF 写 `起始→变化过程（速度）→结束+镜头一致性`。镜头词 slow push-in/pan/tilt/orbit/tracking/fixed camera 并写速度；避免切镜、长动作链、可读文字、声音对白。

**负面词**：20 步 CFG≈4–6 时保留官方模板负面词；Lightning CFG=1.0 时负面词基本无效，靠正向词+换 seed。

**步数/CFG/LoRA**：默认 LightX2V 4 步（2+2）CFG 1.0 shift 5，LoRA 高/低噪配对、强度 1.0；标准 20 步（10+10）CFG≈4 shift 8 仅 hero 对照（T4 约 5 倍耗时【估算】）；折中 6–8 步 CFG 1–1.5【需实测】。风险：动作变弱/慢动作感、遵循弱于 20 步、Q4+蒸馏双重有损（hero 镜 Q5 或 20 步复核）、版本/高低噪错配出隐性废片——manifest 记 LoRA 文件名+hash。

**分辨率/帧率/时长**：A14B 默认 480×832/16fps/65 帧 4.1s（81 帧 5.1s 给完整动作镜）；720×1280 仅 hero 实测后（像素量 2.16 倍）；5B 原生 704×1280/24fps 耗时大适合慢镜，降 480×832【非官方尺寸需实测】做预演。帧数恒 4n+1。16fps 靠 RIFE 补帧交付。单镜生成 3–5s、剪辑留 2.5–4s 可用段。

### 5.3 批量队列与断点续跑

- 每卡一进程 `CUDA_VISIBLE_DEVICES=0/1 --port 8188/8189 --force-fp16`，HTTP `/prompt` 驱动，Kaggle 不开 GUI。
- `manifest.jsonl` 每行一镜（首/尾帧、提示词、seed、模型/量化/LoRA、尺寸/帧数/步数/CFG/shift、priority），`task_hash` 幂等键。
- 完成一条即：落盘→ffprobe+抽帧防黑帧校验→写 done 标记→**立即上传远端**→领下一条，不攒批。同提示词多 seed 缓存文本 conditioning。
- Kaggle 约束【公开口径】：会话 ≤12h、周额度约 30h、周六 00:00 UTC 重置、空闲 20–60 分钟断（按 20 规划）、working 约 20GB 且 Save Version 后才持久、容器文件会话结束即失。
- 三层持久化：①模型做私有 Kaggle Dataset 挂载（只读免下载）；②产物每条即时传出——HF Hub 私有仓（推荐）或 rclone→Drive（凭证存 Kaggle Secrets），Save Version 仅兜底；③manifest+done 同传，新会话一条命令拉状态续跑。长批用 Save & Run All commit 模式防空闲断；额度按墙钟计、双卡 1h 计 1h，开会话前备齐首帧与 manifest，跑完立即停。

### 5.4 失败重试策略

OOM→降档（81→65 帧/Q5→Q4/关并行）；黑帧→查 fp16/VAE；不动/过猛→改幅度词换 seed；变形→缩时长/FLF 锁尾/降复杂度。同参数最多 2 seed，仍废改词或拆镜；每镜尝试预算入 manifest（hero 4、普通 2）。废片率先验【估算】30–50%，按 1.4–2.0 倍镜头数备尝试量；抽帧拼图快速审片，可用率回灌模板。

### 5.5 后处理（免费）

RIFE 补帧 16→32fps，大动作重影试 FILM；Real-ESRGAN x2（480×832→960×1664）后 lanczos 至 1080×1920，逐帧超分有闪烁、4x 超分再降 2x 可减轻；SeedVR2 等时序超分 T4 耗时【需实测】不作默认。补帧/超分顺序 A/B 后全集统一；后处理放本地/Colab 闲时，不占 Kaggle 正片额度。

### 5.6 算力预算与排产【估算】

周额度约 30h 浮动，规划可用 **24h/周**（扣 20% 标定/下载/故障）。一集 60–90s、单镜可用 3–4.5s ≈16–24 镜，含废片 **24–36 次生成**（中位 30）。情景推算（双卡并行效率 0.85）：

| 单条单卡耗时 | 每集墙钟（30 次） | 理论集数/周 |
|---|---|---|
| 3 分钟 | 0.88h | 约 27 |
| 5 分钟 | 1.47h | 约 16 |
| 8 分钟 | 2.35h | 约 10 |
| 12 分钟 | 3.53h | 约 6.8 |
| 20 分钟（720P/20 步量级） | 5.9h | 约 4 |

守 480+4 步额度充足，产能上限在首帧/审片/废片率；默认 720P 或 20 步产能掉到个位数。**标定前对外按每周 2–3 集保守排，标定后按实测重算。** 分工：Colab 单 T4 做生图、5B 低清预演、超分补帧；Kaggle 双 T4 只做 I2V 正片 commit 跑批。一周 2–3 个会话，节奏：Day0 分镜+首帧 → Day1 跑批+审片 → Day2 补抽废镜+后处理剪辑；两集错峰共用队列以 priority 区分。

---

## 6. 剪辑、配音、字幕

### 6.1 免费工具链

| 环节 | 免费方案 | 限制 |
|---|---|---|
| 快速剪辑、自动字幕、模板 | 剪映/CapCut | Pro 模板/字体/音乐/特效可能带水印或锁导出；国内外版规则不同 |
| 精剪、调色、混音 | DaVinci Resolve 免费版 | 最高约 4K UHD 60fps；Studio 专属特效加水印 |
| 批量转码、烧字幕、响度统一、抽帧 | FFmpeg | 命令行成本；烧录后不可改 |
| 字幕校对 | 自动识别 + 人工改 SRT/ASS | 人名/方言/重叠对白必须人工过 |

工作流【经验】：剧本先拆集（台词表按集-角色-台词-情绪-时长编号）→ **先配音后剪画面**（配音时长反推镜头长度）→ 剪映做样片验节奏字幕封面 → DaVinci 做母版（调色/混音/字幕样式/片头片尾）→ FFmpeg 批量出片统一规格 → 保留工程与授权凭证（申诉证据链）。

FFmpeg 母版规格示例：

```bash
ffmpeg -i input.mp4 \
  -vf "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,fps=30" \
  -c:v libx264 -profile:v high -pix_fmt yuv420p -b:v 10M -maxrate 12M -bufsize 20M \
  -c:a aac -b:a 192k -ar 48000 -movflags +faststart output.mp4
# 烧录 ASS 字幕
ffmpeg -i input.mp4 -vf "ass=episode01.ass" -c:v libx264 -b:v 10M -c:a copy output_sub.mp4
```

响度：两遍 `loudnorm`，经验目标综合响度约 -16 至 -14 LUFS、真峰值约 -1.5 dBTP（非平台强制标准）【经验】。不要用 FFmpeg 清元数据去 AI 标识（法规禁止，见 §8）。文件名固定：`剧名_S01E01_1080x1920_30fps_v1.mp4`。

### 6.2 免费 TTS 与版权

| 方案 | 可用性 | 商用注意 |
|---|---|---|
| Edge TTS / edge-tts | 无需注册，中文音色自然，适合打样旁白；情绪控制弱 | **高风险**：库开源 ≠ 微软语音服务/生成音频商用授权；微软问答公开回复称未找到变现授权文件，商用建议 Azure AI Speech 或书面授权【官方问答】 |
| CosyVoice | 阿里开源，零样本克隆、跨语言、方言 | 公开核查代码与权重 Apache-2.0，相对适合商用；仍核具体模型卡 |
| GPT-SoVITS | 少样本克隆、微调固定音色，WebUI 成熟 | 代码/权重 MIT；训练素材来自真人未授权仍侵权 |
| Fish Speech | 多语言零样本、情绪标签 | 许可已转向限制性社区许可，不同权重有非商用/收入上限，逐个核模型卡【不确定】 |

商用判断三层权利：软件代码许可 + 模型权重许可 + 参考声音/训练语料/台词文本权利，三层都干净才相对安全。“免费下载”≠可商用；开源许可不授权克隆真人。保留模型名/版本/下载日期/许可文件/参考音频来源/授权书/生成日期。

**克隆真人声音红线**【法规/判例】：《民法典》第 1023 条第 2 款声音保护参照肖像权；可识别性是判断重点；2024 年北京互联网法院 AI 声音人格权案，录制合同+收费不等于授权 AI 化，判赔 25 万元。不要克隆明星/配音演员/网红/素人/已故人物，除非书面授权写清 AI 合成、商用、平台、期限、转授权。用自己声音风险最低；合作者也要书面授权。

### 6.3 配音选角与情绪【经验】

主角固定音色全剧不换（换音色=换演员）；角色靠音高/语速/口音/停顿区分；旁白与对白分开；情绪先写进台词表（压怒/冷笑/哽咽/耳语/失控）再合成；短句优先，长解释句拆两句加反应镜头；先做 30 秒试音集（3 音色同台词）听手机外放；避免全员播音腔。

### 6.4 字幕样式与安全区

各平台无统一官方安全区像素表，UI 会改版，以下为经验值须真机复核【不确定】。1080×1920 保守做法：顶部 220–288px 不放关键文字；底部至少留 288px、跨平台保守 520–672px；右侧留约 190–205px；左侧 48–86px；字幕带 y≈1100–1500px；中文单行 12–16 字、最多两行，超了拆条不缩字号；字号约 56–72px 起步；行距 1.15–1.25；阅读速度每秒 4–6 汉字，单条尽量 ≥1 秒。

样式：白字+黑描边或半透明底；关键词变色只用于人名/金额/反转词；角色名只在多人同框/画外音/电话音时加；硬字幕适合静音刷与跨平台自有内容但错字不可改；字体查商用授权，优先开源可商用字体并存许可。

### 6.5 BGM 与音效版权

音乐同时涉及词曲著作权+录音制品/母带权利，只拿一层仍可能被投诉。**平台曲库授权通常只覆盖该平台**，抖音热歌搬其他平台不当然合法；剪映/CapCut 曲库商用/带货/跨平台前截图存授权页。相对稳妥来源仍须逐首核：Pixabay Music、Free Music Archive（逐首看 CC0/CC BY/NC，NC 不可商用）、YouTube 音频库（限 YouTube）、Incompetech（CC BY 须署名）。“只用 10 秒/没赚钱/翻唱/sped-up”不是当然免责。

混音【经验】：对白第一，BGM 对白下压低，耳机+手机外放各听一遍；音效每集 3–5 个标志性的即可；电话音/回忆/内心独白用滤镜区分；片头 ≤2–3 秒。

### 6.6 封面与导出

封面母版 1080×1920，查中心 3:4、1:1 裁切；只放剧名或本集钩子+主角脸+集数，文字 ≤2 行缩略图可读；系列同版式同字体同集数位；不用无关夸张脸/假明星脸/假新闻标题。

导出母版【经验】：1080×1920，保持源帧率不无意义转 60fps，H.264 yuv420p，30fps 约 8–12Mbps，AAC-LC 48kHz 约 192kbps，SDR/BT.709。YouTube 官方推荐转述：MP4、H.264 High Profile、AAC-LC 48kHz，1080p SDR 24–30fps 约 8Mbps；Shorts 为方形/竖屏 ≤3 分钟。国内平台最终转码无统一官方表【不确定】。


---

## 7. 发布节奏与数据复盘

### 7.1 更新频率与发布时间【经验，无官方最佳值】

冷启动先备 5–10 集再发；稳定期日更 1 集或一周 3–5 集，固定时间固定合集不断更比频率本身重要；某集明显高于均值时尽快发下一集并置顶合集入口，不一天连发大量同质内容；完结剧分批放出保留讨论，一次性全放适合付费/合集消费不适合推荐流拉新。发布时间无通用黄金时段，按目标观众作息选 2–3 个固定时段轮测两周；不频繁改时间；TikTok/Shorts 按目标市场时区排期。

### 7.2 合集与追更运营【经验】

第一集就建合集/播放列表；标题统一 `剧名 第X集｜本集钩子`；结尾只做一个动作（卡点+下集时间），不同时求点赞收藏关注评论；评论区置顶合集入口、更新时间、上下集说明；付费/广告解锁剧免费钩子要完整，卡点卡在答案揭晓前。

### 7.3 冷启动【经验】

先发 3 集测首帧/标题/封面（剧情顺序不乱）；不买量判断内容，先看自然流 3 秒留存与完播；不用搬运爆款/明星脸/假新闻钩子冷启动；一次只改一个变量。

### 7.4 指标与迭代诊断

| 指标 | 诊断 |
|---|---|
| 3 秒留存 | 首帧、第一句台词、封面与正片一致性 |
| 完播率 | 集长、节奏、中段拖沓 |
| 追更率（各平台口径不同） | 结尾卡点、合集入口、更新稳定性 |
| 互动率 | 情绪点、争议点、收藏价值 |
| 转粉率 | 账号定位与系列承诺清晰度 |

公开参考区间（非官方及格线，样本不可见）【经验/不确定】：3 秒留存约 55–80%、完播约 30–55%、第 1→2 集留存约 55–75%；国内 AI 漫剧文章称前三秒留存低于 65% 优先换首帧、前 5 集完播参考 55%+、追更率 30%+ 较健康。只作内部对照，以自己账号基线为准。

迭代：3 秒留存低完播不低→换开头不重剪全集；3 秒高完播低→删过场提前反转缩解释台词；完播高追更低→结尾卡点弱或合集入口不明；互动高转粉低→强化剧名集数更新承诺。看留存曲线拐点对应到秒数画面台词；看周趋势不追单日波动。

### 7.5 矩阵与防限流【经验+治理转述】

多账号发高度雷同模板视频、批量铺量、互相导流易被判同质化低质/异常行为，公开治理转述称抖音可限流封禁。矩阵≠复制：不同账号不同题材受众剪辑结构节奏；不用矩阵绕版权/AI 标识/付费墙/封号。同一剧多平台分发正常；同一平台多号重复发同一集风险明显更高。

---

## 8. 平台规则（2026 现行口径）

### 8.1 国内总规则：AI 标识办法【官方/法规】

《人工智能生成合成内容标识办法》2025-09-01 起施行，配套强制性国家标准同日实施。AI 生成合成内容含文本/图片/音频/视频/虚拟场景，**AI 配音在内**。显式标识须用户明显感知，视频在起始画面和播放周边适当位置；隐式标识写入文件元数据（生成属性、提供者名称/编码、内容编号），鼓励数字水印。**用户发布须主动声明并使用平台标识功能；禁止恶意删除、篡改、伪造、隐匿标识及提供去标识工具。** 实操：不要讨论“标了会不会限流”后选择不标；去水印/洗元数据/录屏绕标识是明确高风险。

### 8.2 国内各平台【二手转述，入口以 App 当前界面为准】

| 平台 | 要求 |
|---|---|
| 抖音 | 发布 AI 内容用平台标识功能主动添加；入口转述为高级设置→发文助手自主声明→内容由 AI 生成；核验到隐式标识显示“作品含 AI 生成内容”，疑似显示谨慎甄别提示 |
| 快手 | 用户主动声明功能；明确/疑似 AI 内容显著提示；违规恶意标注按社区规则处置 |
| 微信视频号 | 非真实 AI 音视频显著标识+主动声明；平台可加显式/隐式标识，未标识或不当营销可处罚 |
| B站 | 投稿创作声明含“该视频使用人工智能合成技术”；未声明平台可加标识；禁止恶意篡改隐匿 |

关于“标 AI 就限流”：未核到国内平台官方规则写明主动勾选 AI 声明必然减少推荐；公开治理转述称隐瞒、去标识、虚假内容、低质同质化铺量才是处罚重点。推荐机制不透明，不能保证流量，但不标和去标识有明确风险。

### 8.3 YouTube Shorts【官方】

必须披露“看起来真实”的 AI 生成/改动内容（真人说做没说没做的事、改动真实事件地点、生成未发生真实场景、AI 音乐为视频主体）。上传时 Attributes 的 AI use 选 Yes。**官方明确：仅披露本身不限制受众、不影响赚钱资格。** 平台可因自有 GenAI 工具、C2PA 元数据、内部检测自动加标；持续不披露可被手动加标、移除或暂停 Partner Program。2026-05-27 官方更新称 Shorts AI 标签以覆盖层出现；非写实/动画/轻微美颜/调色/AI 脚本大纲不要求披露。判断：写实真人风短剧原则上选 Yes；纯动画/漫剧按写实程度逐条判断，不因“虚构短剧”默认不标。

### 8.4 TikTok【官方/二手转述】

鼓励标注完全 AI 生成或显著编辑内容；**要求标注含写实图片/音频/视频的 AI 生成内容**；可通过画面文字、贴纸、描述或平台 AI-generated content 开关披露；AI 特效可能自动标识；含 C2PA 的上传可能自动加不可移除标签；未授权私人/未成年人肖像即使标注也可能禁止；未标注写实 AI 内容可能被移除、限制或平台加标。

### 8.5 版权与搬运判定

平台不公开相似度阈值，“改 30% 过审/换配音就原创”是传闻。高风险搬运【经验】：转载他人短剧切片只裁剪调色变速去水印换 BGM；台词字幕叙事镜头顺序高度一致只换 AI 配音；AI 重绘他人画面但剧情台词构图照搬；批量搬同一批素材到多账号。相对安全：剧本角色画面配音音乐字体自有或授权；改编 IP 须改编权+信息网络传播权，买书/会员≠改编权；二创解说须实质新表达且素材比例必要，不自动免责。

### 8.6 短剧类目与微短剧监管

分清三件事：①普通账号发短剧按社区规则+AI 标识+版权，能发≠能进付费/广告解锁/版权中心；②平台短剧/漫剧创作者中心涉及主体认证、合同、版权信息、总集数、是否 AI、制作成本、免费/付费模式，以后台当前要求为准【不确定】；③小程序短剧/微短剧是网络视听监管：公开广电页面转述《微短剧发展管理办法》2026-09-01 起施行，单集 <20 分钟、主题明确、情节连续完整、人物突出为微短剧；三类管理——特殊题材或真人 ≥300 万/AI ≥80 万：一类备案+成片审核+发行许可证；一般题材真人 100–300 万/AI 30–80 万：二类省级以上成片审核；真人 <100 万/AI <30 万：三类平台播前审核+节目编号。申报主体/平台资质/小程序类目/支付广告规则须向播出平台与属地广电核实【不确定】，个人发几集 AI 短视频不应推断满足小程序上架条件。

### 8.7 最小合规清单（逐集）

- [ ] 剧本/IP 有改编权或为原创
- [ ] 角色脸、声音不克隆未授权真人
- [ ] TTS 代码、权重、参考音频三层许可已保存
- [ ] BGM、音效、字体授权覆盖发布平台与变现方式
- [ ] 国内平台已主动声明 AI 生成；未删水印/元数据
- [ ] YouTube/TikTok 写实 AI 已按规则披露
- [ ] 字幕真机不被 UI 遮挡，封面裁切标题完整
- [ ] 合集、集数、标题、置顶评论、更新时间一致
- [ ] 工程文件、原始素材、授权截图、生成记录已归档
- [ ] 付费/小程序/短剧中心已核主体、合同、备案/审核、节目编号

---

## 9. 成本与排产模板

### 9.1 一集工时/算力清单（60–90 秒、14–20 生成镜头）【估算，标定后替换】

| 环节 | 产出 | 算力/工时 |
|---|---|---|
| 拆集+分镜 | 拆集表 1 行、分镜表 14–20 行 | 人工约 1–2h（模板熟练后下降） |
| 首帧草稿 | 约 80 张候选 | Colab Lightning 约 10 分钟采样 |
| 首帧精修 | 约 30 张 | Colab 普通版约 10–15 分钟采样 |
| 人工筛选 | 入选 14–20 张 | 人工 20–40 分钟 |
| I2V 生成 | 24–36 次（含废片） | Kaggle 墙钟约 0.9–3.5h（随单条 3–12 分钟） |
| 补帧/超分 | 14–20 条 | 本地/Colab 闲时 |
| 配音 | 全集台词 200–280 字 | TTS+校对约 30 分钟 |
| 剪辑字幕封面 | 母版 1 条 | 人工约 1–2h |
| 发布复盘 | 合集/置顶/数据记录 | 约 15 分钟 |

### 9.2 周更排产表（标定前保守 2–3 集/周）

| 日 | Colab（生图） | Kaggle（I2V） | 人工 |
|---|---|---|---|
| Day0 | 下一集首帧草稿+精修 | — | 拆集分镜、筛选、配音 |
| Day1 | 补图/反应库/封面 | 本集 commit 跑批 | 审片、剪辑 |
| Day2 | 下下集首帧 | 补抽废镜 | 后处理、字幕、发布、复盘 |
| 周六 00:00 UTC | — | Kaggle 额度重置前用满 | 周数据复盘 |

两集错峰共用队列以 priority 区分；开 Kaggle 会话前备齐首帧与 manifest。

### 9.3 素材命名与归档规范

```
drama/
  characters/CHAR_LIN/        # 角色卡、定妆图、LoRA、验收图
  scenes/SCENE_LIVING/        # 场景卡、空镜定版
  episodes/S01E01/
    script.md  storyboard.csv  manifest.jsonl
    frames/EP01_S012_c03_seed1234.png (+ .json sidecar)
    clips/EP01_S012_v2.mp4
    audio/EP01_LIN_001.wav
    subtitles/EP01.ass
    final/剧名_S01E01_1080x1920_30fps_v1.mp4
  licenses/                   # 模型/字体/音乐/声音授权与截图
  state/progress.jsonl
```

命名含集号、镜号、候选/版本、seed；sidecar 记录提示词、模型、LoRA 权重、参数；入选素材与授权凭证永久保存，候选定期清理。

### 9.4 质量检查清单（发布前）

- [ ] 首帧 3 秒钩子静音可懂，封面缩略图可读
- [ ] 角色脸/发型/服装/场景光线跨镜一致，无串脸
- [ ] 无畸形手、多指、伪文字、水印、黑帧
- [ ] 台词与字幕一致，字幕真机不被遮挡
- [ ] 配音音色全剧一致，BGM 不盖对白，响度统一
- [ ] 集尾卡点在揭秘前一拍，合集入口与下集时间正确
- [ ] AI 标识已声明（§8.7），授权凭证已归档
- [ ] 文件名集号版本正确，未发错集

---

## 10. 不确定与需实测清单

1. T4 上 Flux schnell GGUF、Z-Image GGUF、klein 4B 真实单图时间（公开数据多来自 RTX 30/40/50 系）。
2. Wan2.2 双 T4 实际单条耗时、双进程 RAM 衰减、fp16 黑帧率、SDPA vs SageAttention、Q4 vs Q5、4 vs 6/8 步动作幅度、5B 非官方尺寸与 FLF 社区节点稳定性、RIFE+ESRGAN 耗时与闪烁。
3. PuLID-Flux 与 Flux GGUF 在 15GB 叠加稳定性；InstantID/IP-Adapter 与所选 SDXL 底模兼容性。
4. Colab 免费版实际 GPU 配额、系统内存、下载带宽（官方不公布、动态变化）。
5. 各平台 3 秒留存/完播绝对阈值、最佳发布时间/频率（无官方口径，只能用自己账号数据校准）。
6. 国内平台 AI 声明入口名称位置（随版本变）、字幕安全区像素（无统一官方表）、微短剧/短剧中心/小程序执行细则（以平台后台与属地主管部门为准）。
7. Fish Speech 等 TTS 权重许可、SDXL 社区微调底模许可、InsightFace 非商用限制——变现前逐项核对底模+LoRA+一致性组件+TTS+BGM+字体全链路。

## 主要来源

- Colab 官方 FAQ：https://research.google.com/colaboratory/faq.html
- T4 硬件（无 BF16/FP8）：https://apidly.com/blog/t4-for-ai-price-per-hour-16-gb-and-when-to-pick-another-gpu ；https://www.nvidia.cn/content/dam/en-zz/Solutions/Data-Center/tesla-t4/t4-tensor-core-datasheet.pdf
- SDXL 显存与 T4 速度：https://atmoscompute.com/solutions/image-video-gen/sdxl
- Flux 量化显存：https://localaimaster.com/blog/flux-vram-requirements-by-gpu
- Z-Image Turbo GGUF：https://wanvideogenerator.com/blog/z-image-turbo-gguf-guide
- FLUX.2 klein 4B：https://freakyjolly.com/comfyui-flux-2-klein-guide/
- Qwen-Image 量化：https://www.bigiron.cc/guides/qwen-image-self-hosted-text-to-image-the-official-method
- Kolors：https://nexgpu.net/en/models/kolors/
- 一致性方法对比：https://shotvane.com/guides/comfyui-consistent-character/ ；https://iimagined.ai/blog/face-lora-vs-instantid
- LoRA 数据集/步数：https://sanj.dev/post/lora-training-requirements-guide/
- ComfyUI API 批量：https://eastondev.com/blog/en/posts/ai/20260724-comfyui-api-batch-automation/
- Wan 官方教程：https://docs.comfy.org/tutorials/video/wan/wan-video
- Wan2.2 效率/显存：https://pixelrope.com/blog/comfyui-wan-2-2 ；GGUF 大小：https://www.genvidkit.com/blog/wan-2-2-gguf ；量化实测：https://jarvislabs.ai/blog/wan-2-2-which-model-file ；5B 低显存实测：https://www.alexanderharte.com/wan-2-2-comfyui-guide/
- LightX2V LoRA：https://huggingface.co/lightx2v/Wan2.2-Distill-Loras/blob/main/README.md
- Kaggle 额度：https://fastero.com/blog/kaggle-gpu
- 竖屏短剧指南：https://news.shorstory.com/zh/articles/what-is-a-vertical-drama-2026-guide/ ；剧本格式：https://shortdramaskills.com/guides/vertical-drama-script-format/
- Wan2.2 I2V 提示词：https://unifically.com/blogs/wan-2.2-image-to-video-prompt-guide ；手部入画实验：https://www.iron-mind.ai/blog/wan-2-2-image-to-video-hands-phones-b-roll
- Edge TTS 商用问答：https://learn.microsoft.com/en-us/answers/questions/6102333/is-microsoft-edge-tts-permitted-for-commercial-use
- AI 声音克隆法律：https://voicevox-chat.com/zh-hans/blog/ai-voice-cloning-china-law
- 字幕安全区经验：https://shortdramamap.com/guides/9-16-vertical-drama-safe-zone-pixel-specs
- AI 标识办法汇总：https://biegao.ai/ai-content-label-wechat-douyin-rules/ ；微短剧管理转述：https://gbdsj.gd.gov.cn/zxzx/hydt/content/post_4944548.html
- YouTube AI 披露官方：https://support.google.com/youtube/answer/14328491?hl=en-au ；https://support.google.com/youtube/blog/424874071
- TikTok AI 内容：https://support16-normal-useast2a.tiktokvapp.eu/en/using-tiktok/creating-videos/ai-generated-content
- 数据复盘参考：https://www.lollipop.im/blog/ai-short-drama-retention-analytics-drop-off-cohorts/ ；https://www.tiancyl.com/news/ai-manju-shuju-fupan.html
