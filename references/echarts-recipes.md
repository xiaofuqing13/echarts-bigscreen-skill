# ECharts 高频图表配方

大屏出现频率最高的 7 类图表的成品配置。变量(`--accent` 等)对应所选主题,`SERIES_COLORS` 来自主题色板。所有配方基于 ECharts 5.x。

## 通用底座(每个图表都先套这个)

```js
const BASE = {
  grid: { top: 36, left: 10, right: 16, bottom: 4, containLabel: true },
  tooltip: {
    trigger: 'axis',
    backgroundColor: 'rgba(10, 26, 60, 0.9)',
    borderColor: 'rgba(0, 212, 255, 0.4)',
    textStyle: { color: '#e6f7ff', fontSize: 12 }
  },
  textStyle: { fontFamily: 'inherit' },
  legend: { textStyle: { color: '#6b93b8', fontSize: 12 }, itemWidth: 14, itemHeight: 8, top: 0, right: 0 }
};
// 类目轴/数值轴通用样式
const AXIS = (color = '#6b93b8') => ({
  axisLine: { lineStyle: { color: 'rgba(107, 147, 184, 0.35)' } },
  axisTick: { show: false },
  axisLabel: { color, fontSize: 12 },
  splitLine: { lineStyle: { color: 'rgba(107, 147, 184, 0.12)' } }
});
```

## 1. 流光渐变折线(趋势类首选)

```js
series: [{
  type: 'line', smooth: true, symbol: 'none', name: '车流量',
  lineStyle: { width: 2.5, color: '#00d4ff', shadowColor: 'rgba(0,212,255,0.6)', shadowBlur: 12 },
  areaStyle: { color: new echarts.graphic.LinearGradient(0, 0, 0, 1, [
    { offset: 0, color: 'rgba(0, 212, 255, 0.35)' },
    { offset: 1, color: 'rgba(0, 212, 255, 0.02)' }
  ]) },
  data: values
}]
```

双线对比时第二条用色板第 2 色,并把两条线的 areaStyle 透明度都降到 0.2。

## 2. 渐变圆角柱状 + 排行条形

竖柱(时间维度):

```js
series: [{
  type: 'bar', barWidth: 12, name: '事故数',
  itemStyle: {
    borderRadius: [6, 6, 0, 0],
    color: new echarts.graphic.LinearGradient(0, 0, 0, 1, [
      { offset: 0, color: '#00d4ff' }, { offset: 1, color: 'rgba(0,212,255,0.08)' }
    ])
  },
  data: values
}]
```

横向 Top N 排行(路口/门店/设备排名)——`yAxis` 用类目且 `inverse: true`,柱端显示数值:

```js
yAxis: { type: 'category', inverse: true, data: names, axisLabel: { color: '#c0d8f0' } },
series: [{
  type: 'bar', barWidth: 10,
  label: { show: true, position: 'right', color: '#00d4ff', fontWeight: 600 },
  itemStyle: { borderRadius: 5, color: new echarts.graphic.LinearGradient(1, 0, 0, 0, [
    { offset: 0, color: '#00d4ff' }, { offset: 1, color: 'rgba(0,212,255,0.06)' }
  ]) },
  data: values
}]
```

## 3. 环形占比 / 玫瑰图(结构类)

```js
series: [{
  type: 'pie', radius: ['52%', '74%'], center: ['50%', '54%'],
  label: { color: '#c0d8f0', fontSize: 12, formatter: '{b}\n{d}%' },
  labelLine: { lineStyle: { color: 'rgba(107,147,184,0.4)' } },
  itemStyle: { borderColor: '#0a1a3c', borderWidth: 2 },
  data: [{ name: '追尾', value: 35 } /* ... */]
}]
```

类别 4~6 个且差异大时改玫瑰:加 `roseType: 'radius'`,radius 改 `['18%', '72%']`。加轮播高亮动效:

```js
let cur = 0;
setInterval(() => {
  chart.dispatchAction({ type: 'downplay', seriesIndex: 0 });
  chart.dispatchAction({ type: 'highlight', seriesIndex: 0, dataIndex: cur });
  cur = (cur + 1) % data.length;
}, 2400);
```

## 4. 仪表盘(完成率/健康度)

