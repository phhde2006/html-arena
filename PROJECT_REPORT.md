# HTML 创意擂台赛（`html-arena`）项目汇报文档

> **比赛命题**：“不是这个效果怎么做，而是原来这个东西还能做出这种效果。”  
> **交付形式**：1 份裁判打分总台 + 3 份完全独立、零外链、零第三方库、双击即运行的单文件 HTML 参赛作品。

---

## 1. 项目架构图

```mermaid
flowchart TD
    Judge["裁判（用户浏览器）"] --> Hub["html-arena/index.html<br/>裁判打分总台与雷达榜"]
    Hub -->|"独立新标签满血打开"| C1["contestant-1/index.html<br/>1号选手：视乐（原万物皆表单 2.0）<br/>（前6舞台零 Canvas + 第7舞台黑胶工坊）"]
    Hub -->|"独立新标签满血打开"| C2["contestant-2/index.html<br/>2号选手：声纹凿刻仪 1924<br/>（零素材物理沟槽声学仿真台）"]
    Hub -->|"独立新标签满血打开"| C3["contestant-3/index.html<br/>3号选手：本页正在越狱<br/>（六幕破壁元网页机关剧场）"]

    subgraph Engine1["1号《视乐》交响 × 黑胶联机架构（主文档零 Canvas）"]
        E1O["首屏 表单交响厅 orchestra<br/>322 活体原生控件 · 动态乐团登台 · 一键默认"]
        E1DSP["2号协力：SymphonyAudioEngine<br/>18套真乐器多点采样 / 曲目智能配器 / 厅堂混响 / 32.4s离线黑胶混音"]
        E1BANK["本地真采样包：samples/<br/>9套核心真乐器126采样 + 双离线桥接包（另9套云端扩展）"]
        E1DIR["3号协力：SymphonyDirectorPack<br/>4首专属乐团编制演示曲 / 全局拖放幕 / 实况导演"]
        E1A["升级 5 大独奏舞台（1,326 控件）<br/>独立 18 套真乐器选单 / 一键试听 / 纯素颜 X / 3D 浮雕 V"]
        E1V["第 7 舞台：隔离 iframe 黑胶压盘工坊<br/>Transferable postMessage 一键压盘 & 静音同步"]
        E1BANK --> E1DSP
        E1DSP --> E1O
        E1DSP --> E1A
        E1DSP --> E1V
        E1DIR --> E1O
        E1O --> E1A
        E1O --> E1V
    end

    subgraph Engine2["2号选手核心引擎（零外链素材）"]
        E2A["18 圈螺旋物理沟槽内存场<br/>142 万微米采样 + 划痕 + 热翘曲 + 积灰"]
        E2B["40× 暗场显微目镜 + 激光侧视剖面"]
        E2C["三种拾音物理建模 + 红宝石刻录 + WAV 导出"]
        E2A --> E2B
        E2A --> E2C
    end

    subgraph Engine3["3号选手核心引擎（破壁元叙事）"]
        E3A["6 大浏览器原生规则机关<br/>selection / clipboard / resize / style / contextmenu / visibility"]
        E3B["七幕状态机 mount/unmount 管理"]
        E3C["终章真实 DOM 2D 物理碰撞沙盒"]
        E3B --> E3A
        E3B --> E3C
    end

    C1 --> Engine1
    C2 --> Engine2
    C3 --> Engine3
    Hub --> Storage["localStorage 本地评分持久化<br/>+ SVG 六维雷达图 + 文本一键导出"]
```

---

## 2. 文件职责说明

