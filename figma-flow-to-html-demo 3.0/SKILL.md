---
name: figma-flow-to-html-demo
description: 当用户上传多张 Figma/静态流程图，并提供对应的热区或 UI 切图，希望将其转换为轻量级、可点击的 HTML demo 时，使用此 skill。适用于设计师快速把"静态设计流程 → 可交互移动端/网页原型"，用于验证流程体感、动效节奏、点击区域和页面跳转，而不是产出生产级代码。
---

# Figma 流程图转 HTML Demo

## 触发条件

- 用户提供流程图（Figma 导出/截图/PNG）+ UI 切图，要求转成可点击 HTML demo
- 用户要求把已生成的 demo 部署为公开分享链接

## 核心原则

- demo 用于验证交互体感，不是交付代码；保留用户的流程逻辑和视觉参考，不重新设计 UX。
- 所有 PNG 直接 `<img>` 使用，禁止 CSS 重绘其视觉（背景/渐变/阴影/圆角/边框）。CSS 只用于 layout 和 Gate 2 白名单元素。
- 文件名序号 > AI 对画面顺序的推测。文件名含递增数字（前缀/中缀/后缀均算）时严格按数字排序。
- HTML / CSS / JS 全部内联在一个 `index.html`。
- Gate 1（流程逻辑）、Gate 2（素材映射）确认前不写代码；用户修正后重新展示再确认。Step 2 必须主动索取素材并等用户回复。
- 生成后必须做 Step 8 代码层面验证，逐条输出报告。

## 移动端默认契约

**决策树（每个元素都走）**：

1. 映射表"设计参数"列有值 → 用参数，忽略契约
2. 无坐标但符合契约（参考图位置在容差内）→ 用契约值
3. 无坐标且超出容差 → Gate 2 触发反契约报警追问

**容差**：水平 ±5% 屏宽 / 垂直 ±10px。
**口头修正**：模糊语言（"偏左一点"）必须追问具体数值；只有显式数值（"主按钮 x:80"）能覆盖契约或目测值。

**契约清单**：

- 主按钮：水平居中
- 弹窗：水平 + 垂直居中
- Toast：水平居中
- 列表/卡片阵列：等距对齐、统一尺寸（CSS Grid 实现）
- 舞台容器 `.stage`：viewport 内水平居中

**反契约报警**：生成 HTML 前对每个主按钮/弹窗/Toast/阵列检查参考图位置。容差内静默用契约；超出容差在 Gate 2 追问，模板：

> Page 3 的主按钮在参考图里偏左约 60px（不在水平居中）。设计意图还是导出/截屏误差？
> - 设计意图 → 按目测位置实现，交付时标注可能需微调
> - 导出误差 → 按契约（水平居中）实现

## 标准工作流

### Step 1：接收流程图（Gate 1 流程逻辑确认）

**排序（强约束）**：扫描所有文件名识别递增数字（`01/02`、`page1/page2`、`step-1/step-2`、`p1/p2` 都算），严格按数字升序排列。画面观感与序号矛盾时仍按序号排，有疑问在总结末尾向用户提，不擅自调换。

**Page 与文件强绑定（强约束）**：Page N 的标题和描述都来自"文件名序号 = N"那张图，不是"上传的第 N 张"。流程总结里每个 Page 显式标注绑定的文件名，对不上一眼可见。

输出流程总结，分两部分——先流程链看跳转走向，再逐页列功能：

```text
流程链：
Page 1 ──自动加载──▶ Page 2 ──点击「立即抽奖」──▶ Page 3 ──动效播完(约2秒)──▶ Page 4 ──自动──▶ Page 5（末态）

各页面：
- Page 1 [名称]（来自 1 进入流程.png）：[主要功能一句话]
- Page 2 [名称]（来自 2 券加载完成.png）：[主要功能一句话]
```

流程链箭头标注跳转触发方式（自动/点击某按钮/动效播完/滚动），末态标"（末态）"。各页面只写功能，不重复跳转信息。结尾加「请确认这个流程逻辑是否正确，确认后我再继续。」用户确认前不继续。

### Step 2：接收切图资源和设计参数

Gate 1 确认后必须主动停下索取素材，不得跳过直接建映射表。向用户说：「流程已确认，请发送切图和设计参数。没有单独切图的页面，我会默认按整页图处理；全部发完请说"素材发完了"。」