```js
series: [{
  type: 'gauge', startAngle: 210, endAngle: -30, min: 0, max: 100,
  progress: { show: true, width: 12, itemStyle: { color: '#00d4ff' } },
  axisLine: { lineStyle: { width: 12, color: [[1, 'rgba(107,147,184,0.15)']] } },
  axisTick: { show: false }, splitLine: { show: false }, axisLabel: { show: false },
  pointer: { show: false }, anchor: { show: false },
  detail: { fontSize: 30, color: '#00d4ff', fontWeight: 700, formatter: '{value}%', offsetCenter: [0, 0] },
  title: { show: false },
  data: [{ value: 96.8 }]
}]
```

同卡片放 2~3 个小仪表盘时用 `center` 横向错开(如 `['20%','55%']`、`['50%','55%']`、`['80%','55%']`)。

## 5. 双轴柱线组合(量 + 率)

```js
yAxis: [
  { type: 'value', name: '接警量', ...AXIS() },
  { type: 'value', name: '处置率%', min: 0, max: 100, splitLine: { show: false }, ...AXIS() }
],
series: [
  { type: 'bar', name: '接警量', barWidth: 10, itemStyle: { /* 渐变同配方2 */ } , data: v1 },
  { type: 'line', name: '处置率', yAxisIndex: 1, smooth: true, symbol: 'circle', symbolSize: 6,
    lineStyle: { width: 2, color: '#ffb84d' }, itemStyle: { color: '#ffb84d' }, data: v2 }
]
```

## 6. 中国/省市地图 + 飞线(主视觉)

```js
// 地图 GeoJSON:阿里 DataV GeoAtlas(全国 100000;省市填对应 adcode)
const geo = await (await fetch('https://geo.datav.aliyun.com/areas_v3/bound/320400_full.json')).json();
echarts.registerMap('changzhou', geo);
series: [
  { type: 'map', map: 'changzhou', roam: false,
    itemStyle: { areaColor: 'rgba(16,60,120,0.5)', borderColor: '#00d4ff', borderWidth: 1 },
    emphasis: { itemStyle: { areaColor: 'rgba(0,212,255,0.35)' }, label: { color: '#fff' } },
    label: { show: true, color: '#6b93b8', fontSize: 11 } },
  { type: 'effectScatter', coordinateSystem: 'geo',
    rippleEffect: { brushType: 'stroke', scale: 3.5 },
    itemStyle: { color: '#ffb84d', shadowColor: '#ffb84d', shadowBlur: 8 },
    symbolSize: v => 6 + v[2] / 20, data: points }  // [lng, lat, value]
]
```

注意:用 `map` 系列时外层再包 `geo` 组件与散点共存更稳;**内网环境**不能 fetch 外网,改本地 JSON(见 china-deploy.md)。

## 7. 自动轮播表格(告警/事件流,纯 DOM 实现)

表格不用 ECharts,用 DOM + CSS 动画更轻:

```html
<div class="scroll-table"><ul id="alarm-list"><!-- li 由 JS 生成 --></ul></div>
```

```js
// 无缝滚动:列表复制一份接在尾部,translateY 到一半时瞬间归零
// 注意:对接真实接口时字段必须做 HTML 转义再拼 innerHTML,防 XSS
const ul = document.getElementById('alarm-list');
ul.innerHTML = rows.map(r =>
  `<li><span class="lv lv-${r.level}">${r.level}</span><span>${r.time}</span><span>${r.text}</span></li>`
).join('').repeat(2);
let y = 0;
setInterval(() => {
  if (document.hidden || !ul.scrollHeight) return;  // 后台暂停 + 防首帧除 0
  y = (y + 1) % (ul.scrollHeight / 2);
  ul.style.transform = `translateY(-${y}px)`;
}, 40);
```

行高固定 34px,奇偶行底色区分,level 徽标用语义色(红/黄/蓝)。

---

## 数据 mock 规范

- 所有 mock 数据集中放在文件顶部一个 `const MOCK = {...}` 区,图表代码只从 MOCK 取数
- 地名/路口名/设备名用真实感命名(如"武宜路-延政路口""龙江高架北段"),禁止 AAA/BBB/测试1
- 趋势数据要有形态:早晚高峰、周末回落、异常尖峰,禁止纯随机噪声
- 每个 MOCK 字段旁注释真实接口对接方式:`// TODO: GET /api/traffic/hourly → [{hour, count}]`
