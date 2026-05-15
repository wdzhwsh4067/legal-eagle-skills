# legal-eagle-skills

legal-eagle-skills 是给开发者、创始人和小团队使用的英文法律文件整理助手，用来总结合同、审阅 NDA、准备律师 brief、整理隐私条款和写谈判邮件。它不是法律建议，而是帮你把材料准备得更清楚。 欢迎大家 star 这个仓库，也欢迎 fork、提 issue 或提交 PR 一起完善。

legal-eagle-skills is a practical legal-paperwork assistant for developers, founders, and small teams. It summarizes documents, spots operational questions, drafts business-friendly messages, and prepares lawyer-ready briefs without pretending to replace licensed counsel. If this repository helps you, please star it, follow the maintainer on GitHub, and open issues for workflows you want to see next.

---

## Installation

`legal-eagle-skills` is a repository of reusable instruction bundles centred on `SKILL.md`.
Each `skills/<topic>` directory is one installable unit. Copy the whole folder, not
only `SKILL.md`, because future versions may include `references/`, assets, scripts,
or README context.

### 1. Codex

Codex can use these folders directly as local skills. This is the simplest installation path.

**Clone the repo**

```bash
git clone https://github.com/wdzhwsh4067/legal-eagle-skills.git
cd legal-eagle-skills
```

**Install one skill**

```bash
mkdir -p ~/.codex/skills
cp -R skills/contract-summary ~/.codex/skills/
```

**Install all current skills**

```bash
mkdir -p ~/.codex/skills
for d in skills/*; do
  cp -R "$d" ~/.codex/skills/
done
```

**Update after pulling new changes**

```bash
git pull
for d in skills/*; do
  cp -R "$d" ~/.codex/skills/
done
```

**Finish**

- Restart Codex so newly added skills are picked up.
- Then ask naturally, for example: `Summarize this SaaS contract in plain English.` or `Prepare a lawyer brief from these emails and documents.`

If you prefer not to use the terminal, copying the `skills/<topic>` folder(s) into
`~/.codex/skills/` manually works as well.

### 2. Claude Code

**Primary method: Plugin marketplace installation**

After this repository is published as a Claude Code plugin marketplace, installation can be done with:

```bash
# Add the marketplace (one-time)
/plugin marketplace add https://github.com/wdzhwsh4067/legal-eagle-skills

# Install the plugin
/plugin install legal-eagle-skills

# Reload to apply
/reload-plugins
```

All skills in this pack are available automatically after reload.

**Alternative: subagent wrapper**

If you prefer manual control over individual skills, create a user-level subagent:

```bash
mkdir -p ~/.claude/agents
cp skills/contract-summary/SKILL.md ~/.claude/agents/contract-summary.md
```

Then open `~/.claude/agents/contract-summary.md` and make sure the frontmatter is valid
for Claude Code subagents:

```yaml
---
name: contract-summary
description: Summarize contracts in plain English for developers and founders, extracting parties, obligations, payment, renewal, termination, liability, indemnity, IP, confidentiality, jurisdiction, and lawyer questions. Not legal advice.
---
```

After that, start a new Claude Code session or open `/agents`, and invoke it naturally or explicitly:

```text
Use the contract-summary subagent to help with my workflow.
```

If you prefer commands instead of subagents, create a project or user command under
`.claude/commands/` or `~/.claude/commands/` and paste or adapt the corresponding
`SKILL.md` content there.

Official Claude Code docs:

- [Subagents](https://docs.anthropic.com/en/docs/claude-code/sub-agents)
- [Slash commands](https://docs.anthropic.com/en/docs/claude-code/slash-commands)

### 3. Other agents or manual use

If your agent supports reusable prompt files, system prompts, or agent profiles, the minimum
portable unit is the skill directory itself:

```text
skills/<topic>/
└── SKILL.md
```

In that case:

1. Copy the whole skill directory into your prompt library or project.
2. Preserve `SKILL.md` and any future `references/`, `assets/`, or `scripts/` files together.
3. Adapt the frontmatter and body to the target agent's native format if needed.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=wdzhwsh4067/legal-eagle-skills&type=Date&cache_bust=2026-05-15T20)](https://star-history.com/#wdzhwsh4067/legal-eagle-skills&Date)


## Skill index

| Skill | Status | Purpose | Trigger keywords |
|-------|--------|---------|-----------------|
| [`contract-summary`](skills/contract-summary/SKILL.md) | Beta | Summarize contracts in plain English for developers and founders, extracting parties, obligations, payment, renewal, termination, liability, indemnity, IP, confidentiality, jurisdiction, and lawyer questions. Not legal advice | "contract-summary", "contract summary", "contract" |
| [`lawyer-brief`](skills/lawyer-brief/SKILL.md) | Beta | Prepare concise lawyer-ready briefs from messy facts, documents, timelines, emails, contracts, disputes, or product questions so the user can save time in a paid legal consultation | "lawyer-brief", "lawyer brief", "lawyer" |
| [`legal-eagle`](skills/legal-eagle/SKILL.md) | Beta | Legal basics assistant for developers, founders, and small teams | "legal-eagle", "legal eagle", "legal" |
| [`nda-review`](skills/nda-review/SKILL.md) | Beta | Review NDAs for founders and developers, focusing on confidential information scope, exclusions, term, residual knowledge, non-solicit, IP leakage, return/destruction, injunctive relief, and practical negotiation questions | "nda-review", "nda review", "nda" |
| [`negotiation-email`](skills/negotiation-email/SKILL.md) | Beta | Draft calm contract negotiation emails for founders, developers, freelancers, and small teams, translating business concerns into clear asks without sounding hostile or over-lawyered | "negotiation-email", "negotiation email", "negotiation" |
| [`open-source-license`](skills/open-source-license/SKILL.md) | Beta | Help developers reason about open-source license obligations, dependency review, attribution, copyleft questions, commercial use, model/data licenses, and lawyer-ready risk notes. Not legal advice | "open-source-license", "open source license", "open" |
| [`privacy-terms`](skills/privacy-terms/SKILL.md) | Beta | Organize privacy policy and terms-of-service requirements for apps, SaaS products, and websites, including data collected, user rights, third-party processors, cookies, AI features, payments, and support workflows. Not legal advice | "privacy-terms", "privacy terms", "privacy" |

> **Adding a new skill?** Create a new `skills/<topic>/SKILL.md`, keep the frontmatter clear, and add a row to the index above.

---

## contract-summary

**What it does** — Summarize contracts in plain English for developers and founders, extracting parties, obligations, payment, renewal, termination, liability, indemnity, IP, confidentiality, jurisdiction, and lawyer questions. Not legal advice.

**Key workflow**

- Identify document type, parties, dates, term, scope, and payment.
- Extract obligations, deadlines, termination, renewal, IP, confidentiality, liability, indemnity, dispute resolution, and governing law.
- Translate clauses into operational consequences.
- Build lawyer-ready questions and negotiation points.

**Primary output** — Return `Plain-English summary`, `Obligation table`, `Risk clauses`, `Questions for counsel`, and `Negotiation notes`.

**Reference files**

```text
skills/contract-summary/
└── SKILL.md
```
---

## lawyer-brief

**What it does** — Prepare concise lawyer-ready briefs from messy facts, documents, timelines, emails, contracts, disputes, or product questions so the user can save time in a paid legal consultation.

**Key workflow**

- Summarize facts chronologically.
- Identify parties, documents, deadlines, money at stake, jurisdiction clues, and desired outcome.
- Separate known facts from assumptions.
- Draft exact questions for counsel and attach evidence index.

**Primary output** — Return `One-page brief`, `Timeline`, `Documents index`, `Questions for lawyer`, and `Decision needed`.

**Reference files**

```text
skills/lawyer-brief/
└── SKILL.md
```
---

## legal-eagle

**What it does** — Legal basics assistant for developers, founders, and small teams.

**Key workflow**

- Identify document type: NDA, MSA, SOW, employment, contractor, privacy policy, terms, lease, purchase order, open-source license, or demand letter.
- Extract parties, dates, obligations, payment terms, termination rights, liability, IP ownership, confidentiality, jurisdiction, and renewal terms.
- Build a risk table: clause, plain-English meaning, operational impact, question for counsel, negotiation option.
- Flag high-risk areas: unlimited liability, broad indemnity, IP assignment, non-compete/non-solicit, auto-renewal, one-sided termination, data processing, audit rights, payment penalties, venue, and arbitration.
- Draft a calm message or redline instructions only when the user asks.

**Primary output** — `Plain-English summary:`; `Key obligations and deadlines:`; `Risk table:`; `Questions for a lawyer:`; `Suggested business response:` if requested..

**Reference files**

```text
skills/legal-eagle/
└── SKILL.md
```
---

## nda-review

**What it does** — Review NDAs for founders and developers, focusing on confidential information scope, exclusions, term, residual knowledge, non-solicit, IP leakage, return/destruction, injunctive relief, and practical negotiation questions.

**Key workflow**

- Identify mutual or one-way NDA, parties, purpose, and term.
- Check definition of confidential information, exclusions, disclosure duties, residuals, return/destruction, non-solicit, and remedies.
- Flag business risks and questions for counsel.
- Draft a plain-English negotiation email if requested.

**Primary output** — Return `NDA summary`, `Risk table`, `Founder/developer concerns`, `Counsel questions`, and `Negotiation email`.

**Reference files**

```text
skills/nda-review/
└── SKILL.md
```
---

## negotiation-email

**What it does** — Draft calm contract negotiation emails for founders, developers, freelancers, and small teams, translating business concerns into clear asks without sounding hostile or over-lawyered.

**Key workflow**

- Identify relationship, leverage, must-have changes, nice-to-have changes, and fallback.
- Convert legal concerns into business-friendly language.
- Keep tone collaborative, short, and specific.
- Include redline instructions only if requested.

**Primary output** — Return `Email draft`, `Ask table`, `Fallback wording`, `Tone notes`, and `Counsel-review flags`.

**Reference files**

```text
skills/negotiation-email/
└── SKILL.md
```
---

## open-source-license

**What it does** — Help developers reason about open-source license obligations, dependency review, attribution, copyleft questions, commercial use, model/data licenses, and lawyer-ready risk notes. Not legal advice.

**Key workflow**

- Inventory project licenses and dependency licenses.
- Classify obligations: attribution, notice, source disclosure, patent grant, commercial restrictions, model/data restrictions, and redistribution.
- Flag ambiguous or high-risk combinations for counsel.
- Draft README/license notices based on verified metadata.

**Primary output** — Return `License inventory`, `Obligations`, `Compatibility questions`, `Attribution draft`, and `Counsel checklist`.

**Reference files**

```text
skills/open-source-license/
└── SKILL.md
```
---

## privacy-terms

**What it does** — Organize privacy policy and terms-of-service requirements for apps, SaaS products, and websites, including data collected, user rights, third-party processors, cookies, AI features, payments, and support workflows. Not legal advice.

**Key workflow**

- Inventory product flows, data collected, accounts, payments, analytics, cookies, AI features, support, and integrations.
- Map data to purpose, storage, sharing, deletion, and user controls.
- Identify terms topics: acceptable use, billing, refunds, liability, IP, termination, support, and disputes.
- Produce lawyer-ready inputs and open questions.

**Primary output** — Return `Data inventory`, `Policy inputs`, `Terms inputs`, `Processor list`, and `Lawyer questions`.

**Reference files**

```text
skills/privacy-terms/
└── SKILL.md
```
---

## Shared design principles

All skills in this collection follow these rules:

1. **Output-first** — every skill should produce a message, checklist, memo, script, audit, or decision artifact the user can use immediately.
2. **Evidence-grounded** — do not invent facts, documents, claims, numbers, policies, prices, citations, or legal/financial conclusions.
3. **Workflow-specific** — each skill focuses on one concrete job instead of becoming a generic assistant.
4. **Portable by design** — every skill is self-contained in its own directory and can be copied independently.
5. **Safe boundaries** — regulated areas include clear reminders to verify with qualified professionals or primary sources.

## Adding a new skill

To add a skill to this collection:

**1. Create a directory**

```text
skills/<new-skill-name>/
```

**2. Add the required file**

| File | Required | Purpose |
|------|----------|---------|
| `SKILL.md` | Yes | Frontmatter (`name`, `description`) plus workflow rules loaded by the agent |
| `references/*.md` | Optional | Longer rule files, examples, policies, templates, or checklists |
| `scripts/*` | Optional | Deterministic tools for repeatable file or data operations |

**3. Frontmatter template**

```yaml
---
name: <new-skill-name>
description: One-sentence description of what the skill does, when to trigger it, and what it returns.
version: 0.1.0
---
```

**4. Update this README**

Add a row to the [Skill index](#skill-index) table and, if useful, add a short section describing the new skill.

**5. Status labels**

| Label | Meaning |
|-------|---------|
| `Draft` | Rules defined; not yet tested on realistic examples |
| `Beta` | Tested on examples; edge cases may remain |
| `Stable` | Validated on real workflows; rules are settled |