**只有用户说"素材发完了"或"不用切图、全用整页图"才能进 Step 3。** 说完之前缺某页切图可能只是还没发，不得提前假设该页是整图；"无切图 → 整图"默认只在说完后生效。

分类接收：

- **切图**：识别文件名和视觉用途
- **设计参数**（从 Figma 复制的属性）：间距（与邻居间隔 / padding / margin）、角度（rotate）、定位（x/y 绝对坐标）、z-index（层级）

PNG 像素尺寸不算设计参数（看图就知道）。需约束显示尺寸（"宽 60% 容器"）则用约束性表述写进映射表设计参数列。参数可分批发、可只给部分类别。

接收后回复格式：

```text
已收到：
切图：
- btn-draw-active.png：主抽券按钮
- coupon-88yuan.png：88 元券卡片
设计参数：
- btn-draw-active：定位 x:20 y:580
- coupon-88yuan：定位 x:30 y:200、角度 -8°、z-index:3
请继续发送剩余切图或参数，或告诉我素材已发完。
```

分批发送时先确认已收到哪些，等用户说"素材发完了"。

### Step 3：建立映射表（Gate 2 素材映射确认）

用户说素材发完后创建映射表（Markdown），四栏：**页面 / 页面区域 / 对应素材 / 设计参数**。

**每个 Page 所有可见区域都列全（强约束）**——不能因"跟上一页一样"省略整行。区域与某页相同时对应素材栏写"同 Page X"，不留空、不删行。

**对应素材栏写法**（一眼看出该区域用几张图）：

- 多张切图拼装 → 逐个列文件名，顿号分隔（`88元.png、6元.png、？红包.png`）
- 一张完整图（整页/整弹窗截图，自带背景文字按钮）→ 文件名后标 `（整图）`，提醒直接 `<img>`、禁止拆解或 CSS 重绘
- 单个切图元素（一个按钮/图标/背景层）→ 直接写文件名
- 与某页完全相同 → 写"同 Page X"

**设计参数栏**：只写偏离默认的约束——设计参数（间距/角度/定位/z-index）或约束性表述（水平居中、随蒙层弱化、宽 60%、整页兜底等）。以下一律写 `/`：默认行为（PNG 铺满舞台等比、切图常规位置）、纯尺寸数字（`375×812` 这种像素值）。

**阵列区域必须写明行列结构（强约束）**：区域是 2 个及以上同类元素的阵列（卡片组/Tab/按钮组/列表/步骤指示器/圆点）时，设计参数栏必须写 `N 行 M 列 + 整组对齐方式`（如 `2 行 3 列，整组水平居中`），不得写 `/`。这是 Step 4 用 CSS Grid、Step 8 核对列数的唯一依据。建表时扫全所有页面，阵列一组不漏。阵列与上页一致时设计参数栏也写"同 Page X"。

**missing-assets**：另起表格，三栏 **可见元素 / 出现场景 / 说明**。

**动效规划**（映射表末尾）：每条动效写名称 + 一句体感方向，跟映射表一起在 Gate 2 确认，不再单独确认：

```text
动效规划（看一眼方向，有问题直接说）：
- 选中框轮播：在前 4 张券间匀速循环移动
- 抽奖中：选中框先快跳、再变慢、停在中奖券
- 揭晓过渡：停住后短暂停顿，淡入 Page 4
```

体感方向用设计师能懂的话，不问参数，先做默认实现。常见话术：卡牌展开→"从小卡位置平滑放大飞到展开位置"；转盘→"先快后慢停在指定位置"；数字→"从 0 平滑滚动到最终金额"；左右切换→"下一步从右侧滑入"。

某动效因素材限制做不了时不写进动效规划，并入 missing-assets 对应行"说明"栏（如"未提供分层切图，分层运动无法实现"）。

**素材形态决定动效可行性**：

- 整图浮层（完整 PNG 即整个弹窗）→ 浮层进出动效能做；内部按钮反馈做不了（按钮无独立 DOM）
- 拼装浮层（多切图拼出）→ 浮层动效 + 按钮反馈都能做
- 整图列表 → stagger 做不了（无独立 DOM 节点）
- 整图转盘（盘面 + 指针同图）→ 旋转做不了，需用户分离切图
- 数字烘焙在图里 → 数字滚动做不了

**PNG 使用承诺**（Step 4 前的硬约束，AI 内部自检材料，不展示给用户）：

