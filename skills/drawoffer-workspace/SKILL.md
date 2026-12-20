---
name: drawoffer-workspace
description: 通过 drawoffer-mcp 或 drawoffer-cli 连接你在 DrawOffer 职绘中的真实数据（简历、岗位 JD、投递进度、面试排期与复盘、资料集、模拟面试与长期求职记忆），自动组合对应的简历诊断、改写、面试准备与复盘 Skill 完成端到端求职任务。用户说"读一下我的 DrawOffer 简历""看看我最近的投递和面试""结合我在 DrawOffer 的记录准备明天面试"时使用。
license: MIT
metadata:
  source: https://github.com/DrawOffer/drawoffer-skills
  homepage: https://www.drawoffer.com
---

# DrawOffer 工作区联动

当用户的 AI 工具已接入 [drawoffer-mcp](https://github.com/DrawOffer/drawoffer-mcp) 或安装了 [drawoffer-cli](https://github.com/DrawOffer/drawoffer-cli) 时，本 Skill 负责先拉取用户在 DrawOffer 中的真实上下文，再按任务路由到对应的专业 Skill。

## 数据获取优先级

1. **优先使用 `drawoffer-mcp` 工具**（如果当前会话已注册 `list_resumes`、`get_resume`、`list_jobs`、`list_applications`、`list_interviews`、`list_datasets`、`list_mock_interviews`、`get_memory_overview` 等工具）。
2. **其次使用 `drawoffer-cli`**（通过终端执行 `drawoffer ... --json`，适合命令行 Agent 或脚本工作流）。
3. **两者都未配置时**：提示用户只需创建一把 DrawOffer API Key（官网「账号 → API Key」），运行 `npx drawoffer-cli auth login` 或配置 `drawoffer-mcp` 即可接入；同时仍可请用户直接粘贴简历/JD 继续完成当前任务。

## 常见端到端工作流

### 1. 按已保存的岗位 JD 诊断并改简历
1. 调用 `list_resumes` / `drawoffer resumes list --json` 与 `list_jobs` / `drawoffer jobs list --json` 定位目标简历与岗位。
2. 调用 `get_resume` 和 `get_job` 拉取完整 Markdown 正文与 JD；如有补充项目文档，调用 `list_datasets` + `get_dataset`。
3. 遵循 [简历诊断](../resume-diagnosis/SKILL.md) 输出匹配诊断，再用 [经历 STAR 优化](../resume-edit-entry-star/SKILL.md) 或 [局部润色](../resume-edit-local/SKILL.md) 给出逐条待确认改写方案。

### 2. 面试前针对性准备
1. 调用 `list_interviews` 找到即将到来的面试排期，并用 `get_interview` 获取准备笔记与清单。
2. 拉取关联的简历（`get_resume`）、岗位（`get_job`）、过往面试复盘或模拟面试（`list_mock_interviews` + `get_mock_interview`），以及长期求职记忆薄弱点（`get_memory_overview`）。
3. 遵循 [面试准备与复盘](../interview-guide/SKILL.md) 生成针对该场面试的追问预测、薄弱点提醒与 STAR 回答骨架。

### 3. 面试后复盘与进度跟进
1. 读取最新面试详情（`get_interview`）或用户提供的逐字稿，遵循 [真实面试逐题复盘](../interview-review-analysis/SKILL.md) 做深度分析。
2. 如用户明确要求更新投递状态或推进到下一轮，在用户确认后调用 `update_application` 或 `add_application_stage`（需要读写权限 Key）。

### 4. 求职管道巡检（每周复盘）
1. 调用 `list_applications(scope="active")` 和 `list_interviews` 梳理当前全部进行中投递、长期停留在筛选中的岗位、近期面试安排。
2. 结合 `get_memory_overview` 总结近期高频暴露的能力短板，给出下周行动优先级。

## 安全与写入确认

- 所有只读查询可直接按需调用；不要把 API Key 打印在回复中。
- 涉及写入操作（`create_job`、`create_application`、`update_application`、`add_application_stage`）前，必须先向用户复述即将写入的公司、岗位、阶段或备注内容，获得明确确认后再执行。
