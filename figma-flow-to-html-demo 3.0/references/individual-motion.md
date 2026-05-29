# 个性动效实现参考

本文件提供 5 种常见个性动效的 vanilla JS + CSS 完整实现。
仅在 Gate 2 已确认对应动效为主动效时使用，直接复制进 `index.html` 并按说明调用。

---

## §1 FLIP — 卡牌展开 / 元素飞到新位置

**效果**：同一个元素从 A 状态的位置平滑缩放移动到 B 状态的位置，像同一个物体在变形，而不是消失再出现。  
**典型场景**：小卡展开成大卡、元素飞到页面另一处、跨页位置过渡。

**HTML 约定**：
- 两个状态里分别有"出发元素"和"目标元素"，都是普通 `<img>` 绝对定位
- 给它们打上相同的 `data-flip-id` 属性，值唯一

```html
<!-- State A 里的小卡 -->
<img data-flip-id="main-card" src="./assets/card-small.png"
     style="position:absolute; left:50px; top:200px; width:120px;">

<!-- State B 里的大卡（初始隐藏，随 state B 一起显示） -->
<img data-flip-id="main-card" src="./assets/card-large.png"
     style="position:absolute; left:20px; top:50px; width:335px;">
```

**CSS（写入 `<style>`）**：
```css
[data-flip-id] { will-change: transform; }
```

**JS（写入 `<script>`）**：
```js
function flipTransition(flipId, stateChangeFn, duration) {
  duration = duration || 420;
  var allEls = document.querySelectorAll('[data-flip-id="' + flipId + '"]');
  var fromEl = null;
  for (var i = 0; i < allEls.length; i++) {
    if (allEls[i].offsetParent !== null) { fromEl = allEls[i]; break; }
  }
  if (!fromEl) { stateChangeFn(); return; }

  var first = fromEl.getBoundingClientRect();

  stateChangeFn(); // 切换状态，目标元素现在可见

  var toEl = null;
  for (var j = 0; j < allEls.length; j++) {
    if (allEls[j] !== fromEl && allEls[j].offsetParent !== null) { toEl = allEls[j]; break; }
  }
  if (!toEl) return;

  var last = toEl.getBoundingClientRect();
  var dx = first.left - last.left;
  var dy = first.top - last.top;
  var sx = first.width / last.width;
  var sy = first.height / last.height;

  toEl.style.transition = 'none';
  toEl.style.transformOrigin = 'top left';
  toEl.style.transform = 'translate(' + dx + 'px,' + dy + 'px) scale(' + sx + ',' + sy + ')';

  requestAnimationFrame(function() {
    requestAnimationFrame(function() {
      toEl.style.transition = 'transform ' + duration + 'ms cubic-bezier(0.34,1.56,0.64,1)';
      toEl.style.transform = 'none';
    });
  });

  setTimeout(function() {
    toEl.style.transition = '';
    toEl.style.transformOrigin = '';
    toEl.style.transform = '';
  }, duration + 50);
}
```

**调用示例**：
```js
document.querySelector('.btn-expand').addEventListener('click', function() {
  flipTransition('main-card', function() { setState('page-2'); }, 420);
});
```

---

## §2 左右切换 — 页面横向滑动

**效果**：下一步从右侧滑入，当前步推向左侧；返回时方向相反。  
**典型场景**：多步骤表单、引导流程、Tab 内容切换。

**HTML 约定**：
- 每个 page/step 的容器元素需要能被独立选中（已有的 `id` 即可）
- 各 page 容器设置 `overflow:hidden` 或外层 `.stage` 设置

**CSS（写入 `<style>`）**：
```css
.stage { overflow: hidden; }
```