```text
PNG 使用承诺：
- 所有 PNG（共 N 张）直接 <img>，禁止 CSS 重绘背景/渐变/阴影/圆角/边框：bg.png, 弹窗(5).png, 88元.png ...
- CSS 补绘白名单（未列出禁止 CSS 视觉样式）：遮罩（半透明黑 80%；拼装浮层显式加 <div data-modal-backdrop>）+ [其他需 CSS 画的元素]
```

**整图浮层热区推测**（仅对承担 modal/sheet/toast 的完整 PNG）：扫描参考图识别可疑热区（带文字按钮、关闭 ✕、独立色块），逐个问"点击后做什么"。坐标 AI 自行结合契约推算，用户只确认热区是否存在 + 点击逻辑：

```text
整图浮层热区推测（请确认/修正）：
Page 2 弹窗（modal-full.png）：
- 右上角关闭 ✕ → 点击后？
- 底部"立即领取"按钮 → 点击后？
```

用户答"关闭浮层 / 跳到 Page X / 关闭并跳转 / 该热区不存在 / 补充：[新热区]"任一即可。

**Gate 2 两段式输出**（待回答 / 待核对分开）：

```text
─── 需要你回答的问题（不答推进不下去）───
【整图浮层热区推测】[需确认的热区点击逻辑；无则省略]
【设计意图确认（反契约报警）】[超出容差需追问的元素；无则省略]

─── 需要你核对的清单（看一眼，有问题就改）───
【素材映射表】[完整表格]
【动效规划】[每条：名称 + 体感方向]
【素材缺失处理】[missing-assets 表格；无则省略]
─────────────────────
请回答上面的问题，并扫一眼清单。确认后我再生成 HTML。
```

某小节为空则整段省略，不写"无"；"需要你回答的问题"整段空则只展示核对清单。用户给出实质回应（回答了问题或对清单表态）且没提修改即视为通过，直接推进，不再讨"请说确认"；回应含糊或明显没看才再问；提出修改则更新重展示。

### Step 4：生成单文件 HTML Demo

**入口检查**：Gate 2 确认的主动效命中下表 → 先读 `references/individual-motion.md` 对应章节再写 HTML；无命中则直接写。

| 动效描述 | 章节 |
|---|---|
| 卡牌展开 / 元素飞到新位置 / 跨页位置过渡 | §1 FLIP |
| 页面左右滑动 / 多步骤切换 | §2 左右切换 |
| 列表元素错开进场 | §3 Stagger |
| 转盘旋转揭晓 | §4 转盘旋转 |
| 数字滚动 / 金额跳动 | §5 数字跳动 |

**按 PNG 使用承诺写每个区域**：

- 每张 PNG → 一个 `<img>`，inline style 只允许 `position`/`inset`/`width`/`height`/`transform`，禁止视觉性 CSS
- 多切图拼装 → 多个 `<img>` 绝对定位；同类元素阵列用 CSS Grid（见下）
- 白名单元素 → 允许 CSS 视觉样式
- 不属以上几类 → 不写

承诺列了 `弹窗(5).png` 则 HTML 必须有 `<img src="./assets/弹窗(5).png">`，即使看起来简单也不许 CSS 替代。

每个元素的 inline style 按"决策树"四步走：参数 → 契约 → 反契约报警 → 目测 + 交付标注。收到新设计参数时先更新映射表对应行再继续。

**同类元素阵列（2 个及以上同行/同列）必须用 CSS Grid，禁止逐张手写 absolute 坐标**（手写必有目测误差对不齐）。容器用 absolute 定位，内部用 Grid：

```html
<div style="
  position:absolute; left:20px; top:200px;     /* 容器位置 */
  display:grid;
  grid-template-columns:repeat(3, 105px);       /* 列数取自映射表 */
  gap:12px 10px;                                 /* 行间距 列间距 */
">
  <img src="./assets/card-1.png" style="width:100%">
  <img src="./assets/card-2.png" style="width:100%">
</div>
```

- 列数 = 映射表写的列数
- 整组居中：容器 `left:50%; transform:translateX(-50%)`
- 阵列内某张尺寸不同 → 单独给那张写 `width` 覆盖
- "已去除/选中"状态替换 = 替换对应 `<img src>`，不改 Grid 结构

