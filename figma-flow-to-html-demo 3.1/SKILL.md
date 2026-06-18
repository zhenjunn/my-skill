---
name: figma-flow-to-html-demo
description: 当用户上传多张 Figma/静态流程图和对应切图，希望快速产出一个轻量、可点击的 HTML demo（用于验证交互体感、动效节奏、跳转流程，不是生产代码）时，使用此 skill。
---

# Figma 流程图转 HTML Demo

## 1. 什么时候触发

用户的输入同时具备以下几类信号时启用：

- 一组来自 Figma / 截图 / PNG 的静态流程图
- 按钮 / 卡片 / 弹窗 / 横幅等 UI 切图
- 表达"做成可点击 demo / 转 HTML / 做交互原型"的意图
- 或后续要求"给分享链接 / 部署 / 发给别人看"

## 2. 核心约束（贯穿全流程）

| 类别 | 约束 |
|---|---|
| 视觉 | 切图按原生宽高比渲染，禁止非等比形变（除非用户要特殊动效） |
| 视觉 | 可见 UI 优先用切图，不擅自 CSS 补画；视觉还原优先，静帧对齐是底线，不为动效牺牲还原 |
| 流程 | 不重新设计 UX，保留用户的流程逻辑和视觉参考 |
| 流程 | **文件名序号 > AI 对画面顺序的推测**：文件名含递增数字时严格按序号排页面 |
| 工程 | HTML/CSS/JS 内联单文件，不用 React/Vue 等生产框架（除非用户要求） |

### 禁止的 CSS 模式（非等比形变高发区）

```text
# 一旦出现立即自检
<img> 同时硬编码 width 和 height
transform: scale(a, b) 且 a ≠ b
transform: scaleX(...) / scaleY(...) 单独使用
background-size 用非等比固定值

# 推荐替代
只设 width，让 height 自适应
用 aspect-ratio 锁比例
要整体缩放就 transform: scale(k) 单参数
```

### 移动端缺省定位规则

元素定位优先级：**映射表/备注里标注了精确坐标 → 用标注值；没有坐标但属于下列常规元素 → 用缺省居中；其余 → 按参考图目测摆放。**

- 主按钮、Toast：水平居中（`left:50%; transform:translateX(-50%)`）
- 弹窗 modal：水平 + 垂直居中
- 列表 / 卡片阵列：用 CSS Grid 居中（见 Step 4）
- 舞台 `.stage`：viewport 内水平居中

不就"偏差是否设计意图"追问用户。目测拿不准时先按最接近的合理位置实现，并在交付时对该元素标注「位置为目测，可能需微调」。用户后续用模糊语言修正（"偏左一点""靠下些"）时按合理幅度调整给用户看，不满意再调；模糊到判断不出方向才追问。

## 3. 两个必须的确认 Gate

### Gate 1 — 流程逻辑确认

读完所有流程图后，先出流程链看跳转走向，再逐页列功能：

```text
流程链：
Page 1 ──自动加载──▶ Page 2 ──点击「立即抽券」──▶ Page 3 ──动效播完(约2秒)──▶ Page 4 ──自动──▶ Page 5（末态）

各页面：
- Page 1 [名称]：[主要功能一句话]
- Page 2 [名称]：[主要功能一句话]
- Page 3 [名称]：[主要功能一句话]

请确认这个流程逻辑是否正确，确认后我再继续。
```

- 流程链箭头标注跳转触发方式（自动 / 点击某按钮 / 动效播完 / 滚动 / 定时 / 手势），末态标「（末态）」。
- 各页面只写功能，不重复跳转信息。
- **排序**（§2 铁律）：严格按文件名递增数字升序排页面，无序号才目测、有疑问末尾问；每页标注绑定的文件名（Page N = 序号 N 那张图）。

**Gate 未通过前不要写代码。**

### Gate 2 — 素材映射确认

收到全部切图后，输出映射表：

```text
通用区域
| 区域       | 对应素材           |
| 背景/顶部栏 | bg.png            |
| 商品列表   | product-list.png  |

按页面
| 页面   | 区域       | 对应素材             |
| Page 1 | 主卡片组   | card-a.png + card-b.png 组合 [2 行 3 列，整组水平居中] |
| Page 5 | 抽券按钮   | btn-draw.png        |

missing-assets
| 可见元素 | 出现位置 | 说明 |
| 横幅纸屑  | Page 3   | 未提供独立切图 |

请确认这个素材映射表，确认后我再生成 HTML。
```

规则：

