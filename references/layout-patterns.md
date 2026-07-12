# 大屏布局模式库

所有布局基于 **1920×1080 设计稿**,用固定像素排版,外层容器做等比缩放(方案见文末)。

## 页面骨架(所有布局共用)

```
┌──────────────────────────────────────────────┐
│  顶部标题栏 h=72px(大屏名称 + 实时时钟 + 装饰线)   │
├──────────┬──────────────────────┬──────────────┤
│          │                      │              │
│   左栏    │        中栏           │     右栏      │
│          │                      │              │
└──────────┴──────────────────────┴──────────────┘
内容区总高 = 1080 - 72 - 上下留白;栏间距统一 16px,页面四边留白 16px。
```

标题栏必备:居中主标题(28~34px,可加发光 text-shadow)、右侧实时时钟(yyyy-MM-dd HH:mm:ss 每秒刷新)、左侧可放单位名/logo 位。

## 布局 A:三栏经典(默认首选)

左 27% / 中 46% / 右 27%。适合:监控指挥、政务综合、交通一张图。

```
├── 左栏(3 个卡片竖排,高度比 1:1:1 或 1.2:1:0.8)
├── 中栏
│    ├── KPI 数字翻牌区 h≈110px(4~5 个核心指标横排)
│    ├── 主视觉区(地图 / 核心趋势图,占中栏剩余 60%+)
│    └── 底部窄条(轮播告警表 / 时间轴,可选)
└── 右栏(3 个卡片竖排)
```

## 布局 B:两栏侧重(主视觉优先)

左 70% 主视觉(大地图/全景图/视频墙位)+ 右 30% 指标栏(4 个卡片竖排)。适合:园区/工厂全景、GIS 重心场景。

## 布局 C:上下分层(汇报型)

上 40%(KPI 翻牌 + 1 个全宽趋势大图)+ 下 60%(三等分卡片 × 3)。适合:经营分析、月度汇报大屏,无地图场景。

## 布局 D:田字格(多主题并列)

2×2 四象限,每象限一个完整业务块。适合:多子系统集中监控。象限内部再做"1 个主图 + 2 个小指标"。

---

## 卡片(面板)规范

每个图表必须包在统一样式的卡片里:

```css
.panel {
  background: var(--bg-panel);
  border: 1px solid var(--border-glow);
  border-radius: 6px;
  position: relative;
  padding: 12px;
  box-shadow: inset 0 0 18px rgba(0, 212, 255, 0.06);
}
/* 四角装饰(科技感的关键,兼容性好)
   用法:卡片同一元素挂双类 <div class="panel corner-b">,
   ::before/::after 画上两角,corner-b 的伪元素画下两角 */
.panel::before, .panel::after,
.corner-b::before, .corner-b::after {
  content: ''; position: absolute; width: 14px; height: 14px;
  border-color: var(--accent); border-style: solid;
}
.panel::before    { top: -1px; left: -1px;  border-width: 2px 0 0 2px; }
.panel::after     { top: -1px; right: -1px; border-width: 2px 2px 0 0; }
.corner-b::before { bottom: -1px; left: -1px;  border-width: 0 0 2px 2px; }
.corner-b::after  { bottom: -1px; right: -1px; border-width: 0 2px 2px 0; }
```

卡片标题统一左上角,14~16px,前置一个 4px 宽的强调色短竖条。

## KPI 数字翻牌规范

- 数值 34~44px 粗体,用 `--accent` 色 + 微发光;标签 13px 用 `--text-sub`
- 单位缩小到数值的 40% 大小,跟在数值右下
- 有同比/环比时,涨跌用 ▲▼ + 语义色(注意:交通/安全场景"下降"往往是好事,箭头颜色跟语义走,不死板套红涨绿跌)
- 数字加载时做 0 → 目标值的滚动动画(1.2s,easeOut)

## 等比缩放方案(必须内置)

```js
// 1920×1080 设计稿等比缩放,居中留黑边(letterbox),LED 拼接屏/4K 通用
function fitScreen() {
  const el = document.getElementById('screen');       // 固定 1920×1080 的根容器
  const scale = Math.min(innerWidth / 1920, innerHeight / 1080);
  el.style.transform = `scale(${scale}) translate(-50%, -50%)`;
}
// 根容器 CSS 必须是:position:absolute; left:50%; top:50%; transform-origin:0 0;
// 注意:scale 与 translate 的书写顺序、transform-origin:0 0 三者配套,任何一处改动都会导致偏移
window.addEventListener('resize', fitScreen); fitScreen();
```

注意:ECharts 初始化在缩放容器内部使用设计稿像素,**不需要**再监听 resize 重绘(容器像素恒定 1920×1080),这是此方案最大的省心点。若用户要求"宽度铺满不留黑边",改为 `scaleX/scaleY` 分别拉伸,并提示图表会有轻微变形。

## 图表密度红线

- 单屏图表 6~9 个(含 KPI 区算 1 个)
- 单个卡片高度 < 220px 时禁止放带图例的饼图(挤不下),换单值仪表盘或条形 Top5
- 表格类每屏最多 1 个,且必须自动轮播滚动
