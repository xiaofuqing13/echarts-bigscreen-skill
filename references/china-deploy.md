# 中国环境部署专项

大屏的主战场是政务、公安、国企、工厂——这些环境的网络和设备与开发机完全不同。用户提到 **内网 / 离线 / 信创 / 老电脑 / LED 拼接屏 / 投屏卡顿** 时读本文件。

## 1. CDN 选择(外网环境)

| 优先级 | 源 | 说明 |
|--------|-----|------|
| 主源 | `registry.npmmirror.com/echarts/5.5.1/files/dist/echarts.min.js` | 阿里 npmmirror,国内最稳 |
| 备源 | `cdn.jsdelivr.net/npm/echarts@5.5.1/dist/echarts.min.js` | 国内部分地区不稳,只做 fallback |
| 禁用 | `unpkg.com` | 国内长期不稳定,不要用 |

fallback 写法(检测全局变量,失败降级):

```html
<script src="https://registry.npmmirror.com/echarts/5.5.1/files/dist/echarts.min.js"></script>
<script>
  if (typeof echarts === 'undefined') {
    document.write('<script src="https://cdn.jsdelivr.net/npm/echarts@5.5.1/dist/echarts.min.js"><\/script>');
  }
</script>
```

## 2. 内网/完全离线部署(政务、公安、军工的常态)

交付形态从"单文件"变为"一个文件夹",结构:

```
bigscreen/
├── index.html
├── lib/echarts.min.js        ← 让用户在外网机下载后拷入
└── data/city.json            ← 地图 GeoJSON 本地化
```

- HTML 里改为 `<script src="./lib/echarts.min.js"></script>`
- 告知用户下载地址:`https://registry.npmmirror.com/echarts/5.5.1/files/dist/echarts.min.js`(浏览器直接另存为)
- 地图 JSON 在外网机打开 `https://geo.datav.aliyun.com/areas_v3/bound/{adcode}_full.json` 另存为,内网用 `fetch('./data/city.json')` 读取
- **file:// 协议下 fetch 本地 JSON 会被浏览器 CORS 拦截**。两个解法:
  - 首选:把 GeoJSON 内容直接内联进 HTML(`const GEO_JSON = {...}`),保持单文件、双击可用
  - 备选:告知用户用任意静态服务(`python -m http.server`)或部署到内网 nginx
- 字体禁止引用在线字库(Google Fonts 等一律不可用),用系统字体栈:`"Microsoft YaHei", "PingFang SC", sans-serif`

## 3. 常见 adcode 速查

全国 100000 · 北京 110000 · 上海 310000 · 广东 440000 · 江苏 320000 · 浙江 330000 · 四川 510000 · 常州 320400 · 苏州 320500 · 深圳 440300 · 成都 510100。区县级在 GeoAtlas 站内查询(geo.datav.aliyun.com)。

## 4. 老旧浏览器与信创环境

政务单位常见:Win7 + 老 Chrome(≤80)、360 安全浏览器兼容模式、信创环境(麒麟 OS + 奇安信/统信浏览器,多为 Chromium 内核但版本旧)。

- ECharts 5.x 支持到 Chrome 51+,一般安全;但 **JS 语法要保守**:可用 `const/let/箭头函数/模板串`,避免可选链 `?.`、空值合并 `??`、`Array.at()`(Chrome 80 不支持后三者)
- CSS 避免 `aspect-ratio`、容器查询、`:has()`;渐变、transform、flex 安全
- 若明确是 IE(极少但存在):直接告知需降级 ECharts 4.9 + 大幅简化,建议先确认真实浏览器版本再动工
- 360 浏览器提示用户切"极速模式"(Chromium 内核),兼容模式=IE 内核

## 5. LED 拼接屏与非标分辨率

- 先问物理拼接分辨率(如 3×2 块 1080p 拼成 5760×2160)。等比缩放方案天然支持,但**设计稿比例应改为与目标一致**(如 8:3 超宽屏按 3840×1440 出设计稿,不要硬套 16:9)
- 超宽屏布局:改为"左中右+再右"四栏,或中间地图 + 两侧对称三卡片
- LED 屏色彩偏艳、对比度高:底色避免大面积纯亮色,发光效果适度降低(shadowBlur 减半),细字号整体 +2px(LED 点距下小字发虚)
- 拼接缝规避:关键数字和标题不要压在屏幕 1/2、1/3 分界线上

## 6. 性能红线(大屏要 7×24 小时跑)

- 所有 `setInterval` 集中管理,标签页隐藏时暂停:回调开头判断 `if (document.hidden) return;`,或监听 `document.addEventListener('visibilitychange', ...)` 统一启停
- 单屏 ECharts 实例 ≤ 10 个;地图 effectScatter 点位 ≤ 200 个
- 长期运行防内存泄漏:定时刷新数据用 `chart.setOption(newOption)` 增量更新,禁止销毁重建实例;每日凌晨 `location.reload()` 一次是工程上最稳的兜底
- 轮播动画用 CSS transform(GPU 合成),禁止 JS 改 top/left
