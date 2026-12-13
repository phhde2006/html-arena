# HTML 创意擂台赛（`html-arena`）项目汇报文档

> **比赛命题**：“不是这个效果怎么做，而是原来这个东西还能做出这种效果。”  
> **交付形式**：1 份裁判打分总台 + 3 份完全独立、零外链、零第三方库、双击即运行的单文件 HTML 参赛作品。

---

## 1. 项目架构图

```mermaid
flowchart TD
    Judge["裁判（用户浏览器）"] --> Hub["html-arena/index.html<br/>裁判打分总台与雷达榜"]
    Hub -->|"独立新标签满血打开"| C1["contestant-1/index.html<br/>1号选手：万物皆表单<br/>（零 Canvas 纯原生控件炼金仪）"]
    Hub -->|"独立新标签满血打开"| C2["contestant-2/index.html<br/>2号选手：声纹凿刻仪 1924<br/>（零素材物理沟槽声学仿真台）"]
    Hub -->|"独立新标签满血打开"| C3["contestant-3/index.html<br/>3号选手：本页正在越狱<br/>（六幕破壁元网页机关剧场）"]

    subgraph Engine1["1号选手核心引擎（零 Canvas）"]
        E1A["1,326 个原生 DOM 控件<br/>range / radio / checkbox / meter / 12层 details"]
        E1B["离散傅里叶波表合成<br/>Web Audio PeriodicWave"]
        E1C["纯素颜透视 / 3D 浮雕 / 动态 Title 波形"]
        E1A --> E1B
        E1A --> E1C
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
| `html-arena/contestant-1/index.html` | 115,075 B / 3,532 行 | **1号选手《万物皆表单 · 原生 HTML 控件炼金仪》**：在严格 0 `<canvas>` / 0 WebGL 约束下，由 1,326 个真实原生 HTML 表单/仪表/折叠元素驱动磁流滑块、单选框实时 DFT 傅里叶合成琴、三态复选框 3D 土星光影、原生三色 `<meter>` 海啸与 12 层嵌套 `<details>` 折纸虹膜。 |
| `html-arena/contestant-2/index.html` | 158,071 B / 4,313 行 | **2号选手《声纹凿刻仪 · PHONO-LATHE 1924》**：纯内存实时构建 18 圈连续螺旋物理沟槽、划痕脉冲、极坐标热翘曲与针尖积灰场，搭配 40× 暗场显微目镜、搓盘/划痕/烤弯/落尘工具、1924 号角/1972 动磁/1989 激光干涉三唱头、逆向密文盘与文字笔画直刻 `.wav` 导出。 |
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

### 3.2 1号选手（零 Canvas 原生控件）核心调用链
```text
页面加载 -> 初始化 5 套原生控件阵列（176 range / 480 radio / 448 checkbox / 192 meter / 28 嵌套 details）
  -> requestAnimationFrame 主循环按当前物理法则计算离散场值
  -> 写回原生 DOM 属性（value / checked / indeterminate / open / transform）
  -> 单选琴模式下执行 32 点离散傅里叶变换（DFT） -> 构造 Web Audio PeriodicWave
  -> 键盘 A-K / 鼠标拨弦触发实时声学发声，并同步刷新 document.title Unicode 波形与内联 SVG Favicon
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
| 2026-12-13 | 归档评委最终打分榜单与冠军裁定（1号 91.0 分夺冠、3号 90.8 分亚军、2号 89.8 分季军） | `html-arena/PROJECT_REPORT.md` | 完成本次擂台赛正式评奖闭环与赛后演进方向记录 |
| 2026-12-13 | 编写赛事项目中文汇报文档，归档架构、调用链与实机验收数据 | `html-arena/PROJECT_REPORT.md` | 遵循项目交付文档规范，完整沉淀本次三方创意擂台赛工程信息 |
| 2026-12-13 | 开发交互式裁判打分总台（6 维加权评分、SVG 雷达图、排名与结果复制） | `html-arena/index.html` | 方便评委一站式满血启动三份作品并实时完成打分决胜 |
| 2026-12-13 | 3号子代理交付《本页正在越狱》六幕元网页破壁机关剧场并通过实机验收 | `html-arena/contestant-3/index.html` | 承接“打破第四面墙与浏览器规则反转”赛道创作 |
| 2026-12-13 | 2号子代理交付《声纹凿刻仪 · PHONO-LATHE 1924》物理黑胶仿真台并通过实机验收 | `html-arena/contestant-2/index.html` | 承接“零素材单文件超现实感官与物理附身”赛道创作 |
| 2026-12-13 | 1号子代理交付《万物皆表单》零 Canvas 原生控件炼金仪并通过实机验收 | `html-arena/contestant-1/index.html` | 承接“原生 HTML 控件与文档机制极限炼金”赛道创作 |
