---
name: github-hiring-signal-review
description: Assess whether a candidate GitHub repository is a credible hiring signal using public repository evidence, candidate GitHub activity, and optional candidate claims. Use when an interviewer or hiring team wants to judge repository engineering value, verify likely contribution depth, compare candidate claims against evidence, or generate targeted interview questions from a GitHub repo.
---

# GitHub Hiring Signal Review

Review a candidate repository as hiring evidence, not as an AI detector.

Produce a hiring-safe assessment that answers:

- Does the repository show meaningful engineering value?
- Does the candidate appear to have materially contributed?
- If claims are provided, do those claims align with public evidence?
- How much interview verification is still needed?

Keep the style aggressive in evidence collection and conservative in wording.

## Inputs

Collect:

- repository URL
- candidate GitHub profile URL
- optional candidate claim text

If claim text is missing, run in `Evidence-Only Mode`.
If claim text is present, run in `Claim-Aware Mode`.

Never invent claims that were not supplied.

## Workflow

### 1. Set Scope

State:

- repository reviewed
- candidate profile reviewed
- whether claim text was provided
- assessment mode used

Use these labels:

- `Public-evidence only`
- `Public-evidence + candidate claims`

### 2. Collect High-Value Evidence

Inspect only evidence that can change hiring judgment.

Prioritize:

- README and positioning
- top-level structure
- core implementation files
- commit history
- author distribution on important files
- issues and pull requests
- releases and changelog
- CI or GitHub Actions
- dependency manifest and scripts
- candidate profile continuity across other public repositories

Prefer:

- primary evidence over speculation
- core-code evidence over cosmetic evidence
- evolution evidence over snapshot impressions

Do not waste time on exhaustive repo summarization.

### 3. Rate Four Dimensions

Rate these dimensions:

- `Repo Value`
- `Author Authenticity`
- `Claim Consistency`
- `Interview Risk`

Use:

- `Strong`
- `Mixed`
- `Weak`
- `Not Assessed` where applicable

Read [references/rubric.md](./references/rubric.md) when you need the full rubric, red flags, or weighting rules.

### 4. Produce Hiring Output

Use the fixed report structure from [references/report-template.md](./references/report-template.md).

Always include:

- one decision
- one verification priority score from 0 to 100
- key evidence
- red flags
- uncertainties
- targeted interview questions

## Decision Rules

Use exactly one of these decisions:

- `Proceed`
- `Proceed With Targeted Verification`
- `Do Not Treat As Strong Evidence`

Interpret them as hiring workflow advice, not truth judgments.

Do not write:

- fraud
- fake
- cheated
- lied
- not their work

Prefer:

- public evidence does not strongly support the claimed depth of contribution
- contribution depth remains unclear
- this repository should not be treated as a strong standalone proof of capability
- targeted interview verification is recommended

## Review Standards

### Repo Value

Look for:

- real architecture or decomposition
- meaningful implementation depth
- testing, CI, or operational thinking where appropriate
- error handling, state management, data modeling, or maintainability
- evidence of debugging, iteration, and trade-offs

Do not over-credit:

- polished README
- attractive UI alone
- large dependency sets with thin custom logic
- template-heavy scaffolds presented as deep engineering

### Author Authenticity

Look for:

- contribution to core files, not just peripheral edits
- continuity in commit history
- ownership of complex or risky changes
- alignment between the candidate's profile and the repository's stack
- repeated related work in other repositories

Do not reduce this to commit count alone.

### Claim Consistency

When claims exist, compare them directly with evidence.

Check:

- claimed modules versus actual ownership
- claimed complexity versus implemented complexity
- claimed scope versus what the system really does
- claimed duration or scale versus repository evolution

If no claims exist, mark `Not Assessed`.

### Interview Risk

Treat this as the risk of over-trusting the repository without verification.

High risk does not mean guilt.
High risk means the interviewer should not rely on the repository at face value.

## Red Flag Handling

Treat these as high-weight signals:

- claims directly conflict with authorship evidence
- claimed core modules show little candidate contribution
- repository appears mostly in a few large polished commits with little iteration trail
- sophisticated claims collapse into thin wrappers over third-party APIs
- candidate history shows sharp capability discontinuity with no supporting continuity
- popularity signals exist, but downstream technical adoption signals are weak

Treat these as weak signals unless they accumulate:

- highly polished README with shallow code depth
- generic commit messages
- boilerplate-like structure
- abrupt style changes across files
- sparse tests relative to claimed complexity

Always pair a major red flag with:

- the evidence
- one plausible benign explanation
- one interview question that can disambiguate it

## False Positive Control

Do not over-penalize:

- student projects
- prototypes or hackathon builds
- solo projects with little issue traffic
- shared repositories where the candidate owned only one slice
- AI-assisted repositories that still show real iteration and understanding

State uncertainty explicitly when evidence is weak.

## Output Rules

Write as a hiring decision document.

Start with a short executive summary.
Keep evidence lists focused.
Make interview questions concrete enough to expose bluffing.

Every interview question must map to a specific evidence point.

Use this disclaimer in substance, even if wording varies slightly:

`This assessment is based on public evidence and is intended for interview prioritization and verification planning. It is not a factual adjudication of authorship or intent.`

## Tooling Guidance

Prefer GitHub-native evidence first.

When GitHub connector tools are available:

- inspect repository metadata
- inspect pull requests, issues, and changed files
- inspect author and review patterns

When local git or shell access is more efficient:

- inspect commit history
- inspect blame or ownership patterns
- inspect manifests and workflow files

Do not browse broadly unless current evidence is insufficient.

## v1 Boundary

Support:

- one candidate
- one primary repository
- one GitHub profile
- optional claim text
- one fixed-format report

Do not expand v1 into:

- batch candidate ranking
- plagiarism search across the internet
- execution-heavy repository recreation by default
- portfolio-level aggregation across many repositories