| 目录 / 文件路径 | 大小 / 行数 | 核心职责 |
| --- | --- | --- |
| `html-arena/index.html` | 27,437 B / 854 行 | **赛事裁判打分总台**：展示三强参赛卡片与必玩指引、支持独立新标签满血启动作品、内置 6 维度加权打分器、实时排行榜、纯原生 SVG 六维雷达图、本地 `localStorage` 持久化与评委报告一键复制。 |
| `html-arena/contestant-1/index.html` | 638,360 B / 16,340 行 | **1号选手《视乐》（原《万物皆表单 2.0》）**（前 6 舞台严格 0 `<canvas>` + 第 7 舞台黑胶压盘工坊）：定制「声波之瞳」矢量品牌图标，首屏「表单交响厅」（322 个活体原生控件）内置 4 首示范曲（含原版 MIDI 精编《Never Gonna Give You Up》）、18 套真实录音室乐器库、每曲专属默认乐器组合快照 + **「↺ 一键默认」**按钮、**「● 压制黑胶」**百倍提速纯内存 32.4s 离线母带渲染器与动态乐团登台；5 大独奏舞台全部独立支持 18 套真实乐器选单与试听；第 7 舞台通过隔离 `iframe` + 零拷贝 `postMessage` 与 2 号《声纹凿刻仪》联机；顶栏内置 6 分页交互式「使用指南」弹层（`?` / `Esc`）并支持窄分屏防重叠适配。 |
| `html-arena/GUIDE.md` | 使用与玩法手册 | **面向用户的《视乐》完整中文玩法与使用指南**：涵盖 7 大舞台、18 套真实乐器、「↺ 一键默认」、黑胶压盘工坊及快捷键速查表。 |
| `html-arena/HANDOVER.md` | 研发与运维交接文档 | **全量项目交接文档**：汇总仓库边界、PR 与回滚基线、核心主文件精确行号地图、18 套真实乐器注册表与双层离线桥接包机制、黑胶联机协议、回归测试命令、历史踩坑避雷清单、合并/回滚 SOP 及后续待办清单。 |
| `html-arena/contestant-1/samples/` | 118 个实录 MP3 (~3.4 MB) + 双离线桥接包 | **全套本地离线真实乐器采样包**：收录 **9 套核心真实录音室乐器**（Salamander 大三角钢琴、原声钢弦木吉他、Rhodes 温暖电钢、管弦乐弦乐群、独奏小提琴、独奏大提琴、指弹电贝斯、真实录音室架子鼓、Gretsch 爵士真刷鼓），配 `piano-bank.js` 与 `ensemble-bank.js` 实现浏览器双击 `file://` 完全断网毫秒级解码，另在 `CREDITS.md` 完整记录 CC-BY / MIT 开源许可归属。 |
| `html-arena/contestant-2/index.html` | 170,199 B / 4,545 行 | **2号选手《声纹凿刻仪 · PHONO-LATHE 1924》**：纯内存实时构建 18 圈连续螺旋物理沟槽、划痕脉冲、极坐标热翘曲与针尖积灰场，搭配 40× 暗场显微目镜、搓盘/划痕/烤弯/落尘工具、1924 号角/1972 动磁/1989 激光干涉三唱头、逆向密文盘与文字笔画直刻 `.wav` 导出；支持 `?embed=shiyue` 嵌入式联机协议、专属第 6 槽位 `✦ 视乐母盘`（窄屏置顶）、精简仪表盘文案与窄分屏自适应排版。 |
| `html-arena/contestant-3/index.html` | 144,543 B / 4,495 行 | **3号选手《本页正在越狱》**：开场伪装为静态交付验收单并 2 秒内触发按钮叛变，串联文字选中显影、剪贴板跨墙走私、真实窗口缩放挤压、活体 `<style>` 手术台、光标拷锁与右键蒸发秩序官、切屏量子偷渡以及终章真实 DOM 物理拆解沙盒。 |
| `html-arena/PROJECT_REPORT.md` | 本文档 | **项目中文汇报文档**：记录架构、文件职责、调用链、实机验收测试结果、运行日志排查说明及变更历史。 |

---

## 3. 核心功能调用链

### 3.1 裁判总台打分与导出调用链
```text
用户打开 html-arena/index.html
  -> init() 从 localStorage("html_arena_judge_v1") 恢复或初始化 6 维评分状态
  -> renderDimensions() 挂载 18 组评分滑块并绑定 input 事件
  -> 拖动滑块 -> 更新 state.scores[dim][cid] -> saveState() 持久化
  -> updateSummary() -> calcTotal() 按权重（25/15/20/15/15/10）折算百分制
  -> 重排冠亚季军榜单 rankList + renderRadar() 重绘 SVG 六维叠加多边形
  -> 点击「一键复制评分结果」 -> buildExportText() -> navigator.clipboard.writeText()（失败降级 textarea copy）
```

