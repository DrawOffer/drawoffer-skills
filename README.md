<div align="center">

# DrawOffer Skills

**简历与求职 Agent Skills · 诊断、改写、技能与简介写作、生成、翻译、面试复盘与工作区联动**

基于事实写简历：只用你的真实经历，不编造数字和职责，每处修改先给你确认。

<p>
  <a href="./LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-3f6fd8?style=flat-square"></a>
  <a href="https://www.drawoffer.com"><img alt="DrawOffer 职绘" src="https://img.shields.io/badge/在线体验-drawoffer.com-3f6fd8?style=flat-square"></a>
</p>

<p>
  <a href="https://www.drawoffer.com"><strong>在线体验</strong></a> ·
  <a href="#安装">安装</a> ·
  <a href="#skills-一览">Skills 一览</a> ·
  <a href="#搭配-mcp-与-cli-使用">搭配 MCP / CLI</a> ·
  <a href="./README.en.md">English</a>
</p>

</div>

---

这是 [DrawOffer 职绘](https://www.drawoffer.com) 在产品中持续打磨的简历与求职方法论，整理成 **15 个**可直接装进 Claude Code、Cursor、Codex、Antigravity 等 AI 助手的 Agent Skills。装好后，对 AI 说「帮我看看简历」「这段实习按 STAR 改一下」「帮我复盘这场面试」，它会按对应的方法执行。

所有 Skill 共用一套 [简历证据方法](./skills/resume-evidence-method/SKILL.md)：

- **只用事实**：结论只建立在简历原文、你提供的岗位描述与资料、你在对话里补充的事实上。
- **不编造**：不替你补公司业务、团队规模、技术细节或数字；没有数据就写可核实的交付物。
- **不升级职责**：参与、协助不会被改成主导、负责。
- **书面客观语体**：不用大白话，也不用「赋能、显著提升」等空话。
- **先确认再改**：每处修改都附原文位置和理由，你确认后才算改动。

## 安装

### Claude Code（推荐）

在 Claude Code 里依次运行：

```text
/plugin marketplace add DrawOffer/drawoffer-skills
/plugin install drawoffer@drawoffer-skills
```

装好后可以直接用自然语言触发，也可以用 `/drawoffer:resume-diagnosis` 等命令手动调用。

### Cursor / Codex / Antigravity 及通用 Agent Skills

克隆仓库后，将 `skills/` 复制到对应工具的技能目录（例如 `~/.claude/skills/`、`~/.agents/skills/` 或项目内 `.agents/skills/`）：

```bash
git clone https://github.com/DrawOffer/drawoffer-skills.git
cp -r drawoffer-skills/skills/* ~/.agents/skills/
```

如果只需要其中几个，建议连同基础规则 `resume-evidence-method` 一起复制。

### 其他 AI 助手

每个 `SKILL.md` 都是标准 Markdown，只使用通用的 `name`、`description`、`license`、`metadata` 字段。不支持 Skills 的工具，可以把正文直接作为系统提示词使用。

## Skills 一览

### 工作区联动

| Skill | 做什么 | 这样说就会触发 |
|---|---|---|
| [drawoffer-workspace](./skills/drawoffer-workspace/SKILL.md) | 联动 `drawoffer-mcp` / `drawoffer-cli` 读取你的简历、JD、投递、面试与长期记忆，串联后续专业 Skill | "读一下我的 DrawOffer 简历""结合我的投递记录准备明天面试" |

### 分析与诊断

| Skill | 做什么 | 这样说就会触发 |
|---|---|---|
| [resume-diagnosis](./skills/resume-diagnosis/SKILL.md) | 以招聘方和面试官视角分析简历：整体诊断、单段深挖、JD 匹配、结构审查、片段评价 | "帮我看看简历""和这个岗位匹配吗" |
| [resume-evidence-method](./skills/resume-evidence-method/SKILL.md) | 所有 Skill 共用的证据规则、六级问题优先级与书面语体规范 | "这样写会不会夸大""怎么量化" |

### 修改与生成

| Skill | 做什么 | 这样说就会触发 |
|---|---|---|
| [resume-edit-workflow](./skills/resume-edit-workflow/SKILL.md) | 判断该用哪种修改方式，控制改动范围 | "改一下简历""优化这段" |
| [resume-edit-local](./skills/resume-edit-local/SKILL.md) | 润色一个字段、一条 bullet 或一句话 | "润色这句""改得专业一点" |
| [resume-edit-entry-star](./skills/resume-edit-entry-star/SKILL.md) | 按 STAR 重组一整段经历（整段交代 S/T，每条聚焦 A+R） | "这段实习按 STAR 改一下" |
| [resume-skills-writing](./skills/resume-skills-writing/SKILL.md) | 按技能写作十二条梳理「专业技能」：按方向分层、写具体知识点、去空话 | "帮我改一下专业技能""技术栈怎么写" |
| [resume-profile-writing](./skills/resume-profile-writing/SKILL.md) | 按个人简介四条撰写 40–150 字开篇简介：定位身份、挑最强证据、去套话 | "帮我写个人简介""自我评价怎么写" |
| [resume-generate-from-materials](./skills/resume-generate-from-materials/SKILL.md) | 根据你提供的资料新写一段经历 | "把这个项目写进简历" |
| [resume-guided-creation](./skills/resume-guided-creation/SKILL.md) | 带第一次写简历的学生从零写出第一版 | "我没写过简历""应届生简历怎么写" |
| [resume-translation](./skills/resume-translation/SKILL.md) | 整份简历忠实翻译，保留原稿 | "把简历翻译成英文" |
| [resume-title-generator](./skills/resume-title-generator/SKILL.md) | 给简历起可辨识的标题 | "这份简历叫什么好" |

### 面试与规划

| Skill | 做什么 | 这样说就会触发 |
|---|---|---|
| [interview-guide](./skills/interview-guide/SKILL.md) | 面试准备：拆解岗位能力点、追问链预测、STAR 回答骨架、反问清单 | "帮我准备面试""面试官会问什么" |
| [interview-review-analysis](./skills/interview-review-analysis/SKILL.md) | 真实面试逐题深度复盘：要点命中、L1–L5 深度阶梯、事实核验与 7 天补强计划 | "帮我复盘这场面试""看看我答得怎么样" |
| [career-planning](./skills/career-planning/SKILL.md) | 职业方向、能力差距和 2–4 周行动计划 | "我适合做什么""想转行到 X" |

## 搭配 MCP 与 CLI 使用

想让 AI 直接读取你在 DrawOffer 里的真实简历、岗位 JD、投递进度、面试复盘与长期记忆，无需手动复制粘贴：

- **MCP Server**：[drawoffer-mcp](https://github.com/DrawOffer/drawoffer-mcp) —— 在 Claude Code、Claude Desktop、Cursor 中直接调用工具与 Prompt。
- **命令行工具**：[drawoffer-cli](https://github.com/DrawOffer/drawoffer-cli) —— 终端管理求职数据，支持 `--json` 供脚本与命令行 Agent 调用，并与 MCP 共享本地登录凭据。

## 更多 DrawOffer 开源项目

- [drawoffer-mcp](https://github.com/DrawOffer/drawoffer-mcp)：DrawOffer 职绘 MCP Server
- [drawoffer-cli](https://github.com/DrawOffer/drawoffer-cli)：DrawOffer 职绘命令行工具
- [drawoffer-prompts](https://github.com/DrawOffer/drawoffer-prompts)：复制即用的求职提示词
- [drawoffer-chinese-resume-templates](https://github.com/DrawOffer/drawoffer-chinese-resume-templates)：57 套免费中文简历模板

## 许可证

[MIT](./LICENSE) © 2026 DrawOffer
