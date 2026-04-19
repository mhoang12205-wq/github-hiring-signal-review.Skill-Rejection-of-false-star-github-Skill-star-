# GitHub Hiring Signal Review

[中文](#中文说明) | [English](#english)

Most GitHub projects are easier to polish than to truly own.

This skill is for the moment when a repository looks impressive, but you still need to answer the harder question: does it really prove engineering ability and real contribution?

`GitHub Hiring Signal Review` turns that vague judgment into a structured review built on public evidence.

It is useful for two groups:

- interviewers and hiring teams who want a more grounded way to evaluate showcase repositories
- candidates who want to pressure-test their own projects before an interview and avoid claiming more than they can defend

This is not an AI detector.
This is not a plagiarism verdict tool.
It is a hiring-risk and interview-preparation workflow based on public repository evidence.

## English

### What This Skill Does

This skill reviews a candidate repository as hiring evidence.

It focuses on four questions:

- Does the repository show meaningful engineering value?
- Does the candidate appear to have contributed in depth?
- If the candidate made claims, do those claims line up with public evidence?
- What needs to be verified in the interview before this repo should count as a strong positive signal?

### Who It Is For

For interviewers:

- review a candidate's showcase repository with more structure
- identify weak signals, missing evidence, and red flags
- generate interview questions tied to specific repository evidence

For candidates:

- audit your own project before an interview
- spot parts of the project you cannot explain clearly yet
- notice where your README, contribution history, or claims may invite skepticism

### Inputs

- repository URL
- candidate GitHub profile URL
- optional candidate claim text

### Output

The skill produces a structured review with:

- decision
- verification priority score
- scorecard
- key evidence
- red flags
- uncertainties
- targeted interview questions

### Why I Built It

More candidates now use AI-assisted coding and fast iteration tools to ship polished public projects quickly. That is not a problem by itself.

The real problem starts when surface polish gets mistaken for deep engineering ability, or when a project is presented more confidently than its public evidence can support.

I built this skill to make that distinction clearer.

It helps separate:

- genuine engineering signal
- polished but shallow packaging
- unclear ownership
- projects that deserve deeper interview verification

### Example Prompt

Use `$github-hiring-signal-review` to assess this candidate repository and produce a hiring review report.

### Repository Contents

- `SKILL.md`
- `references/rubric.md`
- `references/report-template.md`
- `agents/openai.yaml`

---

## 中文说明

### 这个 Skill 是做什么的

很多 GitHub 项目都能被包装得很好看，但“看起来像样”不等于真的能证明工程能力。

`GitHub Hiring Signal Review` 想解决的，就是这个判断落差。

它把一个本来很容易靠感觉下结论的问题，变成一个基于公开证据的结构化审查流程。

它主要适合两类人：

- 招聘方：判断一个候选人的 GitHub 项目，到底能不能算真实的招聘正向信号
- 求职者：在面试前认真审视自己的项目，提前发现证据薄弱点，避免夸大后被追问击穿

### 它会重点看什么

这个 skill 会围绕四个问题展开：

- 仓库本身有没有工程含金量
- 候选人是否像真实深度参与者
- 如果候选人有明确说法，这些说法是否与公开证据一致
- 面试时哪些点必须进一步验证

### 适合谁用

对于招聘者，它可以帮助你：

- 更稳定地评估候选人的展示型项目
- 区分“真实工程信号”和“表面包装”
- 基于仓库证据设计更有穿透力的追问

对于求职者，它可以帮助你：

- 提前检查自己项目里哪些地方最容易被质疑
- 判断自己哪些表述过于乐观、过于宽泛，或者证据不足
- 在正式面试前把项目讲述和技术细节补扎实

### 输入

- 仓库链接
- 候选人 GitHub 主页
- 可选：候选人项目声明、简历描述或自述

### 输出

它会输出一份结构化审查结果，包括：

- 决策建议
- 验证优先级分数
- 四维评分卡
- 关键证据
- 红旗信号
- 不确定点
- 面试追问建议

### 为什么要做它

现在越来越多人会借助 AI、vibe coding 和各种生成式工具，快速做出一个很完整、很能传播的 GitHub 项目。

这本身并不值得否定。真正的问题在于：很多项目虽然包装成熟、文案漂亮、星标也不错，但未必足以证明候选人真的主导过实现、理解过核心取舍，或者具备可迁移的工程能力。

我做这个 skill，不是为了给人定罪，也不是为了反 AI，而是为了让“这个项目到底值不值得信”这件事变得更清楚一点。

### 示例调用

使用 `$github-hiring-signal-review` 审查这个候选人的 GitHub 仓库，并输出招聘审查报告。

### 免责声明

它不是 AI 检测器，不是抄袭裁决器，也不是事实定罪工具。

它更接近一个基于公开证据的招聘风控与面试准备工作流。