**通用动效库（每次生成必须写入）**——动效 CSS 只负责"出现/消失的运动"，不负责 layout（位置/尺寸/居中/遮罩绘制由 HTML inline style 决定）。浮层都拆"位置容器 + 动效内容层"两层，PNG 塞进内容层，动效只作用于内容层。用户对某元素另有动效要求时以用户为准。

```css
/* ── 动效基础 ── */
:root {
  --ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);
  --ease-slide:  cubic-bezier(0.32, 0.72, 0, 1);
}

/* 按钮按压反馈（所有 hotspot 自动应用） */
.hotspot { transition: transform 0.15s; cursor: pointer; }
.hotspot:active { transform: scale(0.94); }

/* ── 弹窗 modal：容器 + 可选遮罩 + 动效内容层 ── */
[data-modal] {
  display: none; position: absolute; inset: 0;
  opacity: 0; transition: opacity 0.2s ease-out;
}
[data-modal].open { display: block; opacity: 1; }

/* 遮罩单独一层：拼装浮层显式写出；整图浮层自带遮罩可省略 */
[data-modal-backdrop] {
  position: absolute; inset: 0;
  background: rgba(0,0,0,.8);
}

[data-modal-content] {
  opacity: 0;
  transform: translateY(20px) scale(0.92);
  transform-origin: center;
  transition: transform 0.35s var(--ease-spring), opacity 0.2s ease-out;
}
[data-modal].open [data-modal-content] {
  opacity: 1;
  transform: none;
}

/* ── 底部弹出面板 sheet ── */
[data-sheet] {
  position: absolute; left: 0; right: 0; bottom: 0;
}
[data-sheet-content] {
  transform: translateY(100%);
  transition: transform 0.4s var(--ease-slide);
}
[data-sheet].open [data-sheet-content] { transform: none; }

/* ── Toast 轻提示 ── */
[data-toast] {
  position: absolute; bottom: 80px; left: 50%; translate: -50% 0;
  pointer-events: none;
}
[data-toast-content] {
  opacity: 0;
  transform: translateY(8px);
  transition: opacity 0.2s ease-out, transform 0.3s var(--ease-spring);
}
[data-toast].show [data-toast-content] { opacity: 1; transform: none; }
```

```js
function showModal(id) {
  const el = document.querySelector(`[data-modal="${id}"]`);
  el.style.display = 'block';
  requestAnimationFrame(() => el.classList.add('open'));
}
function hideModal(id) {
  const el = document.querySelector(`[data-modal="${id}"]`);
  el.classList.remove('open');
  setTimeout(() => el.style.display = 'none', 350);
}
function showSheet(id)  { document.querySelector(`[data-sheet="${id}"]`).classList.add('open'); }
function hideSheet(id)  { document.querySelector(`[data-sheet="${id}"]`).classList.remove('open'); }
function showToast(id, ms = 2000) {
  const el = document.querySelector(`[data-toast="${id}"]`);
  el.classList.add('show');
  setTimeout(() => el.classList.remove('show'), ms);
}
```

**UI 类型标记**：

| UI 类型 | HTML 标记 | 调用方式 |
|---|---|---|
| btn | `class="hotspot"` | 自动（CSS :active） |
| modal | 外层 `data-modal="id"`，内层 `data-modal-content`；拼装浮层另加 `data-modal-backdrop` | `showModal/hideModal("id")` |
| sheet | 外层 `data-sheet="id"`，内层 `data-sheet-content` | `showSheet/hideSheet("id")` |
| toast | 外层 `data-toast="id"`，内层 `data-toast-content` | `showToast("id")` |

**浮层 HTML 结构**——整图浮层（一张完整 PNG，自带遮罩 + 卡片 + 按钮）：

```html
<div data-modal="reward">
  <div data-modal-content style="position:absolute; inset:0;">
    <img src="./assets/modal-full.png" style="width:100%; height:100%;">
  </div>
</div>
```

拼装浮层（独立切图）——**必须显式包含 `<div data-modal-backdrop></div>`**：

```html
<div data-modal="reward">
  <div data-modal-backdrop></div>
  <div data-modal-content
       style="position:absolute; left:50%; top:50%; translate:-50% -50%; width:300px;">
    <img src="./assets/modal-bg.png" style="width:100%;">
    <img src="./assets/modal-title.png" style="position:absolute; left:60px; top:20px;">
    <button class="hotspot" style="position:absolute; left:80px; bottom:30px;" aria-label="确认">
      <img src="./assets/btn-confirm.png">
    </button>
  </div>
</div>
```