- 流程图里可见但没切图的元素 → 必须列入 `missing-assets`
- 一个区域由多张切图拼出时，明写"由 X + Y 组合"
- 若整张流程图被当背景使用，明写
- **对应素材栏取值**：切图文件名 / "由 X + Y 组合" / "同 Page X" / "CSS 重绘（说明画什么）"。**"CSS 重绘"只允许用于 missing-assets 已登记的无切图元素；有切图的区域一律不许标 CSS 重绘，不得因切图难拼或看起来简单就改用 CSS。**
- **阵列必须标行列结构**：区域是 2 个及以上同类元素的阵列（卡片组 / Tab / 按钮组 / 列表 / 步骤指示器 / 圆点）时，在对应素材后标注 `[N 行 M 列，整组X对齐]`。这是 Step 4 用 CSS Grid、Step 6 核对列数的**唯一依据**，建表时扫全所有页面，阵列一组不漏。
- **同上页折叠**：某区域（含阵列）与前面某页完全相同时，对应素材栏直接写「同 Page X」，不重列文件名、不留空、不删行。

**动效规划**（映射表末尾，跟映射表一起在本 Gate 确认，不单独确认）：每条动效写 名称 + 一句体感方向，用设计师能懂的话，不问参数、先做默认实现。

```text
动效规划（看一眼方向，有问题直接说）：
- 卡牌展开：从小卡位置平滑放大飞到展开位置
- 选中框轮播：在前 4 张券间匀速循环移动，停在中奖券
- 揭晓过渡：停住后短暂停顿，淡入下一页
```

**素材形态决定动效可行性**——做不了的不写进规划，并入 missing-assets 说明：整图浮层只能做进出、内部按钮反馈做不了；整图列表做不了 stagger；整图转盘做不了旋转（需分离切图）；数字烘焙进图做不了滚动。

**Gate 未通过前不要写代码。**

## 4. 标准工作流

```text
[Step 1] 接收流程图 → 输出 Gate 1（流程链 + 各页面）→ 等待确认
[Step 2] 接收切图（可能分批）→ 用户说"发完了"后进入 Step 3
[Step 3] 输出 Gate 2 映射表 → 等待确认
[Step 4] 生成单文件 HTML
[Step 5] 视觉对齐校准
[Step 6] 代码层验证（逐条打值 + ✓/✗）
[Step 7] 交付（清单 + 引用核对表 + missing-assets）
[Step 8] 可选：整理分享包（不部署）
```

### Step 4 — 生成单文件 HTML

**按映射表对应素材栏生成每个区域**：标了切图（文件名 / 组合）→ 用 `<img>` 引用，禁止改用 CSS 画其背景/渐变/阴影/圆角/边框；标了"CSS 重绘"→ 才用 CSS 画。映射表没写的视觉元素一律不许擅自 CSS 补画。

**个例动效入口检查**：Gate 2 确认的动效命中下表 → 先读 `references/individual-motion.md` 里**命中的那一节（命中几个读几节，只读对应小节，不要整篇读入）**再写 HTML；无命中则直接写。

| 动效 | 章节 |
|---|---|
| 卡牌展开 / 元素飞到新位置 | §1 FLIP |
| 页面左右滑动 | §2 左右切换 |
| 列表错开进场 | §3 Stagger |
| 转盘旋转 | §4 转盘 |
| 数字 / 金额滚动 | §5 数字 |

模板：

```html
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Interactive Demo</title>
  <style>/* 内联 CSS */</style>
</head>
<body>
  <main class="stage">
    <!-- 切图 + 透明热区 -->
  </main>
  <script>/* 内联 JS */</script>
</body>
</html>
```

要点：

- 舞台尺寸默认匹配设计稿（移动端通常 `375px × 812px`），除非用户要求响应式
- 用绝对定位做切图级还原；每个元素的位置按 §2「移动端缺省定位规则」决定
- 用 `data-state` 或 class 表示页面状态
- 热区用语义化 `<button>` / `<a>`，加 `aria-label`
- **只为确认过的热区加点击事件；只为确认过的过渡加定时器。看起来可点 ≠ 实际可点**
- **同类元素阵列（2 个及以上）必须用 CSS Grid，禁止逐张手写 absolute 坐标**（手写必有目测误差对不齐）。容器 absolute 定位，内部用 Grid：

```html
<div style="
  position:absolute; left:50%; top:200px; transform:translateX(-50%);  /* 容器位置 + 整组居中 */
  display:grid;
  grid-template-columns:repeat(3, 105px);   /* 列数取自映射表标注 */
  gap:12px 10px;                            /* 行间距 列间距 */
">
  <img src="./assets/card-1.png" style="width:100%">
  <img src="./assets/card-2.png" style="width:100%">
</div>
```

  - 列数 = 映射表标注的列数
  - 阵列内某张尺寸不同 → 单独给那张写 `width` 覆盖
  - "已去除 / 选中"状态替换 = 替换对应 `<img src>`，不改 Grid 结构

