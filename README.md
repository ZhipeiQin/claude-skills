# claude-skills

我自用的 Claude Code / Claude Desktop skills 合集。目前收录一个：`robby-muller`，一套把照片按罗比·穆勒（Robby Müller）摄影语言重新打光生图的规则。

A collection of personal Claude Code / Claude Desktop skills. Currently one: `robby-muller`, a rule set that re-lights and re-photographs images in the cinematographic language of Robby Müller.

---

## 这是什么 / What this is

**中文**

Robby Müller 是《德州巴黎》《地球之夜》《不法之徒》《神秘列车》《离魂异客》的摄影师。他的画面有一个很硬的共同点：光必须来自画面里真实存在的东西（路灯、霓虹、车灯、电视、门缝），照不到的地方就让它彻底黑掉，不补光。

这个 skill 把那套语法写成了模型能执行的指令。目的很直接：让 AI 生图不要再输出那种「四面都亮、没有影子、颜色像刷上去的」海报感画面，而是有具名光源、有真实暗部、有两个色温对撞的电影画面。

**English**

Robby Müller shot *Paris, Texas*, *Night on Earth*, *Down by Law*, *Mystery Train* and *Dead Man*. His frames share one hard rule: light must come from something that actually exists inside the picture (a street lamp, a neon sign, a headlight, a television, a doorway), and whatever that source does not reach is allowed to go completely black. No fill.

This skill turns that grammar into instructions an image model can execute. The point is to stop generating flat, evenly lit, shadowless poster images, and to get frames with a named light source, real shadow density, and two color temperatures colliding.

---

## 仓库结构 / Repository layout

```
claude-skills/
└── skills/
    └── robby-muller/
        └── SKILL.md
```

---

## 安装 / Install

**中文**

把 `skills/robby-muller` 整个目录复制到 Claude 的 skills 目录下：

- macOS / Linux: `~/.claude/skills/`
- Windows: `C:\Users\<你的用户名>\.claude\skills\`

复制完重开一个会话，skill 会被自动扫描到。

**English**

Copy the whole `skills/robby-muller` directory into your Claude skills folder:

- macOS / Linux: `~/.claude/skills/`
- Windows: `C:\Users\<you>\.claude\skills\`

Start a new session afterwards. Skills are scanned at startup.

```bash
git clone https://github.com/ZhipeiQin/claude-skills.git
cp -r claude-skills/skills/robby-muller ~/.claude/skills/
```

---

## 用法 / Usage

**中文**

对着一张照片直接说：

> 用 robby-muller 处理这张图

就会直接出图，不用再复述风格。分辨率、模型档位（2K + quality）已经写死在 skill 里，不用每次再提。

如果结果又变回平涂色块没有影子，回一句「没有光源」，它会按 SKILL.md 第 13 节的质量门重做。

**English**

Point it at a photograph and say:

> Use robby-muller on this image

It generates directly. Resolution and model tier (2K + quality) are baked into the skill, no need to restate them. If a result comes back flat and shadowless, say "no light source" and it will regenerate against the quality gate in section 13 of SKILL.md.

---

## 依赖 / Requirements

**中文**

- 一个能生图的 MCP server，工具名为 `generate_image`。我用的是 `mcp-image`，后端走 Gemini 的 `gemini-3-pro-image`。
- 该后端需要开通付费 API。如果报 `429 RESOURCE_EXHAUSTED` 且 `limit: 0`，那不是限流，是项目没开 billing，去 https://aistudio.google.com/apikey 里的 Set up billing 开通即可，API key 不用重新生成。

**English**

- Any image MCP server exposing a `generate_image` tool. I use `mcp-image` backed by Gemini `gemini-3-pro-image`.
- That backend needs billing enabled. A `429 RESOURCE_EXHAUSTED` with `limit: 0` is not rate limiting, it means the project has no Cloud Billing. Enable it at https://aistudio.google.com/apikey under "Set up billing". The API key does not need to be regenerated.

---

## 设计要点 / Design notes

**中文**

1. **画面里每一处光都必须来自画面里真实存在的东西。** prompt 里要点名光源在哪、什么颜色、照不到哪儿。不点名，模型默认给你均匀布光。
2. **让黑的地方彻底黑。** 不是深灰，是黑。半张脸没了就不要救回来。
3. **一个画面里两个色温。** 钠灯琥珀 × 夜蓝、钨丝橙 × 玻璃外的冷蓝、红霓虹 × 绿荧光。
4. **两种调度二选一。** 《德州巴黎》式：大空间里一个小人。《地球之夜》式：近景半张脸，背后塌成黑。
5. **流动感靠节奏，不靠模糊。** 光从脸上滑过、明暗带向纵深重复、水面或湿沥青上的长条反光。

**English**

1. **Every light in the frame must come from a thing that exists in the frame.** Name it, place it, color it, and say what it fails to reach. An unnamed source defaults to flat illumination.
2. **Let the blacks go black.** Not dark grey. Black. If half a face is gone, do not recover it.
3. **Two color temperatures in one frame.** Sodium amber against night blue, tungsten interior against cold blue through glass, red neon against green fluorescent.
4. **Pick one of two staging modes.** *Paris, Texas*: one small figure in a large space. *Night on Earth*: a half-lit face at close range with the space behind it collapsing into black.
5. **Flow comes from rhythm, not from blur.** Light sliding across a face, bands of light and shadow repeating into depth, a long smear of reflected light on water or wet asphalt.

完整规则见 `skills/robby-muller/SKILL.md`。/ Full rules in `skills/robby-muller/SKILL.md`.

---

## 和其他 skill 叠加 / Composing with other skills

**中文**

这个 skill 只管**怎么打光、怎么拍**，不管**画面里有什么**。所以它可以叠在任何一个负责构图和内容的 skill 上面，两个一起加载即可。SKILL.md 第 12 节给了一张冲突对照表，把「平涂色块、无光源、均匀照明」这类要求翻译成「有落差的受光色块、一个具名实体光源、有暗面的硬光」。

我自己是和一个叫 `reality-restaged` 的构图 skill 一起用的（那个不在本仓库里）：结构听前者的，光影听这个的。

**English**

This skill governs **how a frame is lit and shot**, never **what is in it**. It layers on top of any skill that handles composition and content. Section 12 of SKILL.md carries a conflict table that translates requirements like "flat matte color field, no visible light source, even illumination" into "lit color field that falls off at the edges, one named practical source, hard directional light with an unlit side".

I use it alongside a composition skill called `reality-restaged`, which is not included in this repository. Structure follows that one, light follows this one.

---

## 许可 / License

MIT。见 `LICENSE`。/ MIT, see `LICENSE`.

这是一套摄影语法的文字描述，不是任何影片的素材。片名与摄影师姓名仅作为风格参照出现。

This is a written description of a photographic grammar, not material from any film. Film titles and the cinematographer's name appear as stylistic reference only.
