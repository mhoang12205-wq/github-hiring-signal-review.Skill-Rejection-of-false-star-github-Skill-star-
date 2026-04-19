\# GitHub Hiring Signal Review



\[中文](#中文说明) | \[English](#english)



A Codex skill for assessing whether a candidate GitHub repository is actually credible hiring evidence.



It helps interviewers and hiring teams answer four questions:



\- Does this repo show real engineering value?

\- Did the candidate likely contribute in depth?

\- Do their claims match public evidence?

\- What should be verified in interview?



This is not an AI detector.

This is not a plagiarism adjudication tool.

It is a hiring-risk review workflow based on public evidence.



\## English



\### What It Does



GitHub Hiring Signal Review helps interviewers and hiring teams evaluate whether a candidate’s showcase repository should be treated as a strong hiring signal.



It focuses on:



\- repository engineering value

\- likely contribution depth

\- claim consistency

\- interview verification risk



\### Inputs



\- repository URL

\- candidate GitHub profile URL

\- optional candidate claim text



\### Output



The skill produces a structured hiring review report with:



\- decision

\- verification priority score

\- scorecard

\- key evidence

\- red flags

\- uncertainties

\- targeted interview questions



\### Why It Exists



More candidates now use AI-assisted coding to publish polished GitHub projects and gain stars quickly. That alone does not prove deep engineering ability.



This skill helps separate:



\- real engineering signal

\- shallow but polished packaging

\- unclear contribution ownership

\- repos that require targeted interview verification



\### Example Prompt



Use `$github-hiring-signal-review` to assess this candidate repository and produce a hiring review report.



\### Files



\- `SKILL.md`

\- `references/rubric.md`

\- `references/report-template.md`

\- `agents/openai.yaml`



\---



\## 中文说明



\### 这个 Skill 是做什么的



GitHub Hiring Signal Review 是一个面向面试官和招聘团队的 Codex skill，用来判断候选人的 GitHub 仓库是否真的能作为“招聘正向信号”。



它重点评估四件事：



\- 仓库本身有没有工程含金量

\- 候选人是否像真实深度参与者

\- 候选人说法是否与公开证据一致

\- 面试时是否需要重点追问验证



\### 输入



\- 仓库链接

\- 候选人 GitHub 主页

\- 可选：候选人项目声明或简历描述



\### 输出



会生成一份结构化招聘审查报告，包括：



\- 决策建议

\- 验证优先级分数

\- 四维评分卡

\- 关键证据

\- 红旗信号

\- 不确定点

\- 面试追问建议



\### 为什么要做它



现在越来越多候选人会借助 AI 或 vibe coding 快速做出“看起来很厉害”的项目，并通过 star、包装文案和展示图获得额外信任。



但一个项目“看起来像样”，不等于：



\- 真的有工程深度

\- 真的是候选人自己主导完成

\- 候选人真的理解里面的实现与取舍



这个 skill 的目标不是下定论，而是帮助招聘方更稳定地识别风险、整理证据、设计追问。



\### 示例调用



使用 `$github-hiring-signal-review` 审查这个候选人的 GitHub 仓库，并输出招聘审查报告。



\### 免责声明



它不是 AI 检测器，不是抄袭裁决器，也不是事实定罪工具。

它是一个基于公开证据的招聘风控与面试验证工作流。



