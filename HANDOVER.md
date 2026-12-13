# HTML 创意擂台赛 &《视乐》（原万物皆表单 2.0）项目交接文档

> **交接日期**：2026-12-13  
> **目标仓库**：`phhde2006/html-arena`（本地路径：`c:\Users\smart\Desktop\反重力\html-arena`）  
> **当前活跃分支**：`feat/contestant-1-symphony`（[PR #4](https://github.com/phhde2006/html-arena/pull/4)，状态：`OPEN`，最新提交 `ad89a6b`）  
> **安全回滚基线**：`main` 分支标签 `v1.0-arena`（提交 `e56c252`）  
> **文档定位**：面向下一位接手开发者 / AI 工程师 / 项目负责人的全量工程交接手册，涵盖仓库状态、代码行号地图、核心架构、真乐器离线包机制、自动化验收命令、历史踩坑清单与上线回滚 SOP。

---

## 1. 项目总览与交接现状

### 1.1 项目演进脉络
本项目起始于一场三方 AI 子代理 **HTML 创意擂台赛**，核心命题为：**「不是这个效果怎么做，而是原来这个东西还能做出这种效果」**。第一阶段产出 1 个裁判打分总台 + 3 件完全自包含、零第三方库的单文件 HTML 作品，评委正式打分结果如下：

| 排名 | 选手与作品 | 路径 | 评委加权分 | 当前状态 |
| :---: | --- | --- | :---: | --- |
| 🥇 冠军 | 1 号《万物皆表单》 | `contestant-1/index.html` | **91.0 / 100** | **2.0 持续深度迭代中（PR #4）** |
| 🥈 亚军 | 3 号《本页正在越狱》 | `contestant-3/index.html` | **90.8 / 100** | 已定版合入 `main`（PR #3 / `v1.0-arena`） |
| 🥉 季军 | 2 号《声纹凿刻仪 1924》 | `contestant-2/index.html` | **89.8 / 100** | 已定版合入 `main`（PR #2 / `v1.0-arena`） |

第二阶段聚焦冠军 1 号作品，完成三方联合升级至 **《万物皆表单 2.0 · 原生控件交响音乐厅》**，并历经 6 轮密集演进：
1. 三方协作引入上传音频/MIDI 多原生控件联合演奏（`0b2bdd7`）；
2. 根治音频纯表单重演“蚊子音”：离线 FFT 自动扒谱 + Krumhansl 全曲锁调离散重演（`dab6eb9`）；
3. 精编并校准周杰伦《花海》副歌纯伴奏（A 大调 76 BPM）为默认示范曲（`1e8e665`、`ac8da4f`）；
4. 全面升级 **18 套真实录音室采样乐器**（9 套离线打包 + 9 套云端扩展 + 断网静默兜底）+ **曲目驱动动态乐团登台**（`8e9ba3c`、`4b9ce52`）；
5. 全部 **5 大独奏舞台**接入 18 套真实乐器自由切换与独立记忆（`1ac65aa`）；
6. **极简前端视觉与文案瘦身** + 内置交互指南弹窗（`?`/`Esc`）+ 独立使用手册 `GUIDE.md`（`ad89a6b`）；
7. 正式更名为 **《视乐》**，补齐每曲默认乐器组合快照 + **「↺ 一键默认」** 按钮、落地 **方案 A「黑胶压盘工坊」**（第 7 舞台隔离 `iframe` 联机压盘 32.4s 真实乐器母带），并按用户要求彻底移除闲置的 Flow Music 短音上传组件（本地工作区待提交推送至 PR #4）。

### 1.2 GitHub 仓库与分支全景

| 项目 | 详情 |
| --- | --- |
| 远端地址 | `https://github.com/phhde2006/html-arena`（`gh` 当前登录账号：`phhde2006`） |
| 默认主干 | `main`（停留在 `e56c252`，含裁判总台与 PR #1/#2/#3，已打 `v1.0-arena` 标签） |
| 开发分支 | `feat/contestant-1-symphony`（已与 `origin/feat/contestant-1-symphony` 同步） |
| 关联 PR | **PR #1 / #2 / #3** 已合并（MERGED）；**PR #4** 处于 **OPEN** 等待最终体验确认后合并 |
| 工作区未追踪项 | `html-arena/demos/wont-cry-compare/`（本地对比演示素材，**切勿误提交到主仓 PR**） |

> **关键仓库边界警告**：本地目录 `c:\Users\smart\Desktop\反重力\` 上层挂载了另一个无关仓库 `phhde2006/FlowProperty`。**任何 Git 操作前必须先进入 `c:\Users\smart\Desktop\反重力\html-arena`**，严禁在上层目录执行 `git add` / `git commit` / `git push`。

---

## 2. 仓库目录与代码资产地图

### 2.1 仓库文件清单（实测核对）

| 路径 | 大小 / 规模 | 职责说明 |
| --- | --- | --- |
| `html-arena/index.html` | 27,437 B / 854 行 | 赛事裁判打分总台（六维雷达图、权重计分、`localStorage` 持久化、一键复制战报） |
| `html-arena/contestant-1/index.html` | 638,360 B / 16,340 行 | **核心迭代主文件**：《视乐》（前 6 舞台严格 0 `<canvas>`，定制「声波之瞳」矢量品牌图标、18 套真乐器、首曲《Never Gonna Give You Up》原版 MIDI 精编、每曲默认乐器组合与「↺ 一键默认」、极速离线黑胶压盘混音器、第 7 舞台黑胶工坊联机桥接、窄分屏防重叠适配与 6 分页指南） |
| `html-arena/contestant-1/samples/` | 118 个实录 MP3 + 1 `manifest.json` + 2 离线 JS 桥接包 | 本地 9 套核心真乐器采样资源（详见 §3.2），含 `CREDITS.md` 开源许可归属 |
| `html-arena/contestant-2/index.html` | 170,199 B / 4,545 行 | 2 号作品《声纹凿刻仪 1924》（独立打开保持原貌；支持 `?embed=shiyue` 联机模式、第 6 槽 `✦ 视乐母盘` 置顶、30% 文案瘦身与窄分屏自适应） |
| `html-arena/contestant-3/index.html` | 149,037 B / 4,495 行 | 3 号作品《本页正在越狱》（六幕浏览器原生规则破壁剧场，已定版） |
| `html-arena/GUIDE.md` | 9,291 B / 108 行 | 面向最终用户的完整中文玩法与使用指南 |
| `html-arena/PROJECT_REPORT.md` | 22,077 B / 180+ 行 | 遵循 6 节规范的项目中文工程汇报文档（交付前必同步） |
| `html-arena/HANDOVER.md` | 本文档 | 研发与运维项目交接文档 |
| `html-arena/README.md` | 1,906 B / 27 行 | 仓库首页概览 |
| `html-arena/demos/wont-cry-compare/` | 未追踪本地目录 | 对比测试用素材（`real_samples_pack.js`、`wont_cry_bb_76bpm.mid`、`wont_cry_stems_pack.js`），勿入库 |

### 2.2 核心主文件 `contestant-1/index.html` 精准行号地图（共 16,340 行）

由于遵循单文件免构建零打包交付，`contestant-1/index.html` 内部按严格模块分区组织，接手后可直接按以下行号定位修改：

| 行号区间 | 区块名称 | 核心内容与修改关注点 |
| --- | --- | --- |
| `L8 – L2815` | `<style>` 全局视觉与主题层 | `:root` 暖纸白美学变量（`--accent-green` / `--accent-violet` / `--accent-warm` / `--accent-gold` / `--accent-soft`）、交响厅布局、`.solo-inst-bar`、`.guide-modal`、`body.raw-mode` 纯素颜覆写、`body.engine-vinyl` 隔离舞台、`max-height: 760px` 紧凑适配 |
| `L2817 – L3372` | `<body>` DOM 舞台层 | 7 舞台顶栏导航、首屏表单交响厅（活体原生控件）、5 大独奏舞台 + 第 7 舞台黑胶容器、底栏共享独奏乐器选单 `#solo-inst-bar`（`L3075`）、内置 6 分页指南弹窗 `#guide-backdrop`（`L3151`） |
| `L3373 – L3374` | 离线采样桥接脚本 | `<script src="./samples/piano-bank.js">` 与 `<script src="./samples/ensemble-bank.js">`，挂载至 `window.__SYMPHONY_LOCAL_BANKS__` |
| `L3376 – L9299` | **内联模块 1：`SymphonyAudioEngine`** | 18 套乐器注册表 `INSTRUMENT_CATALOG`、GM 0–127 映射与动态乐团识别、离线 FFT/Krumhansl 锁调扒谱、卷积厅堂混响、纯内存 32.4s 离线黑胶压盘渲染 `renderVinylMasterPCM()` 与独奏 API |
| `L9301 – L11889` | **内联模块 2：`SymphonyDirectorPack`** | 4 首内置专属乐团编制示范曲（`Never Gonna Give You Up` / `卡农` / `爵士` / `折纸`）、全局拖放幕、实况导演字幕编排 |
| `L11891 – L16483` | **内联模块 3：总装与七大舞台引擎** | `AudioEngine` 独奏真乐器/1.0 原味路由桥（`L12037`）、`OrchestraEngine` 交响厅总控（`L12391`）、5 大独奏舞台引擎、`VinylWorkshopEngine` 黑胶工坊桥接（`L15744`）、DOM 探针与全局快捷键 |

### 2.3 仓库外配套开发与自动化验收资产
位于当前会话 Artifact 临时区（供复用验收脚本与独立音频内核参考，**不入 Git 主仓**）：
- 路径前缀：`C:\Users\smart\.gemini\antigravity\brain\c2b33a88-7cda-4e41-8e35-6768836cb282\scratch\`
- **独立模块草稿（与 `index.html` 内联模块 1/2 保持同步参考）**：
  - `symphony_collab/audio_dsp_engine.js`（229 KB）
  - `symphony_collab/scores_and_director.js`（89 KB）
- **7 套自动化无头 Chrome CDP 验收脚本**：
  - `verify_arena.js`：全仓库 4 页面语法 / 零外链 / DOM ID / `file://` 零异常体检（`TC-01`–`TC-06`）
  - `verify_symphony_v2.js`：交响厅 2.0 播放 / 静音 / 上传 WAV & MIDI 基础回归（`TC-07`–`TC-08`）
  - `verify_v21_resynth.js`：离线扒谱锁调重演压测与防蚊子音验证（`TC-09`）
  - `verify_piano_v23.js`：大三角钢琴离线 22 点解码 + Flow 切静音校音精度回归（`TC-10`）
  - `verify_ensemble_v24.js`：18 套真乐器双态（断网+联网）+ 动态乐团配器/休止/复原（`TC-11`）
  - `verify_solo_instruments_v25.js`：5 大独奏舞台真乐器独立记忆 + 真套鼓（`TC-12`）
  - `verify_ui_guide_v26.js`：极简前端布局防溢出 + 指南 6 分页 `?`/`Esc` 快捷键验收（`TC-13`）
  - `verify_default_btn_v27.js`：每曲默认乐器组合快照 + 独立「↺ 一键默认」按钮与逐声部闸门锁验收（`TC-14`）
  - `verify_shiyue_vinyl_v28.js`：《视乐》品牌 + 方案 A 黑胶压盘工坊（0.2s 离线真乐器压盘 + 零 Flow 组件残留校验 + 双分辨率零溢出）闭环验收（`TC-15`）

---

## 3. 核心架构与关键技术决策

### 3.1 不可突破的产品红线（硬约束）
接手后任何迭代必须 100% 坚守以下 5 条红线：
1. **严格零 `<canvas>` / 零 WebGL**：`document.querySelectorAll('canvas').length === 0`，所有视觉表现必须由原生 HTML 表单/文档控件驱动。
2. **双击 `file://` 离线即用**：禁止引入强依赖外网或必须走 HTTP 服务才不报 CORS 的硬依赖；联网仅用于按需扩展 9 套云端真乐器且断网零报错静默回退。
3. **三大标志性彩蛋完好**：纯素颜透视（`X`）、3D 浮雕沙盘（`V`）、活体 DOM 探针（鼠标悬停实时展示真实 HTML 标签源码）必须同步兼容一切新增控件与弹层。
4. **七大舞台完整且无串台**：交响厅 + 5 大独奏舞台 + 第 7 舞台隔离黑胶压盘工坊全部可用，5 大独奏各自独立记忆所选真乐器。
5. **双主流桌面分辨率零溢出**：`1440×900` 与 `1280×720` 下整页 `scrollWidth === innerWidth`、`scrollHeight === innerHeight`、左侧声部列表与三层节拍脉搏零裁边。

### 3.2 18 套真实乐器架构与离线桥接包机制

#### （1）本地 9 套离线核心真乐器（物理 118 个 MP3 / 逻辑 126 采样位）
由于浏览器在 `file://` 协议下禁止 `fetch('./samples/xxx.mp3')`（CORS 限制），项目采用**「原始 MP3 归档 + Base64 JS 桥接脚本」双轨设计**：
- `samples/piano/`（22 个 MP3 + `manifest.json`，1,438 KB）→ 封装为 `samples/piano-bank.js`（1,961 KB），注入 `window.__SYMPHONY_LOCAL_BANKS__.salamander_piano`（Salamander Yamaha C5，CC-BY 3.0）。
- 其余 8 套核心乐器（共 96 个 MP3，其中 `guitar_steel` 14、`epiano` 17、`strings` 14、`violin` 12、`cello` 12、`bass_finger` 11、`drums` 16 物理文件分别映射 `drums_acoustic` 12 件 + `drums_jazz` 12 件含真实 Hi-Hat 闭镲止音）→ 封装为 `samples/ensemble-bank.js`（2,847 KB），注入 `window.__SYMPHONY_LOCAL_BANKS__[id]`（FluidR3_GM MIT + Tone.js MIT + Dirt-Samples）。

#### （2）完整 18 套乐器注册表（`INSTRUMENT_CATALOG`）

| 乐器 ID | 名称 | 来源 | 离线/断网兜底 (`fallbackId`) | 家族 |
| --- | --- | --- | --- | --- |
| `piano` | 大三角钢琴 (Salamander) | 本地离线 (`piano-bank.js`) | — | `keys` |
| `guitar_steel` | 原声钢弦木吉他 | 本地离线 (`ensemble-bank.js`) | `piano` | `plucked` |
| `epiano` | Rhodes 温暖电钢 | 本地离线 (`ensemble-bank.js`) | `piano` | `keys` |
| `strings` | 管弦乐弦乐群 | 本地离线 (`ensemble-bank.js`) | `piano` | `bowed` |
| `violin` | 独奏小提琴 | 本地离线 (`ensemble-bank.js`) | `strings` | `bowed` |
| `cello` | 独奏大提琴 | 本地离线 (`ensemble-bank.js`) | `bass_finger` | `bowed` |
| `bass_finger` | 指弹电贝斯 | 本地离线 (`ensemble-bank.js`) | `cello` | `bass` |
| `drums_acoustic` | 真实录音室架子鼓 | 本地离线 (`ensemble-bank.js`) | — | `drums` |
| `drums_jazz` | Gretsch 爵士真刷鼓 | 本地离线 (`ensemble-bank.js`) | `drums_acoustic` | `drums` |
| `guitar_nylon` | 尼龙古典吉他 | 云端 FluidR3_GM | `guitar_steel` | `plucked` |
| `guitar_clean` | 清音电吉他 | 云端 FluidR3_GM | `guitar_steel` | `plucked` |
| `bass_acoustic` | 爵士原声贝斯 | 云端 FluidR3_GM | `bass_finger` | `bass` |
| `sax` | 中音萨克斯 | 云端 FluidR3_GM | `violin` | `wind` |
| `flute` | 西洋长笛 | 云端 FluidR3_GM | `violin` | `wind` |
| `koto` | 东方古筝 / 筝琴 | 云端 FluidR3_GM | `guitar_steel` | `plucked` |
| `harp` | 交响竖琴 | 云端 FluidR3_GM | `piano` | `plucked` |
| `celesta` | 钢片琴 / 水晶八音盒 | 云端 FluidR3_GM | `piano` | `keys` |
| `brass` | 交响小号 / 铜管 | 云端 FluidR3_GM | `strings` | `wind` |
| `synth` | 旧版原生合成器 (对比) | 本地实时合成 | — | `synth` |

### 3.3 曲目驱动动态合奏团与 5 大独奏默认分配
- **动态合奏团**：
  - 上传 **MIDI**：`parseMidiBuffer()` 读取各轨 GM Program (0–127) 与轨名，通过 `gmProgramToInstrumentId()` 与 `inferMidiEnsemble()` 精准决定 4 声部登台乐器，原曲无该声部时自动收起对应 `<details>` 并挂「休止」徽标。
  - 上传 **音频**：`transcribeAudioBufferToScore()` 通过 Radix-2 FFT + Krumhansl 调性评分锁定全曲主调并生成干净离散音符，再用 `inferAudioEnsemble()` 根据鼓点/高音/持续度推演贴合乐队。
  - **一键复原**：每首内置曲与上传曲目在加载时都会深拷贝固化权威默认乐器组合快照；手动改换任意声部乐器或改动声部开关/静音后，顶部编制胶囊旁的独立按钮 **`↺ 一键默认`**（`#orch-btn-default-inst`）会自动琥珀色高亮，点击即可一键完整恢复 4 声部默认乐器与默认开关/休止状态。
- **五大独奏默认真实乐器**（均位于底栏 `#solo-inst-bar`，交响模式下自动隐藏）：
  - `range`（滑块磁流）：`guitar_steel`
  - `radio`（单选示波）：`piano`
  - `checkbox`（复选光影）：`epiano`
  - `meter`（仪表浮雕）：`strings`
  - `details`（折叠虹膜）：`violin`（切为鼓组时 A–K 自动切 8 键套鼓提示，连锁快门触发 12 层立体声真鼓滚奏）

### 3.4 已明确否决的方案（严禁复原）
1. **60fps 连续长鸣滑音振荡器**（实测导致上传带人声歌曲时产生刺耳“蚊子音”）。
2. **单音 Flow Music 上传炼音槽**（已按用户要求彻底移除：18 套真实多点采样乐器库已充分覆盖音色需求，无需保留单音 Flow 上传组件及黑胶回流 Flow 入口）。
3. **固定写死默认乐团编制**（必须由上传曲目动态决定登台乐器并休止缺席声部）。
4. **堆砌常驻文案与重复组件**：包括同屏重复展示 3 遍乐器名、4 象限常驻教学贴纸、底栏重复第二个「开始合奏」按钮、以及左下角厚重突兀的黑色播报大卡。

---

## 4. 本地开发与自动化回归验收指南

### 4.1 本地运行
- **零环境依赖**：直接用 Chrome / Edge 双击打开 `html-arena/contestant-1/index.html`（或 `html-arena/index.html`）。
- **离线采样扩充说明**：如需把某套云端真乐器改为本地离线打包，将其 MP3 放入 `contestant-1/samples/<id>/`，再以 Base64 键值写入 `samples/ensemble-bank.js` 的 `window.__SYMPHONY_LOCAL_BANKS__["<id>"]`（结构 `{ id, name, kind, mime: "audio/mpeg", samples: { "<midi>": "<base64>" } }`），并将 `INSTRUMENT_CATALOG[id].local` 改为 `true`、配置 `localBankKey`。
- **代码双处同步建议**：修改 `contestant-1/index.html` 内联模块 1（`SymphonyAudioEngine`）时，建议同步更新 `scratch/symphony_collab/audio_dsp_engine.js` 以便单独在 Node 下跑 DSP 单测。

### 4.2 必跑回归验收命令（Windows PowerShell 5.1）
每次改动 `contestant-1/index.html` 后，交付前务必依次运行以下三套核心真机无头 Chrome 回归脚本（全部退出码为 0 且 0 console error 才算通过）：

```powershell
# 1. 交响厅 18 套真乐器（断网+联网）+ 动态配器/休止/复原全回归 (TC-11)
node "C:\Users\smart\.gemini\antigravity\brain\c2b33a88-7cda-4e41-8e35-6768836cb282\scratch\verify_ensemble_v24.js"

# 2. 五大独奏舞台真乐器切换 + 独立记忆 + 真套鼓 + Flow 校音全回归 (TC-12)
node "C:\Users\smart\.gemini\antigravity\brain\c2b33a88-7cda-4e41-8e35-6768836cb282\scratch\verify_solo_instruments_v25.js"

# 3. 极简前端布局零溢出 + 指南 5 分页 + ?/Esc 快捷键全回归 (TC-13)
node "C:\Users\smart\.gemini\antigravity\brain\c2b33a88-7cda-4e41-8e35-6768836cb282\scratch\verify_ui_guide_v26.js"
```

如需做全仓 4 页面静态与零外链大体检，另运行：
```powershell
node "C:\Users\smart\.gemini\antigravity\brain\c2b33a88-7cda-4e41-8e35-6768836cb282\scratch\verify_arena.js"
```

---

## 5. 历史踩坑与避雷清单（接手必读）

| # | 坑点现象 | 根因与正确做法 |
| :---: | --- | --- |
| 1 | **误操作到无关仓库** | 上层目录 `c:\Users\smart\Desktop\反重力` 挂载了 `phhde2006/FlowProperty`；**一切 git 命令前必先 `Set-Location "c:\Users\smart\Desktop\反重力\html-arena"`**。 |
| 2 | **误提交 7.5MB 未追踪素材** | 仓库根目录存在未追踪的 `demos/wont-cry-compare/`，**严禁 `git add .` 或 `git add -A`**，必须精确指定提交文件。 |
| 3 | **新增 CSS 变量隐形/失色** | `contestant-1/index.html` 的 `:root` 实际变量名为 `--accent-green`、`--accent-violet`、`--accent-warm`、`--accent-gold`、`--accent-soft`（**不是** `--emerald` 或 `--violet`），写错会导致指示点透明不可见。 |
| 4 | **精简 DOM 破坏回归断言** | 左侧声部折叠闸门内保留 `#stem-name-*` 元素，用 CSS `.stem-gate[open] .stem-inst-mini { display: none; }` 实现“展开隐去防重复、折叠显露便识别”，切勿直接删 DOM 节点。 |
| 5 | **离线压盘勿用 `OfflineAudioContext` 排程百音符** | 410 音符经 `OfflineAudioContext` 建 1,600+ 节点耗时 18.5s；必须使用纯内存 `Float32Array` 混音器 `renderVinylMasterPCM()`（~0.2s），且采样步进必须乘以 `ab.sampleRate / sampleRate`（如 48kHz→44.1kHz）防止整体偏音。 |
| 6 | **下拉框抢占键盘快捷键** | 选完 `#solo-inst-select` 或声部乐器 `<select>` 后必须显式调用 `.blur()`，否则后续按 `Space` / `A–K` 会被原生下拉控件截获。 |
| 7 | **`1280×720` 下节拍脉搏裁底** | 左侧底部的 `.orch-pulse-card`（三层嵌套 `<details>`）在 `720px` 高屏极易被裁边，当前经视觉复审已调定为 `74px`（`max-height: 760px` 下 `68px`）且 `.orch-narrative` 设为 `flex: 0 1 auto; margin-top: auto; max-height: 94px;`，调整左侧高度时务必双分辨率截图复查。 |
| 8 | **PowerShell 5.1 命令语法坑** | 本机为 Windows PowerShell 5.1：不支持 `&&`/`||`（须用 `;`）；单行 `node -e` 会吞掉双引号转义 `\"`，执行临时 Node 检查请统一用 `@' ... '@ | node` 或独立 `.js` 脚本。 |
| 9 | **`<details>` 异步 `toggle` 竞态** | 程序设置 `details.open` 会异步触发 `toggle` 事件，编写状态同步逻辑时需做好重入保护，防止休止声部状态被异步事件覆写。 |

---

## 6. Git 交付、合并上线与一键回滚 SOP

### 6.1 向 PR #4 追加提交
```powershell
Set-Location "c:\Users\smart\Desktop\反重力\html-arena"
git status -sb
# 仅精确暂存变更文件（切勿加入 demos/）
git add contestant-1/index.html GUIDE.md PROJECT_REPORT.md HANDOVER.md
git commit -m "docs: 补充项目交接文档 HANDOVER.md 并同步汇报记录"
git push origin feat/contestant-1-symphony
```

### 6.2 用户确认满意后：合并 PR #4 至 `main` 并打 2.0 标签
> **注意**：未获得用户明确批准前，请勿擅自执行合并。
```powershell
Set-Location "c:\Users\smart\Desktop\反重力\html-arena"
gh pr merge 4 --merge
git checkout main
git pull origin main
git tag -a v2.0-symphony -m "万物皆表单 2.0：18套真乐器、动态合奏团、五大独奏真乐器与极简界面"
git push origin v2.0-symphony
```

### 6.3 任何时候安全回滚至 1.0 擂台赛冠军基线
```powershell
Set-Location "c:\Users\smart\Desktop\反重力\html-arena"
# 方式 A：切出只读/新分支查看或基于 1.0 重建
git checkout -b hotfix/from-v1 v1.0-arena

# 方式 B：将 main 软重置/回退到 v1.0-arena（推荐 revert 保留审计历史）
git checkout main
git log --oneline v1.0-arena..HEAD
```

---

## 7. 后续待办清单（Next Steps）

| 优先级 | 任务项 | 说明 |
| :---: | --- | --- |
| **P0** | 等待用户实机体验当前 PR #4 (`ad89a6b`) | 重点收集用户对：极简排版观感、五大独奏真乐器听感、内置 5 分页指南清晰度的反馈 |
| **P0** | 决策是否推送 `HANDOVER.md` 并合并 PR #4 | 按用户指令执行推送，并在满意后合并至 `main` + 打 `v2.0-symphony` 标签 |
| **P1** | 细节体验微调（按反馈触发） | 如有需要：微调各乐器音量平衡/混响湿干比、增补热门曲目示范谱、或优化更窄视口/移动端触控体验 |
| **P2** | 可选能力扩展（规划项） | 1）一键导出当前合奏演出为 `.wav` 录音；2）扩展更多本地离线民族乐器包（如古筝离线内置化）；3）支持保存/分享自定义编排方案（URL Hash 或 JSON） |

---

## 8. 配套文档快速索引

- 面向玩家的使用手册：[GUIDE.md](./GUIDE.md)
- 工程汇报（架构图 / 调用链 / `TC-01`–`TC-13` 完整测试记录 / 修改历史）：[PROJECT_REPORT.md](./PROJECT_REPORT.md)
- 开源采样包许可归属说明：[contestant-1/samples/CREDITS.md](./contestant-1/samples/CREDITS.md)
- 仓库总览：[README.md](./README.md)