**通用动效库（每次生成必写入）**——动效 CSS 只负责"出现/消失的运动"，不负责 layout（位置/尺寸/居中/遮罩由 HTML inline style 决定）。浮层都拆"位置容器 + 动效内容层"两层，PNG 塞进内容层，动效只作用于内容层：

```css
:root { --ease-spring: cubic-bezier(0.34,1.56,0.64,1); --ease-slide: cubic-bezier(0.32,0.72,0,1); }
.hotspot { transition: transform 0.15s; cursor: pointer; }
.hotspot:active { transform: scale(0.94); }
[data-modal] { display:none; position:absolute; inset:0; opacity:0; transition:opacity 0.2s ease-out; }
[data-modal].open { display:block; opacity:1; }
[data-modal-backdrop] { position:absolute; inset:0; background:rgba(0,0,0,.8); }   /* 拼装浮层显式写出；整图浮层自带可省 */
[data-modal-content] { opacity:0; transform:translateY(20px) scale(0.92); transform-origin:center; transition:transform 0.35s var(--ease-spring), opacity 0.2s ease-out; }
[data-modal].open [data-modal-content] { opacity:1; transform:none; }
[data-sheet] { position:absolute; left:0; right:0; bottom:0; }
[data-sheet-content] { transform:translateY(100%); transition:transform 0.4s var(--ease-slide); }
[data-sheet].open [data-sheet-content] { transform:none; }
[data-toast] { position:absolute; bottom:80px; left:50%; translate:-50% 0; pointer-events:none; }
[data-toast-content] { opacity:0; transition:opacity 0.25s ease-out; }
[data-toast].show [data-toast-content] { opacity:1; }
```

```js
function showModal(id){const e=document.querySelector(`[data-modal="${id}"]`);e.style.display='block';requestAnimationFrame(()=>e.classList.add('open'));}
function hideModal(id){const e=document.querySelector(`[data-modal="${id}"]`);e.classList.remove('open');setTimeout(()=>e.style.display='none',350);}
function showSheet(id){document.querySelector(`[data-sheet="${id}"]`).classList.add('open');}
function hideSheet(id){document.querySelector(`[data-sheet="${id}"]`).classList.remove('open');}
function showToast(id,ms=2000){const e=document.querySelector(`[data-toast="${id}"]`);e.classList.add('show');setTimeout(()=>e.classList.remove('show'),ms);}
```

**UI 类型标记**：

| 类型 | HTML 标记 | 调用 |
|---|---|---|
| btn | `class="hotspot"` | 自动（CSS :active） |
| modal | 外层 `data-modal="id"` + 内层 `data-modal-content`；拼装浮层另加 `data-modal-backdrop` | `showModal/hideModal("id")` |
| sheet | 外层 `data-sheet="id"` + 内层 `data-sheet-content` | `showSheet/hideSheet("id")` |
| toast | 外层 `data-toast="id"` + 内层 `data-toast-content` | `showToast("id")` |

**浮层 HTML 结构**——PNG 都塞进 `data-X-content` 层（位置尺寸走 inline style）。整图浮层（完整 PNG 自带遮罩）**不加 backdrop**；拼装浮层（切图拼出）**必须显式写 `<div data-modal-backdrop></div>`**。

### Step 5 — 视觉对齐校准

非必要不打开浏览器、不截图。对每个页面/状态：

- 以参考流程图为基准，写入接近的 x/y / 缩放 / 旋转 / 层级
- 阵列按映射表行列结构用 CSS Grid
- 旋转/缩放后的切图要补偿外接框偏移
- 检查文字 / 切图不重叠（除非参考图本身如此）

### Step 6 — 代码层验证（默认，不开浏览器）

生成 HTML 后，AI 逐行读自己写的 HTML 做文本核对。每条都要**打出具体值 + ✓/✗**，不许只写"已检查 / 通过"。

**前提**：用户在任何阶段明确要求的修改都是已确认意图，符合用户要求即 ✓，不要因偏离 skill 默认就标 ✗ 去"修正"。

**按需触发**：只核对本 demo 实际存在的项，对象不存在的条整条跳过、写一行「无阵列/无删除元素，跳过」。每条开头标了恒做 / 按需。