### 3.2 1号选手 2.0（曲目驱动动态乐团登台 · 18 套真实乐器合奏）核心调用链
```text
用户上传本地 MIDI / 音频（MP3/WAV/OGG/M4A/FLAC） 或 选播 4 首专属编制内置曲目
  -> 识别原曲真实乐团编制：
     - MIDI：parseMidiBuffer() 提取各轨 GM Program (0~127) 与轨名 -> inferMidiEnsemble() 精准确定登台乐器与缺席休止声部
     - 音频：transcribeAudioBufferToScore() 离线锁调扒谱 + 提取鼓点/高音/持续度特征 -> inferAudioEnsemble() 推演最贴合真乐队
  -> applyEnsemble() 把原曲真乐器动态搬上合奏团舞台：
     - 更新顶栏「本曲编制」胶囊、左侧 4 声部闸门铭牌与右侧 4 象限 <legend> 标题
     - 缺席声部（如纯钢琴/弦乐曲无鼓轨）自动合上 <details> 并挂「休止」徽标（用户随时可点开加演）
  -> ensureInstrumentLoaded() 按需惰性解码当前登台乐器（本地双桥接包 0 外网秒解 -> 云端 FluidR3_GM CDN 按需拉取 -> 同家族本地真乐器断网兜底）
  -> 实时发声：_playMelodicSampleNote()（分拨弦/弓弦/管乐/贝斯专属物理包络 + 厅堂卷积混响）+ _playRealDrumNote()（12 件真实鼓 + Hi-Hat 真实闭镲止音）
  -> 4 声部均配备原生 <select> 自由切换全部 18 套真实乐器，改配或静音后点「↺ 一键默认」完整还原该曲默认乐器组合与开关态；点「● 压制黑胶」经 renderVinylMasterPCM() 纯内存极速渲染 32.4s 真实乐器母带并 Transferable postMessage 刻入第 7 舞台 18 圈黑胶
  -> 5 大独奏舞台（range / radio / checkbox / meter / details）均在舞台底部挂载独立原生乐器选单 #solo-inst-select + 一键试听：
     - 每个舞台独立记忆所选乐器，经 AudioEngine 桥接至共享 SymphonyAudioEngine.playSoloNote() 与 _fitMidiForSoloInstrument() 自动音域贴合
     - 切换为鼓组（drums_acoustic / drums_jazz）时，A-K 琴键与多米诺开合自动映射 12 件真实录音室套鼓；切换为 1.0 原味时完整保留经典物理/DFT 波表合成
```

### 3.3 2号选手（物理黑胶沟槽仿真）核心调用链
```text
选择母盘 / 装入空白蜡盘 -> 数学合成写入 142 万点螺旋沟槽 Float32Array 位移场
  -> 落针交互解锁 Web Audio AudioContext -> 音频回调按实时角速度与极坐标热翘曲重采样沟槽微分
  -> 划痕/烤弯/落尘工具直接改写物理损伤场 -> 决定机械唱针跳针或激光唱头无接触跨跃
  -> 渲染管线同步绘制主转盘丝光反射 + 40× 暗场显微沟槽 + 侧视激光测高剖面
  -> 空白盘直刻模式将琴键/手绘/汉字笔画扫描写入沟槽场 -> 点击导出 WAV 封装 PCM 16-bit 触发下载
```

### 3.4 3号选手（六幕破壁元剧场）核心调用链
```text
页面加载 -> 挂载第 1 幕伪装验收单 -> 2 秒定时触发按钮退格叛变 + Favicon 眨眼追踪
  -> 七幕场景控制器统一执行 prev.unmount() 释放事件监听 -> next.mount() 绑定当前幕浏览器原生钩子
  -> 依次响应 selectionchange -> copy/paste -> window.resize -> 实时 <style> 注入 -> contextmenu -> visibilitychange
  -> 终章启动 2D 刚体物理引擎，将页面真实 HTML 卡片转为可拖拽抛掷、碰撞触发五声音阶的实体积木
```

---

## 4. 测试用例

本次验收在本地 Node.js 与真实无头 Chrome（CDP 协议、`file://` 离线打开、`1440×900` 桌面视口）下完成全量静态与动态实机检验。

### 执行命令
```powershell
node "C:\Users\smart\.gemini\antigravity\brain\c2b33a88-7cda-4e41-8e35-6768836cb282\scratch\verify_arena.js"
node "C:\Users\smart\.gemini\antigravity\brain\c2b33a88-7cda-4e41-8e35-6768836cb282\scratch\verify_piano_v23.js"
node "C:\Users\smart\.gemini\antigravity\brain\c2b33a88-7cda-4e41-8e35-6768836cb282\scratch\verify_ensemble_v24.js"
node "C:\Users\smart\.gemini\antigravity\brain\c2b33a88-7cda-4e41-8e35-6768836cb282\scratch\verify_solo_instruments_v25.js"
node "C:\Users\smart\.gemini\antigravity\brain\c2b33a88-7cda-4e41-8e35-6768836cb282\scratch\verify_ui_guide_v26.js"
node "C:\Users\smart\.gemini\antigravity\brain\c2b33a88-7cda-4e41-8e35-6768836cb282\scratch\verify_default_btn_v27.js"
node "C:\Users\smart\.gemini\antigravity\brain\c2b33a88-7cda-4e41-8e35-6768836cb282\scratch\verify_shiyue_vinyl_v28.js"
```