**JS（写入 `<script>`）**：
```js
function slideToNext(fromId, toId, duration) {
  duration = duration || 350;
  var from = document.getElementById(fromId);
  var to   = document.getElementById(toId);

  to.style.transform   = 'translateX(100%)';
  to.style.transition  = 'none';
  to.style.display     = 'block';

  requestAnimationFrame(function() {
    requestAnimationFrame(function() {
      var t = 'transform ' + duration + 'ms cubic-bezier(0.32,0.72,0,1)';
      from.style.transition = t;
      to.style.transition   = t;
      from.style.transform  = 'translateX(-100%)';
      to.style.transform    = 'translateX(0)';
    });
  });

  setTimeout(function() {
    from.style.display   = 'none';
    from.style.transform = '';
    from.style.transition = '';
    to.style.transition  = '';
  }, duration + 20);
}

function slideToPrev(fromId, toId, duration) {
  duration = duration || 350;
  var from = document.getElementById(fromId);
  var to   = document.getElementById(toId);

  to.style.transform   = 'translateX(-100%)';
  to.style.transition  = 'none';
  to.style.display     = 'block';

  requestAnimationFrame(function() {
    requestAnimationFrame(function() {
      var t = 'transform ' + duration + 'ms cubic-bezier(0.32,0.72,0,1)';
      from.style.transition = t;
      to.style.transition   = t;
      from.style.transform  = 'translateX(100%)';
      to.style.transform    = 'translateX(0)';
    });
  });

  setTimeout(function() {
    from.style.display   = 'none';
    from.style.transform = '';
    from.style.transition = '';
    to.style.transition  = '';
  }, duration + 20);
}
```

**调用示例**：
```js
document.querySelector('.btn-next').addEventListener('click', function() {
  slideToNext('step-1', 'step-2');
});
document.querySelector('.btn-back').addEventListener('click', function() {
  slideToPrev('step-2', 'step-1');
});
```

---

## §3 Stagger — 列表元素错开进场

**效果**：列表里的元素依次出现，每个比前一个晚一点，从下方淡入滑上来。  
**典型场景**：奖品列表、卡片组、选项列表进场。

**注意**：stagger 会让元素延迟出现，只有 Gate 2 明确确认为主动效时才使用。

**HTML 约定**：
- 给每个需要错开进场的元素加 `class="stagger-item"`

```html
<img class="stagger-item" src="./assets/item-1.png" style="position:absolute; ...">
<img class="stagger-item" src="./assets/item-2.png" style="position:absolute; ...">
<img class="stagger-item" src="./assets/item-3.png" style="position:absolute; ...">
```

**CSS（写入 `<style>`）**：
```css
.stagger-item {
  opacity: 0;
  transform: translateY(14px);
  transition: opacity 0.3s ease-out, transform 0.4s cubic-bezier(0.34,1.56,0.64,1);
}
.stagger-item.in {
  opacity: 1;
  transform: none;
}
```

**JS（写入 `<script>`）**：
```js
function staggerIn(containerSelector, interval) {
  interval = interval || 80;
  var items = document.querySelectorAll(containerSelector + ' .stagger-item');
  items.forEach(function(item, i) {
    setTimeout(function() { item.classList.add('in'); }, i * interval);
  });
}

function staggerReset(containerSelector) {
  var items = document.querySelectorAll(containerSelector + ' .stagger-item');
  items.forEach(function(item) { item.classList.remove('in'); });
}
```

**调用示例**：
```js
// 切换到列表页的同时触发进场
document.querySelector('.btn-enter').addEventListener('click', function() {
  setState('page-list');
  staggerIn('#page-list', 80);
});
```

---

## §4 转盘旋转 — 抽奖转动揭晓

**效果**：点击后转盘先快速旋转再逐渐减速停在指定奖品位置。  
**典型场景**：大转盘抽奖、幸运轮盘。

**HTML 约定**：
- 转盘图片是一张完整的轮盘切图，用 `id` 标识
- 指针/箭头固定在页面上，不随转盘转动
- 转盘图片以中心点旋转（`transform-origin: center`）

```html
<img id="lucky-wheel" src="./assets/wheel.png"
     style="position:absolute; left:0; top:100px; width:375px; transform-origin:center center;">
<button class="hotspot" id="btn-spin" aria-label="开始转动"
        style="position:absolute; left:150px; top:280px; width:75px; height:75px;"></button>
```

**CSS（写入 `<style>`）**：
```css
#lucky-wheel {
  transform-origin: center center;
  will-change: transform;
}
```

