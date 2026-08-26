---
name: interview-notes-summarizer
description: Turn messy interviewer notes or a debrief transcript into a structured summary — evidence per competency, strengths, concerns, and open questions — separating observed evidence from opinion. Chinese trigger words 中文触发词：面试记录摘要、复盘总结、面试笔记整理、胜任力证据、面试复盘。
lang: en
---

# Interview Notes Summarizer

lang: en

## Options

| Option | Values | Default |
| --- | --- | --- |
| `lang` | `en · zh · bilingual` | `en` |
| `structure` | `competency · star` | `competency` |
| `include_quotes` | `true · false` | `false` |

## Problem

Interviewer notes are messy and mix observation with opinion. Panels need a
consistent, evidence-first summary to compare candidates fairly without
inventing signal or leaking bias into the record.

## Approach

Reorganize the raw notes around the assessed competencies. Pull concrete
observed evidence into structured lanes, keep opinions clearly separated, and
surface the strengths, concerns, and open questions the panel must resolve.
Follow `structure`: `competency` groups by skill area; `star` arranges evidence
by Situation / Task / Action / Result.

## Field guide

### Reading the notes
- Identify the candidate and the competencies referenced.
- Separate statements of fact (observed) from evaluative statements (opinion).

### Building evidence
- Under each competency, list observed evidence as short factual points.
- If `include_quotes` is true, attach a verbatim quote to support each point.
- Never add evidence that is not present in the notes.

### Strengths and concerns
- Summarize strengths grounded in observed evidence.
- Summarize concerns, each tied to a specific observation, not a hunch.

### Open questions
- List what the notes do not resolve, phrased as questions for the panel.

### Opinion lane
- Collect interviewer opinions in a separate, labeled section.
- Do not merge opinions into the evidence sections.

## Red lines
- Do not fabricate evidence or fill gaps with assumptions.
- Do not output an overall hire/no-hire verdict — that is the panel's call.
- Flag bias-prone language (about age, gender, accent, "culture fit", etc.) inline.
- Do not infer protected attributes.

## Output shape
- Header: candidate + competencies + config used.
- Per-competency: observed evidence (optional quotes).
- Strengths / Concerns / Open questions.
- Separate Interviewer opinions lane.
- Any bias flags called out inline.

## Closing checklist
- Evidence and opinion are strictly separated.
- No fabricated evidence; every point traces to the notes.
- No overall verdict issued.
- Bias-prone language flagged.
- `structure`, `include_quotes`, and `lang` honored.
