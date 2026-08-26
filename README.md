# Interview Notes Summarizer

Interviewer notes and debrief transcripts arrive messy: half sentences, jumps between topics, and opinion tangled with what was actually observed. Panels then struggle to compare candidates fairly because the signal is buried.

This skill turns those raw notes into a structured summary — evidence per competency, strengths, concerns, and open questions — while strictly separating observed evidence from interviewer opinion.

<b>EN</b> Structured, evidence-first summaries from messy interview notes.<br/><b>ZH</b> 从杂乱面试记录生成结构化、以证据为先的摘要 · <a href="./README.zh.md">中文</a>

## Abstract

The summarizer reads unstructured interviewer notes or a debrief transcript and reorganizes them around the competencies being assessed. For each competency it collects concrete observed evidence and keeps interviewer opinions in a clearly labeled, separate lane. It surfaces strengths, concerns, and open questions the panel should still resolve. It never invents evidence, never issues an overall hire verdict, and flags bias-prone language so the panel can review it. The result is a consistent record that makes candidate debriefs faster and fairer.

## FAQ

**Q: What input does it take?**
A: Raw interviewer notes or a debrief transcript for a single candidate, plus optionally the list of competencies assessed.

**Q: Does it decide whether to hire?**
A: No. It structures evidence and open questions. The hire verdict belongs to the panel.

**Q: How does it handle opinions?**
A: Opinions are kept in a separate labeled lane, never merged into the observed-evidence sections.

**Q: What about biased wording?**
A: Bias-prone language is flagged inline so a human can review and rephrase it.

**Q: When not to use?**
A: Do not use it to fabricate missing evidence, to score a live candidate, or to produce a final hiring decision.

## Getting started

Add the skill, point your agent at the interviewer notes, set `lang`, and run it against the sample to see the output shape.

```bash
npx skills add <github-user>/<repo> --skill interview-notes-summarizer
```

Local monorepo: `skills/interview-notes-summarizer/`.

## Options

| Option | Values | Default |
| --- | --- | --- |
| `lang` | `en · zh · bilingual` | `en` |
| `structure` | `competency · star` | `competency` |
| `include_quotes` | `true · false` | `false` |

## Demo

See [../../output/walkthroughs/interview-notes-summarizer-walkthrough.md](../../output/walkthroughs/interview-notes-summarizer-walkthrough.md).

## License

MIT
