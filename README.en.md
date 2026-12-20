<div align="center">

# DrawOffer Skills

**Evidence-based Resume & Job-Search Agent Skills for Claude Code, Cursor, Codex, and Antigravity**

Fact-only editing: built strictly from your real experience, zero fabricated numbers, every edit confirmed by you.

<p>
  <a href="./LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-3f6fd8?style=flat-square"></a>
  <a href="https://www.drawoffer.com"><img alt="DrawOffer" src="https://img.shields.io/badge/Try%20Online-drawoffer.com-3f6fd8?style=flat-square"></a>
</p>

<p>
  <a href="https://www.drawoffer.com"><strong>Website</strong></a> ·
  <a href="#installation">Installation</a> ·
  <a href="#skills">Skills</a> ·
  <a href="./README.md">中文</a>
</p>

</div>

---

15 production-tested Agent Skills distilled from [DrawOffer](https://www.drawoffer.com), covering resume diagnosis, STAR rewriting, professional skills & summary writing, material-backed drafting, translation, real-interview question-by-question review, career planning, and DrawOffer MCP/CLI workspace orchestration.

## Installation

### Claude Code

```text
/plugin marketplace add DrawOffer/drawoffer-skills
/plugin install drawoffer@drawoffer-skills
```

### Cursor / Codex / Antigravity / Other Agents

```bash
git clone https://github.com/DrawOffer/drawoffer-skills.git
cp -r drawoffer-skills/skills/* ~/.agents/skills/
```

## Skills

| Category | Skills |
|---|---|
| **Workspace** | `drawoffer-workspace` (orchestrates `drawoffer-mcp` / `drawoffer-cli` with resume & interview skills) |
| **Analysis** | `resume-diagnosis`, `resume-evidence-method` |
| **Editing & Writing** | `resume-edit-workflow`, `resume-edit-local`, `resume-edit-entry-star`, `resume-skills-writing`, `resume-profile-writing`, `resume-generate-from-materials`, `resume-guided-creation`, `resume-translation`, `resume-title-generator` |
| **Interviews & Career** | `interview-guide`, `interview-review-analysis`, `career-planning` |

## Related Projects

- [drawoffer-mcp](https://github.com/DrawOffer/drawoffer-mcp): MCP Server for DrawOffer resumes, jobs, applications, interviews, datasets, and career memory
- [drawoffer-cli](https://github.com/DrawOffer/drawoffer-cli): Command-line interface for DrawOffer (human-readable & `--json`)
- [drawoffer-chinese-resume-templates](https://github.com/DrawOffer/drawoffer-chinese-resume-templates): 57 free Chinese resume templates

## License

[MIT](./LICENSE) © 2026 DrawOffer