### 实测验收结果

| 测试用例编号 | 测试目标与验证内容 | 实测结果 | 状态 |
| --- | --- | --- | --- |
| `TC-01` | 全部 4 个 HTML 内联 `<script>` 通过 `vm.Script` / `node --check` 语法校验 | 0 处语法报错 | 通过 |
| `TC-02` | 零外部依赖合规检查（无 `http(s)://` 外链 `src`/`href` 与 CSS `@import`） | 4 个页面外链数均为 `0` | 通过 |
| `TC-03` | 静态 DOM ID 引用完整性校验（`getElementById` 对照 HTML `id` 定义） | 4 个页面缺失数均为 `0` | 通过 |
| `TC-04` | 1号选手零 Canvas 硬约束运行时验证（活体 DOM `canvas` 数与控件总数） | `canvasCountLive = 0`，原生控件 `1,326` 个，标题实时跳动 `▃▂▅▆▃▄ 万物皆表单` | 通过 |
| `TC-05` | `file://` 协议真机无头 Chrome 渲染零异常校验（`Runtime.exceptionThrown` + `console.error`） | 4 个页面未捕获异常 `0`、控制台错误 `0` | 通过 |
| `TC-06` | `1440×900` 桌面视口布局与溢流校验及人工视觉截图复审 | 3 份参赛作品均精准 `1440×900` 零横纵溢出；裁判总台无横向溢出（`1425/1425`），视觉排布清晰 | 通过 |
| `TC-07` | 1号 2.0 端到端真机验收：内置曲目播放 + `<details>` 声部静音 + `X` 纯素颜 + `V` 3D 浮雕 | 314+ 活体原生控件、`canvasCountLive = 0`、标题实时跳动、25/28 `<meter>` 活跃、`bass` 闸门闭合生效、0 异常 | 通过 |
| `TC-08` | 1号 2.0 真实文件上传验收：通过 CDP 喂入合成 `.wav` 音频（并拉满 100% 纯表单重演）与标准 `.mid` MIDI 文件 | WAV 自动解码播放且进度推进、纯表单重演无异常；MIDI 自动解析演奏；`1280×720` 与 `1440×900` 均零溢出、0 控制台报错 | 通过 |
| `TC-09` | 1号 2.0 蚊子音根治压测：15s/156 BPM 快节奏强颤音人声混音 + 3 分钟长曲离线扒谱 + 真机 CDP 100% 纯表单重演实测 | 15s 混音耗时 `21.85ms`（3 分钟长曲 `142.83ms`），100% 落在合法 7 音调性音阶、0 跑调、0 二度撞音、最小主音间隔 `>= 0.16s`；真机界面显示 `锁调 E小调`、26/28 `<meter>` 活跃、0 报错 | 通过 |
| `TC-10` | 1号 2.0 真实三角钢琴采样与 Flow 炼音离线验收：CDP 强制断网（`offline: true`）+ `file://` 打开 + `1280×720` / `1440×900` + 音色 A/B 切换 + Flow WAV 导入 | 22/22 个 48kHz 立体声大三角钢琴采样离线 `126ms` 全解码就绪；活体控件 `322`、`canvasCount = 0`；导入带 150ms 静音头 + E4(+12c) WAV 测得 `E4 (331.9Hz) · 校音 -12c · 切除 150ms`（0 误差）；常规/纯素颜/3D 均 0 溢出、0 报错 | 通过 |
| `TC-11` | 1号 2.0 全乐团 18 套真实乐器与动态登台双态验收（彻底断网 `offline: true` + 联网拉取云端古筝/萨克斯 + 上传无鼓弦乐三重奏/国风 MIDI + 手动改配与一键复原） | 9 套本地真乐器（126 采样）断网 `354ms` 全解码；联网拉取云端古筝（10 点）与萨克斯（9 点）`1.59s` 就绪；上传弦乐三重奏 MIDI 自动切换「维也纳室内弦乐重奏」且鼓组合上显示「休止」；活体控件 `326`、`canvasCount = 0`、`1280×720`/`1440×900`/纯素颜均 0 溢出、0 报错 | 通过 |
| `TC-12` | 1号 2.0 全部 5 大独奏舞台（滑块磁流/单选示波/复选光影/仪表浮雕/折叠虹膜）真乐器自由切换、独立 Flow 炼音校音、鼓组 12 件套映射及双态视觉验收 | 5 舞台默认分派 5 套不同本地真乐器；`<select>` 含全量 18 套真乐器 + 1.0 原味 + Flow 共 20 项且交响模式自动隐藏；折叠虹膜切真架子鼓自动切 A-K 鼓件提示并释放焦点；复选光影导入 440Hz WAV 校音 `+0c`、精准切静音 `65ms`；多舞台独立记忆不串台；断网/联网（古筝 `154ms` 就绪）、`1280×720`/`1440×900`/纯素颜均 0 溢出、0 报错 | 通过 |
| `TC-13` | 1号 2.0 极简前端重构与内置交互式「使用指南」弹层验收（重复按钮/文字去重、折叠声部智能显隐、5 分页指南弹窗 `?`/`Esc` 快捷键、`1440×900` & `1280×720` 前后截图对比） | `canvas = 0`，底栏重复播放键自动隐藏，折叠声部自动显露乐器副标；指南弹层 5 分页切换及 `?`/`Esc` 开关全通；`1440×900` 与 `1280×720` 下均 `ox=0, oy=0, stemsOverflowY=0`，三层折纸脉搏无裁边，回归测试 `TC-11`/`TC-12` 同步全绿 | 通过 |
| `TC-14` | 1号 2.0 每曲专属默认乐器组合快照与独立「↺ 一键默认」按钮专项验收（4 首内置曲默认组合独立校验、乱改乐器+静音触发琥珀高亮、点击完整还原乐器与开合态、上传无鼓弦乐三重奏 MIDI 改配后复原休止态、`1440×900`/`1280×720`/纯素颜兼容与声部逐路锁防竞态） | 4 首内置曲默认组合均互不相同；改配或静音立即点亮 `.is-dirty` 并正确显示红色「静音」；点击 `#orch-btn-default-inst` 完美复原 4 声部乐器与默认开关/休止态；双分辨率与纯素颜均 `ox=0, oy=0, canvas=0, errors=0` | 通过 |
| `TC-15` | 《视乐》品牌升级 + 方案 A「黑胶压盘工坊」联机压盘验收（彻底断网 `file://` + 7 舞台导航 + 0 Canvas 主文档校验 + 极速纯内存 32.4s 离线真乐器压盘进 2 号 18 圈黑胶 + 切 1924 机械号角 + 切回交响厅改配与一键默认复原 + 6 分页指南 + 双分辨率视觉截图复审） | 主文档静态与运行期均 `0 <canvas>`（`canvasRuleOk: true`）；《卡农》离线压盘秒级完成并刻入 18 圈黑胶纸标；1924 机械号角切换与「✦ 压入视乐」按钮正常；`1440×900` 与 `1280×720` 双舞台均 `ox=0, oy=0, errors=0` | 通过 |
| `TC-16` | 移除闲置 Flow Music 短音组件全链路净身与 6 套全量回归验收（校验交响厅 4 声部、5 大独奏舞台底部、乐器下拉框、内置 6 分页指南及黑胶工坊顶栏均零 Flow 按钮/选项/文案残留 + 全套 `verify_arena` / `v24`–`v28` 实机无头 Chrome 回归） | `flowBtnCount = 0`、`customOptCount = 0`、`btnShiyueSendFlow = null`、`guideHasFlowText = false`；独奏下拉选项精准收口为 19 项（18 真乐器 + 1.0 原味），交响厅活体控件 `322` 个，6 套实机回归全部退出码 0、0 控制台/运行期报错、`1440×900` & `1280×720` 零溢出 | 通过 |
| `TC-17` | 品牌图标升级 + 移除 `#zero-canvas-badge` + 原版 MIDI《Never Gonna Give You Up》替换「花海」+ 黑胶工坊文案大瘦身与 `760×900` 窄分屏防重叠验收 | 定制「声波之瞳」SVG 图标就绪、`#zero-canvas-badge` 彻底移除；首曲升级为《Never Gonna Give You Up》（4,291 音符 / 118 BPM / 0 处花海残留）；黑胶页文本长度由 `675` 降至 `479`（精简 ~30%）；`1440×900`、`1280×720` 与 `760×900` 窄分屏均 `ox=0, oy=0, topbarOverlap=false`，全套 6 组回归 0 报错 | 通过 |