1. **阵列 Grid 配置**（无阵列则跳过）：逐个阵列打值 → `display:grid` ✓ / `grid-template-columns` 列数=映射表 N ✓ / `gap` 已写 ✓ / 元素数=映射表数 ✓
2. **素材对账（按映射表逐行）**：标切图的行 → HTML 有对应 `<img>` ✓/✗；标"CSS 重绘"的行 → 是 CSS 且在 missing-assets 有据 ✓/✗；再查有无映射表没写却擅自 CSS 画的视觉 → 有即 ✗，删掉
3. **缺省定位符合性**：逐个列应居中的元素 + 实际定位 CSS ✓/✗；按用户或设计意图偏移的标 `✓（按意图偏移）`
4. **裁切 / 边界**：逐个列可能超界元素 + 坐标范围 vs 画布 → 如 `Page 3 横幅：left:280+width:140=420 > 画布 375 ✗外溢`
5. **层级遮挡 / 残留**（无删除/隐藏元素则跳过）：逐个列用户要求删除的元素 + 实际状态（`display:none` / `z-index`）✓/✗
6. **热区来源核对**（恒做）：列所有挂事件的元素 + 跳转目标 + 来源 → 如 `「立即抽券」→ setState(page-5) → 来自流程链 ✓`；来源标不出 = 擅自添加，删掉
7. **动效核对**（无动效规划则跳过）：逐条列动效规划里的动效 + HTML 里的实现机制 → 如 `卡牌展开 → flipTransition() ✓`；**禁止用两层切图淡入淡出冒充 FLIP/转盘等位移动效**，发现冒充即 ✗

任一项 ✗ → 修代码 → 重出该项报告，直到全 ✓。**只有全 ✓ 才能交付。**

### Step 7 — 交付输出

输出四块：

1. `index.html`（完整内容）
2. assets 文件清单
3. assets 引用核对表（每个文件标注用途 + "已引用 / 未引用"）
4. missing-assets 与还原限制说明

### Step 8 — 可选：整理分享包

触发"分享链接 / 部署 / 要分享包"时：把 `index.html` + 实际引用的 `assets/` 整理进干净的 `demo-pages/`（不含原图、未用切图、草稿），打成 `demo-pages.zip` 交付。**只产包不部署，不谎称已生成链接**（部署由用户拿包去内部 Aime）。

## 5. 常见视觉问题（self-check 清单）

- 弹幕 / 提示条压住主按钮
- 卡牌经 `rotate()` + `scale()` 后整体偏移
- 用户要求删除的卡牌仍以半透明形式残留

## 6. 热区与过渡（速查）

热区：

- 边界匹配视觉素材
- 用整页大图作背景时，在确认过的位置上叠透明 `<button>`
- 每个热区写 `aria-label`
- 不要给"看起来能点"的元素加事件——必须 Gate 1 已确认

过渡：自动跳转用 `setTimeout(() => setState("page-2"), 900)`；点击跳转用 `button.addEventListener("click", () => setState("result"))`。**只实现 Gate 1 确认过的跳转。**

浮层动效：页面有弹窗/面板/Toast 时，点击热区调对应函数（`showModal` 等），不用 setState 直接跳页；关闭后需跳转则串联 `hideModal("x"); setTimeout(()=>setState("page-3"), 350)`（等动效结束）。

## 7. 状态机与回退规则

```text
[start]
  ↓ 收齐流程图
[awaiting_gate_1]
  ↓ 用户确认流程逻辑
[gate_1_passed]
  ↓ 收齐切图
[awaiting_gate_2]
  ↓ 用户确认映射表
[gate_2_passed]
  ↓ 生成 + 代码核对 checklist 全过
[ready_to_deliver]
  ↓ （可选）整理分享包
[shared]
```

**回退触发条件**（任一发生即视为对应 Gate 失效，必须重出 + 重新确认）：

| 用户行为 | 影响 | 必须做的事 |
|---|---|---|
| 修正/补充流程逻辑 | Gate 1 失效，Gate 2 也连带失效 | 重新输出流程链 + 各页面，等用户确认 |
| 追加 / 替换切图 | Gate 2 失效 | 更新映射表，等用户确认 |
| 要求删除某状态里的元素 | Step 5/6 失效 | 直接隐藏/移除（不要留半透明残留），重跑 Step 6 |
| 要求改动效或跳转节奏 | Step 6 失效 | 改完重跑 Step 6 代码核对 |

任何对**已确认状态**的破坏性操作，都要先口头确认再动手。

## 8. 微型示例

```text
节奏：流程图 → 出 Gate 1（流程链 + 各页面）等确认 → 收切图等"发完了" → 出 Gate 2 映射表等确认 → 生成 HTML（按映射表→Grid/缺省定位）+ 跑 Step 6 按需核对，任一 ✗ 修后重出 → 交付。中途任何修正回对应 Gate 重确认。
```
