<div align="center">

# echarts-bigscreen-skill

**The dashboard your boss asked for, generated from one sentence.**

An AI agent skill (Claude Code Skill) that generates production-ready **data visualization big-screen dashboards** with ECharts: single-file HTML, dark sci-fi styling, 1920×1080 auto-scaling, and offline/intranet deployment support.

English · [简体中文](./README.md)

</div>

---

> 🖼️ Preview: open [`examples/traffic-monitor.html`](./examples/traffic-monitor.html) in a browser to see a complete traffic-monitoring dashboard with map, glowing line charts, rose chart, gauges, and a scrolling alert feed.

## What is this

Install this skill into Claude Code / Cursor / Codex, then just say:

> "Build me a factory energy monitoring dashboard"

The AI follows a veteran dataviz engineer's playbook: it picks a cohesive color theme, applies a 3-column grid layout, uses battle-tested ECharts recipes, and ships a **single HTML file** that scales perfectly onto any LED wall. No build tools, no npm.

Without the skill, AI-generated dashboards look like white-background admin reports: random colors, broken scaling, unreliable CDNs. This skill encodes real-world big-screen engineering rules, including deployment quirks for **restricted/offline networks**, as instructions an AI can execute.

## Quick start (Claude Code)

```bash
git clone https://github.com/xiaofuqing13/echarts-bigscreen-skill.git ~/.claude/skills/echarts-bigscreen
```

Then: `"Build a highway toll-station operations dashboard, dark sci-fi style"`

For Cursor / Codex / Windsurf: drop this folder into your project and reference `SKILL.md` in your prompt. The skill is pure Markdown, so any file-reading AI coding tool can follow it.

## Features

- 🎨 6 curated dark themes (gov blue, emerald, purple, alert red-gold, finance gold, CN red) as CSS variables + ECharts palettes
- 📐 4 layout systems on a 1920×1080 design grid with tech-corner panel styling
- 📊 7 chart recipes: glowing gradient lines, gradient bars, animated rose chart, mini gauges, dual-axis combos, map scatter effects, seamless scrolling tables
- 🖥️ Proportional `transform: scale()` fitting for 1080p monitors, 4K walls, and LED video walls
- 🌐 Offline/intranet deployment guide (local ECharts bundle, local GeoJSON, file:// CORS workarounds, legacy browser syntax limits)
- 📦 Single-file HTML deliverable: double-click and present

## License

[MIT](./LICENSE) © xiaofuqing13