---

## 5. 运行日志说明

本项目为纯前端离线零后端单文件 HTML 集合，无服务端落盘日志文件，运行期诊断信息均输出在浏览器侧与本地验收脚本中：

| 诊断位置 | 级别 / 类型 | 关键信息与排查方式 |
| --- | --- | --- |
| 浏览器 DevTools `Console` | `Error` / `Warn` / `Log` | 正常运行时应为 0 条 `Error`。若在无点击操作前出现浏览器音频自动播放拦截提示，属 Web Audio 安全策略，点击页面任意处或顶部音效按钮即可自动解锁 `AudioContext`。3号选手在 Console 埋有 `help404()` / `unlock()` 彩蛋命令。 |
| 浏览器 DevTools `Application -> Local Storage` | 本地状态键 | 裁判总台在 `html_arena_judge_v1` 键下保存评分与评语；如需彻底清空，可点击页面「重置分数」按钮或删除该键。 |
| 离线 `file://` 协议限制排查 | 剪贴板 / 标签页能力 | 极少数浏览器在 `file://` 协议下限制 `navigator.clipboard.writeText`，裁判总台与 3号选手均已内置 `execCommand('copy')` 与模拟触发兜底；若希望体验最完整的剪贴板与窗口特效，也可在项目根目录运行任意本地静态服务器打开 `html-arena/index.html`。 |

