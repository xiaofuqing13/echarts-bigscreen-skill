# 大屏配色主题库

六套经过实战验证的大屏主题。每套给出 CSS 变量与 ECharts 系列色板,生成时直接整套取用,**禁止跨主题混搭**。

## 使用方式

把选中主题的变量块放入 `:root`,ECharts 全局用 `color: SERIES_COLORS` 注入系列色板,文字颜色统一引用变量。

---

## 1. 深海蓝(默认 · 政务/交通/公安)

最通用的大屏主题,深蓝底 + 青蓝发光,领导接受度最高。

```css
:root {
  --bg-main: #0a1a3c;          /* 页面底色 */
  --bg-panel: rgba(16, 40, 84, 0.55);  /* 卡片底 */
  --border-glow: #1e5d8f;      /* 卡片描边 */
  --text-title: #e6f7ff;       /* 标题文字 */
  --text-main: #c0d8f0;        /* 正文文字 */
  --text-sub: #6b93b8;         /* 次要文字/轴标签 */
  --accent: #00d4ff;           /* 强调色(数字翻牌/高亮) */
  --accent-warn: #ffb84d;      /* 告警黄 */
  --accent-danger: #ff5f5f;    /* 危险红 */
}
```

```js
const SERIES_COLORS = ['#00d4ff', '#3a7bd5', '#00f2a9', '#ffb84d', '#8f7bff', '#ff7f9e'];
```

渐变主料:`rgba(0,212,255,0.85) → rgba(0,212,255,0.05)`。方向:竖柱/面积图从上到下 `(0,0,0,1)`;横向条形从柱端到起点 `(1,0,0,0)`。

## 2. 翡翠青(环保/农业/能源)

```css
:root {
  --bg-main: #04211c; --bg-panel: rgba(10, 51, 43, 0.55);
  --border-glow: #14655a; --text-title: #e8fff8;
  --text-main: #bfe8dc; --text-sub: #5f9a8c;
  --accent: #00e5a0; --accent-warn: #ffd166; --accent-danger: #ff6b6b;
}
```

```js
const SERIES_COLORS = ['#00e5a0', '#2ec4b6', '#8ce99a', '#ffd166', '#4cc9f0', '#b5e48c'];
```

## 3. 暗夜紫(科技/AI/互联网)

```css
:root {
  --bg-main: #12082e; --bg-panel: rgba(38, 20, 74, 0.55);
  --border-glow: #5b3fa8; --text-title: #f3edff;
  --text-main: #cfc2ee; --text-sub: #8a76b8;
  --accent: #a06bff; --accent-warn: #ffb84d; --accent-danger: #ff5f8f;
}
```

```js
const SERIES_COLORS = ['#a06bff', '#5e60ce', '#00d4ff', '#f72585', '#4cc9f0', '#ffd166'];
```

## 4. 曜石红金(应急/消防/告警指挥)

```css
:root {
  --bg-main: #1a0e0a; --bg-panel: rgba(58, 26, 18, 0.55);
  --border-glow: #8a3f2a; --text-title: #fff2e6;
  --text-main: #f0cfc0; --text-sub: #b8846b;
  --accent: #ff8c42; --accent-warn: #ffd166; --accent-danger: #ff3b3b;
}
```

```js
const SERIES_COLORS = ['#ff8c42', '#ff3b3b', '#ffd166', '#ff7f9e', '#e85d75', '#c9a227'];
```

## 5. 墨黑鎏金(金融/证券/高端商业)

```css
:root {
  --bg-main: #0d0d10; --bg-panel: rgba(30, 30, 38, 0.6);
  --border-glow: #6b5b2a; --text-title: #f7f3e8;
  --text-main: #d8d0bc; --text-sub: #8f876f;
  --accent: #e8c66b; --accent-warn: #ff9f43; --accent-danger: #ee5253;
}
```

```js
const SERIES_COLORS = ['#e8c66b', '#c9a227', '#f5e6b8', '#8f7bff', '#00d4ff', '#ff9f43'];
```

## 6. 中国红(党建/政务红色主题)

```css
:root {
  --bg-main: #2b0a0a; --bg-panel: rgba(74, 18, 18, 0.55);
  --border-glow: #a83232; --text-title: #fff5e6;
  --text-main: #f5d5c0; --text-sub: #c08a6b;
  --accent: #ffd166; --accent-warn: #ff9f43; --accent-danger: #ff3b3b;
}
```

```js
const SERIES_COLORS = ['#ffd166', '#ff6b6b', '#f5e6b8', '#ff9f43', '#e85d75', '#ffe8a3'];
```

---

## 通用禁忌

- 禁止纯黑 `#000` 底色(LED 屏上会糊成一片),底色必须带色相
- 禁止纯白 `#fff` 大面积文字,用主题的 `--text-title`(带轻微色温)
- 同屏系列色不超过 6 种;饼图超过 6 类合并为"其他"
- 告警红/黄只用于真正的告警语义,不做装饰色
- 渐变只在同色相内做明暗渐变,禁止彩虹渐变