**JS（写入 `<script>`）**：
```js
var _wheelCurrentDeg = 0;
var _wheelSpinning = false;

// prizeIndex: 中奖格子的索引（从 0 开始，顺时针）
// totalSegments: 转盘总格数
// onDone: 停下后的回调（可为 null）
function spinWheel(wheelId, prizeIndex, totalSegments, onDone, duration) {
  if (_wheelSpinning) return;
  _wheelSpinning = true;
  duration = duration || 2600;

  var wheel = document.getElementById(wheelId);
  var segDeg = 360 / totalSegments;
  // 指针在顶部，停在第 prizeIndex 格需要旋转到该格对准顶部
  var targetOffset = 360 - prizeIndex * segDeg - segDeg / 2;
  var extraSpins = 5 * 360;
  var totalDeg = extraSpins + targetOffset - (_wheelCurrentDeg % 360);

  _wheelCurrentDeg += totalDeg;

  wheel.style.transition = 'transform ' + duration + 'ms cubic-bezier(0.17,0.67,0.12,1)';
  wheel.style.transform  = 'rotate(' + _wheelCurrentDeg + 'deg)';

  setTimeout(function() {
    _wheelSpinning = false;
    wheel.style.transition = '';
    if (typeof onDone === 'function') onDone();
  }, duration + 50);
}
```

**调用示例**：
```js
// 6 格转盘，中奖格是第 2 格（索引从 0 开始），停下后显示结果弹窗
document.getElementById('btn-spin').addEventListener('click', function() {
  spinWheel('lucky-wheel', 2, 6, function() {
    showModal('prize-result');
  });
});
```

**注意**：如果切图里转盘有初始旋转偏移（第 0 格不在正上方），需在 `targetOffset` 上加上该偏移角度。

---

## §5 数字跳动 — 金额 / 数值滚动到目标值

**效果**：数字从起始值平滑滚动到目标值，有缓出感，像拨号盘。  
**典型场景**：奖励金额显示、积分增加、倒计时。

**重要限制**：数字必须是 DOM 文本节点（`<div>` 或 `<span>` 里的纯文字），不能是烘焙进图片的数字。如果数字在切图里，此动效无法实现，应在 Gate 2 的"无法实现动效"里注明。

**HTML 约定**：
```html
<div id="reward-amount"
     style="position:absolute; left:80px; top:320px; font-size:48px; font-weight:700; color:#fff;">
  0
</div>
```

**JS（写入 `<script>`）**：
```js
function countUp(selector, from, to, duration, suffix) {
  duration = duration || 1200;
  suffix   = suffix   || '';
  var el = document.querySelector(selector);
  var startTime = null;

  function easeOut(t) { return 1 - Math.pow(1 - t, 3); }

  function tick(now) {
    if (!startTime) startTime = now;
    var elapsed  = now - startTime;
    var progress = Math.min(elapsed / duration, 1);
    var value    = Math.round(from + (to - from) * easeOut(progress));
    el.textContent = value + suffix;
    if (progress < 1) requestAnimationFrame(tick);
  }

  requestAnimationFrame(tick);
}
```

**调用示例**：
```js
// 切换到结果页时同步触发数字滚动
document.querySelector('.btn-confirm').addEventListener('click', function() {
  setState('result-page');
  countUp('#reward-amount', 0, 888, 1200, '元');
});
```

**进阶：逐位滚动（拨盘感更强，适合强调金额的场景）**

如果需要每一位数字像老虎机一样独立滚动，HTML 结构改为多列，每列一个数字：

```html
<div id="reward-digits" style="position:absolute; ...;">
  <!-- 由 JS 动态生成 -->
</div>
```

```js
function slotCountUp(containerId, to, duration) {
  duration = duration || 1200;
  var container = document.getElementById(containerId);
  var digits = String(to).split('');
  container.innerHTML = '';
  digits.forEach(function(d, i) {
    var col = document.createElement('div');
    col.style.cssText = 'display:inline-block;overflow:hidden;height:1em;vertical-align:middle;';
    var inner = document.createElement('div');
    inner.style.cssText = 'display:flex;flex-direction:column;transition:transform ' + (duration - i * 80) + 'ms cubic-bezier(0.32,0.72,0,1);';
    for (var n = 9; n >= 0; n--) {
      var s = document.createElement('span');
      s.style.cssText = 'display:block;height:1em;line-height:1em;';
      s.textContent = n;
      inner.appendChild(s);
    }
    col.appendChild(inner);
    container.appendChild(col);
    setTimeout(function(target) {
      inner.style.transform = 'translateY(-' + ((9 - target) * 100) + '%)';
    }.bind(null, parseInt(d)), 50 + i * 80);
  });
}
```
