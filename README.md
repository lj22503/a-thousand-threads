# 寸心万绪 · A Thousand Threads

> 东方极简水墨写作资源站与 Agent 编排提示词 · 记下当时为何落笔的那一点微光。

![status](https://img.shields.io/badge/edition-v5%20%E6%9E%81%E7%AE%80%E6%B0%B4%E5%A2%A8%E7%89%88-111110?style=flat-square)
![license](https://img.shields.io/badge/license-static%20web-A62C22?style=flat-square)

## 中文简介

**寸心万绪**是一座单文件、零后端依赖的中文写作资源站与 Agent 编排工作台。它不试图替人写完所有文字，而是守住落笔前那一点真实的微光——把口播原话、零碎念头与经过核验的编辑器、MCP 工具、写作 Skills 和经典规范收拢在一张温暖素宣的纸面上。

### 核心板块
- **`01 灵感与范本`**：东方水墨分栏 Hero + 10 组「口播原话 ⇄ 成稿」对照样本（支持一键复制提示词 / 送入作品卡）+ 15 个精选阅读源与经典博客。
- **`02 初心试写`**：原话与「此刻为何想写」输入框、3 个预设、浏览器 Web Speech API 语音输入、**仅内存保存（零 `localStorage` / `sessionStorage`）** 的 BYOK 接口抽屉（OpenAI 兼容 / DeepSeek / Gemini）与 5 种即时体裁标签页。
- **`03 工具与原子`**：38 个已核验的富文本/Markdown 编辑器、MCP 审校、语音转写、排版发布与本地写作工具，附 4 条折叠避坑注记。
- **`04 流派与 Skills`**：21 个已核验写作 Skills（突出置顶 [`lj22503/diaolong-skill`](https://github.com/lj22503/diaolong-skill)），附可复制安装命令。
- **`05 经典规范`**：13 部经典写作风格指南、排版规范与叙事框架速查表。
- **`06 作品卡导出`**：纯前端 Canvas 2D PNG 导出器，支持 `2.35:1` / `16:9` / `3:4` 比例、`素宣` / `松烟` / `墨灰` 主题、可选初念脚注与朱砂印章。
- **`07 Agent SKILL.md`**：内置完整中文编排法度，支持一键复制或下载 `SKILL.md`。

### 本地预览
直接用浏览器打开 `index.html`，或在仓库根目录运行任意静态服务：

```bash
python3 -m http.server 8080
# 访问 http://localhost:8080
```

### 在 Agent 工具中挂载 `SKILL.md`
- **Claude Code**：将 `SKILL.md` 放入 `~/.claude/skills/a-thousand-threads/SKILL.md`（或项目级 `.claude/skills/a-thousand-threads/SKILL.md`）。
- **Cursor**：将 `SKILL.md` 内容作为规则文件复制到 `.cursor/rules/a-thousand-threads.mdc`（或项目根目录的规则配置中）。
- **Codex / 其他 Agent**：将 `SKILL.md` 加入系统提示词或工作区 `AGENTS.md` 引用路径即可。

---

## English Overview

**A Thousand Threads (寸心万绪)** is a single-file, zero-backend editorial writing resource hub and Agent orchestration prompt built with an Eastern minimalist sumi-ink aesthetic (`#F4F2EC` Xuan paper, `#111110` deep ink, `#A62C22` vermilion seal).

### Philosophy
*Preserve the faint spark of why you picked up the pen in the first place.* Instead of overwriting human voice with polished AI clichés, the app and its accompanying `SKILL.md` keep the writer's raw intent, default to lightweight forms, route to verified open-source tools/skills, and present one recommended draft alongside two alternative forms so the writer stays in control.

### Key Modules
1. **Inspiration & Specimens**: Split editorial hero with procedural sumi-ink artwork, 10 spoken-note → draft contrast cards (copy prompt & send to card), and verified reading sources.
2. **Drafting Desk (Zero Persistence)**: Thought & mood capture, 3 presets, Web Speech API dictation, strictly **in-memory** BYOK drawer (OpenAI-compatible / DeepSeek / Gemini — **zero** `localStorage`/`sessionStorage`), and 5 live form tabs.
3. **Tools & Atoms**: 38 verified editors, MCP servers, ASR tools, clippers, publishers, and writing apps + 4-item landmine note.
4. **Styles & Skills**: 21 verified writing skills highlighting [`lj22503/diaolong-skill`](https://github.com/lj22503/diaolong-skill) with copyable commands.
5. **Classic Guides**: 13 verified style guides and narrative frameworks.
6. **Card Exporter**: Client-side Canvas 2D PNG generator (`2.35:1`, `16:9`, `3:4`; `素宣`, `松烟`, `墨灰`; optional intent footnote & vermilion seal).
7. **Agent `SKILL.md`**: Built-in Chinese orchestration prompt with copy & download controls.

### Local Preview & GitHub Pages
Open `index.html` directly in any modern browser, or serve locally with `python3 -m http.server 8080`. To deploy automatically on GitHub, enable **Settings → Pages → Source: GitHub Actions**.

### Credits & Attribution
All external resources linked inside `index.html` and `SKILL.md` point to their original verified open-source repositories, publications, and classic references, including [`lj22503/diaolong-skill`](https://github.com/lj22503/diaolong-skill), [`ueberdosis/tiptap`](https://github.com/ueberdosis/tiptap), [`Milkdown/milkdown`](https://github.com/Milkdown/milkdown), [`vanessa219/vditor`](https://github.com/vanessa219/vditor), [`sparanoid/chinese-copywriting-guidelines`](https://github.com/sparanoid/chinese-copywriting-guidelines), [`KKKKhazix/human-writing`](https://github.com/KKKKhazix/human-writing), [`conorbronsdon/avoid-ai-writing`](https://github.com/conorbronsdon/avoid-ai-writing), and the other verified projects indexed in the site.