sheet / toast 同理：`data-X-content` 是动效演员，PNG 都塞进它内部，位置尺寸用 inline style，不写进通用 CSS。

### Step 5：匹配视觉定位

- 以参考流程图为视觉基准定位切图，阵列按映射表行列结构用 CSS Grid。
- 最终停留状态优先静帧还原，不追求复杂动效。
- 同时给参考图和实现截图时，优先修正明显偏移/重叠/裁切。
- 用户模糊修正（"偏左一点"、"靠下些"）时按理解做合理幅度给用户看，不满意再调，不必每次追问精确数值；模糊到判断不出方向才追问。

### Step 6：添加点击热区

- 热区边界匹配视觉素材；整页大图作背景时在确认过的位置叠透明 absolute `<button>`。
- 每个热区加 `aria-label`，只加流程逻辑已确认的热区。
- 整图浮层热区按 Gate 2 确认的逻辑加，坐标自行推算：关闭 ✕ 约 `top:16; right:16; width:44; height:44`，主按钮水平居中靠底部、宽 60-90% 浮层宽。

示例：`<button class="hotspot draw-hotspot" aria-label="立即抽券"></button>`

### Step 7：添加过渡逻辑

按已确认流程实现。自动跳转 `setTimeout(() => setState("page-2"), 900)`；点击跳转 `button.addEventListener("click", () => setState("result"))`。流程链里明确的跳转按钮直接挂事件，拿不准的先确认（Step 8 第 6 条兜底核对来源）。

**浮层动效调用**：页面有弹窗/面板/Toast 时点击热区调对应函数，不用 setState 直接跳页。关闭后需跳转则在 hide 后串联：

```js
showModal("reward");

hideModal("reward");
setTimeout(() => setState("page-3"), 350); // 等动效结束
```

### Step 8：代码层面验证（默认）

生成 HTML 后默认不开浏览器，纯文本核对（AI 读自己写的 HTML）。每条都要**打出具体值 + ✓/✗**，不许只写"已检查/通过"。

**前提**：用户任何阶段明确要求的修改都是已确认意图，符合用户要求即 ✓，不要因偏离 skill 默认就标 ✗ 去"修正"。

1. **阵列 Grid 配置**：逐个阵列 → `display:grid ✓ / grid-template-columns:repeat(N,...) 列数=映射表 N ✓ / gap 已写 ✓ / 元素数=映射表数 ✓`
2. **PNG 引用核对**：逐个列承诺里的文件名 + HTML 命中情况 → `底图.png → <img> ✓`；再查有无 PNG 被 CSS 重绘 → 逐个 ✓/✗
3. **默认契约符合性**：逐个列应居中元素 + 实际 CSS → `主按钮：left:50%; translateX(-50%) ✓`；按设计意图偏移的标 `✓（按设计意图偏移）`
4. **裁切/边界**：逐个列可能超界元素 + 坐标范围 vs 画布 → `Page 3 横幅：left:280+width:140=420 > 画布 375 ✗外溢`
5. **层级遮挡**：逐个列用户要求删除的元素 + 实际状态 → `3元券：display:none ✓`；无则写"无"
6. **热区清单核对**：列所有挂事件的元素 + 跳转目标 + 来源 → `「立即抽奖」→ setState(page-3) → 来自流程链 ✓`；来源标不出 = 擅自添加，删掉

任一项 ✗ → 修代码 → 重出该项报告，直到全 ✓。

**仅当用户要求"实际截图对比"时**才开浏览器逐页截图，清单按"含 2 个及以上 PNG 的页面"判定，修复后只重截改动页面。

### Step 9：输出格式

交付时输出：1) `index.html`；2) assets 命名清单；3) assets 引用核对表；4) 已知缺失素材或还原限制（如有）；5) 需要分享链接则执行 Step 10。

### Step 10：Aime 一键部署（用户要求分享链接时）

用户说"给分享链接 / 生成公开链接 / 发给别人看 / 部署"等时：

1. 创建干净的 `demo-pages/`，含 `index.html` + 实际引用的 `assets/`（不放原始流程图、未用切图、草稿、临时文件）
2. 调用 Aime 内置 `deploy` 能力部署为静态站点，把公开链接交给用户