---

## 6. 修改记录

| 日期 | 变更内容 | 涉及文件 | 变更原因 |
| --- | --- | --- | --- |
| `2026-12-13` | 完成 4 项品牌视觉与内容打磨：1）移除顶栏 `#zero-canvas-badge`（`0 CANVAS` / `物理黑胶工坊` 徽标）；2）将 `</>` 替换为定制「声波之瞳 · 视乐印记」渐变矢量 SVG 品牌图标，并修复窄分屏下顶栏标签与右侧按钮重叠问题；3）用用户提供的 `Never-Gonna-Give-You-Up-3.mid` 完整原版 4,291 音符精编分轨（118 BPM / 裁剪前导 4s 留白 / 80s 复古流行真乐队默认编配）彻底替换原首曲「花海」；4）对黑胶压盘工坊（`contestant-2`）右侧目镜指标、实验卡片、档案文案与顶栏按钮进行约 30% 文案瘦身，并补齐窄分屏工具栏自动换行防裁切与 `✦ 视乐母盘` 置顶排序 | `html-arena/contestant-1/index.html`, `html-arena/contestant-2/index.html`, `html-arena/GUIDE.md`, `html-arena/HANDOVER.md`, `html-arena/PROJECT_REPORT.md` | 响应用户在预览页的批注与文字反馈：去掉不需要的 `0 CANVAS` 徽标、更换更具设计感的项目图标、替换首曲为《Never Gonna Give You Up》并精简黑胶工坊过密文字与窄屏排布 |
| `2026-12-13` | 彻底移除闲置的 Flow Music 短音上传与炼音组件：删除交响厅 4 声部与 5 大独奏舞台底部的 `Flow` 上传按钮、下拉框 `Flow 音色` 选项、相关样式与指南文案、音频引擎中 370+ 行自定义单音炼音死代码，并同步移除黑胶工坊嵌入式顶栏的「↩ 送回 Flow」回流入口与协议分支，界面更精简利落；全套 6 组实机回归全部通过 | `html-arena/contestant-1/index.html`, `html-arena/contestant-2/index.html`, `html-arena/GUIDE.md`, `html-arena/HANDOVER.md`, `html-arena/PROJECT_REPORT.md` | 响应用户反馈已拥有 18 套真实录音室采样乐器，不再需要加入 Flow Music 短音的组件，要求将其精简移除 |
| `2026-12-13` | 正式更名为《视乐》，并落地**方案 A「黑胶压盘工坊」**将 1 号《视乐》与 2 号《声纹凿刻仪 1924》双向打通：新增极速纯内存 32.4s 真实多点采样离线压盘混音器 `renderVinylMasterPCM()`（较 `OfflineAudioContext` 提速近百倍至 ~0.2s 级）；在顶栏新增第 7 舞台「黑胶压盘」（按需挂载隔离 `iframe`，前 6 舞台与主文档严格保持 0 `<canvas>`）及交响厅「● 压制黑胶」按钮；在 2 号新增 `?embed=shiyue` 联机模式、第 6 槽位 `✦ 视乐母盘` 及「↩ 送回 Flow」反向唱头 WAV 采样回流；指南弹层扩展至 6 分页 | `html-arena/contestant-1/index.html`, `html-arena/contestant-2/index.html`, `html-arena/GUIDE.md`, `html-arena/HANDOVER.md`, `html-arena/PROJECT_REPORT.md` | 响应用户正式命名项目为《视乐》并拍板采用方案 A 将 1 号与 2 号深度结合，打通「多真乐器编排演奏 → 一键压盘实体黑胶把玩导出 → 黑胶唱头反向回流 Flow 炼音」闭环 |
| `2026-12-13` | 为每首曲目（4 首内置曲 + 上传 MIDI/音频）深拷贝固化权威默认乐器组合快照，并在时间轴编制胶囊右侧新增直观独立的**「↺ 一键默认」**按钮（改换任意乐器、导入 Flow 音色或改动声部开关/静音后自动琥珀色高亮，悬停展示 4 声部默认组合，一键完整复原乐器与开合/休止态）；同步修复 `<details>` 声部闸门快速连续切换时的全局锁竞态问题，升级为逐声部精准防重入计数 | `html-arena/contestant-1/index.html`, `html-arena/GUIDE.md`, `html-arena/HANDOVER.md`, `html-arena/PROJECT_REPORT.md` | 响应用户反馈改掉乐器后难以直观找回原曲默认组合，需为每首曲子配备默认乐器组合与显眼的「一键默认」还原按钮 |
| `2026-12-13` | 新增全量项目研发与运维交接文档 `HANDOVER.md`，完整沉淀仓库边界、代码精准行号地图、18 套乐器注册表与双层离线采样机制、回归命令、9 条历史避坑清单及合并/回滚 SOP，并同步修正 `PROJECT_REPORT.md` 文件行数与职责记录 | `html-arena/HANDOVER.md`, `html-arena/PROJECT_REPORT.md` | 响应用户要求输出可直接供后续接手与交接的项目交接文档 |
| `2026-12-13` | 极简前端视觉与文案大瘦身 + 完整玩法使用指南：去重同屏重复乐器名（声部折叠才显副标）、移除 4 象限常驻教学贴纸（仅交互时浮现）、将突兀黑箱播报重构为轻量贴底纸白微卡、消除底栏重复播放键与冗余状态药丸、精炼全部舞台提示语；顶栏新增一键呼出的 5 分页交互式「使用指南」弹层（快捷键 `?`/`Esc`），并新增独立中文手册 `GUIDE.md` | `html-arena/contestant-1/index.html`, `html-arena/GUIDE.md`, `html-arena/PROJECT_REPORT.md` | 响应用户反馈界面文字过多、需要进一步简化优化前端，并提供一份教大家每个部分怎么用的清晰介绍 |
| `2026-12-13` | 为全部 5 大原生控件独奏舞台（滑块磁流 `<range>`、单选示波 `<radio>`、复选光影 `<checkbox>`、仪表浮雕 `<meter>`、折叠虹膜 `<details>`）接入 18 套真实录音室采样乐器选单、一键试听、独立 Flow 自动切静音校音槽及 1.0 原味声效对照；每个舞台独立默认不同真实乐器并独立记忆所选音色，支持自动音域贴合与 12 件真实套鼓映射（含折叠虹膜多米诺真鼓滚奏） | `html-arena/contestant-1/index.html`, `html-arena/PROJECT_REPORT.md` | 响应用户反馈独奏控件舞台原来仅有一种固定合成音色，希望可以自由选择不同真实乐器游玩 |
| `2026-12-13` | 全面升级 1号 2.0 全员真乐器与曲目驱动动态合奏团：扩容至 18 套真实录音室采样乐器（本地离线 9 套 126 采样含真实架子鼓与爵士真刷鼓 + 云端按需 9 套扩展 + 断网同家族真乐器静默兜底）；新增 MIDI GM (0~127) 与音频声学动态乐团识别，自动把曲目真正需要的乐器搬上台并休止缺席声部；4 声部全部开放自由换乐器、一键复原原曲编制与 Flow 自动校音槽 | `html-arena/contestant-1/index.html`, `html-arena/contestant-1/samples/*`, `html-arena/PROJECT_REPORT.md` | 响应用户确认钢琴真采样效果后，要求将其余乐器全面真采样化、扩充可选真乐器库，并由上传曲目动态决定合奏团登台乐器而非固定默认乐器 |
| `2026-12-13` | 先行为“琴”双声部（主旋律 + 和弦阵）升级 Salamander 22 点真实音乐厅大三角钢琴多点采样与立体声卷积混响，构建本地离线采样包 `samples/`（支持双击 `file://` 断网秒载 + 公开 CDN 兜底），并在左侧声部闸门新增原生 `<select>` 实时 A/B 对比切换与 Flow Music 单音自动切静音/校音炼音槽 | `html-arena/contestant-1/index.html`, `html-arena/contestant-1/samples/*`, `html-arena/PROJECT_REPORT.md` | 响应用户反馈音色偏电子琴感，先敏捷把“琴”升级为真乐器实录采样并开放 Flow Music 独家音色试验入口 |
| 2026-12-13 | 修正《花海 · 副歌纯伴奏》和弦与编排为权威原调走向（A大调 / 76 BPM / `| Dsus2 E | A | Dsus2 E | A Em7 A7 | Dmaj7 C#7 | F#m7 B7/D# | Bm7 | E7sus4 E7 |` / 867 音符），移除虚构主旋律干扰，聚焦高还原纯伴奏 | `html-arena/contestant-1/index.html`, `html-arena/PROJECT_REPORT.md` | 纠正此前初版误套卡农和弦导致辨识度偏差的问题 |
| 2026-12-13 | 新增第 4 首精编四声部内置演示曲《花海 · 副歌英伦伴奏》（A 大调 / 74 BPM / 651 音符，含经典顺阶下行贝斯、英伦摇滚钢琴柱式伴奏、C#7 离调张力与水晶海浪琶音）并设为默认就绪曲目 | `html-arena/contestant-1/index.html`, `html-arena/PROJECT_REPORT.md` | 响应用户指定试听《花海》“不要你离开”副歌伴奏由多原生表单控件联合演奏的效果 |
| 2026-12-13 | 彻底根治音频纯表单重演“蚊子音”：移除 60fps 连续长鸣滑音振荡器，换装 Radix-2 FFT 离线自动扒谱 + Krumhansl 全曲调性锁死 + 温暖电钢/八音盒离散重演包络，并在界面新增主调徽章与扒谱播报 | `html-arena/contestant-1/index.html`, `html-arena/PROJECT_REPORT.md` | 响应评委上传快节奏带人声歌曲后纯表单重演刺耳杂乱的真实听感反馈 |
| 2026-12-13 | 三方联合升级 1号《万物皆表单 2.0 · 原生控件交响音乐厅》（新增音频/MIDI 上传拆轨合奏、四路分频真静音、纯表单重演、3 首演示曲与破壁导演）并提交 PR #4 | `html-arena/contestant-1/index.html`, `html-arena/PROJECT_REPORT.md` | 响应评委对冠军作品“上传曲子多组件联袂演奏”的进化期望，基于 `v1.0-arena` 标签独立分支交付以支持随时一键回滚 |
| 2026-12-13 | 合并 PR #1–#3 至 `main` 并推送 `v1.0-arena` 正式回滚基线标签 | Git 远端仓库 `phhde2006/html-arena` | 锁定三强初始赛果基线，保障后续 2.0 迭代可随时安全回滚 |
| 2026-12-13 | 归档评委最终打分榜单与冠军裁定（1号 91.0 分夺冠、3号 90.8 分亚军、2号 89.8 分季军） | `html-arena/PROJECT_REPORT.md` | 完成本次擂台赛正式评奖闭环与赛后演进方向记录 |
| 2026-12-13 | 编写赛事项目中文汇报文档，归档架构、调用链与实机验收数据 | `html-arena/PROJECT_REPORT.md` | 遵循项目交付文档规范，完整沉淀本次三方创意擂台赛工程信息 |
| 2026-12-13 | 开发交互式裁判打分总台（6 维加权评分、SVG 雷达图、排名与结果复制） | `html-arena/index.html` | 方便评委一站式满血启动三份作品并实时完成打分决胜 |
| 2026-12-13 | 3号子代理交付《本页正在越狱》六幕元网页破壁机关剧场并通过实机验收 | `html-arena/contestant-3/index.html` | 承接“打破第四面墙与浏览器规则反转”赛道创作 |
| 2026-12-13 | 2号子代理交付《声纹凿刻仪 · PHONO-LATHE 1924》物理黑胶仿真台并通过实机验收 | `html-arena/contestant-2/index.html` | 承接“零素材单文件超现实感官与物理附身”赛道创作 |
| 2026-12-13 | 1号子代理交付《万物皆表单》零 Canvas 原生控件炼金仪并通过实机验收 | `html-arena/contestant-1/index.html` | 承接“原生 HTML 控件与文档机制极限炼金”赛道创作 |
