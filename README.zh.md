# 面试记录摘要器（中文说明）

English primary — [README.md](./README.md)

面试记录和复盘转录往往很杂乱：半截的句子、话题来回跳、观点与真实观察混在一起。面试小组因此很难公平比较候选人，因为有效信号被埋没了。

本技能把这些原始记录转化为结构化摘要——按胜任力归纳证据、优势、顾虑与待解问题——并严格区分「观察到的证据」与「面试官观点」。

## 摘要

该摘要器读取非结构化的面试官记录或复盘转录，并围绕所评估的胜任力重新组织内容。对每一项胜任力，它收集具体的观察证据，并把面试官的观点单独放在一个清楚标注的通道里。它会呈现优势、顾虑，以及小组仍需解决的待解问题。它绝不编造证据，绝不给出整体录用结论，并会标记易带偏见的措辞供小组复核。最终得到一份一致的记录，让候选人复盘更快、更公平。

## 常见问题

**问：输入是什么？**
答：单个候选人的原始面试官记录或复盘转录，可选附上所评估的胜任力清单。

**问：它会决定是否录用吗？**
答：不会。它只整理证据与待解问题，录用结论归面试小组。

**问：它如何处理观点？**
答：观点被放在单独标注的通道，绝不并入「观察证据」部分。

**问：带偏见的措辞怎么办？**
答：易带偏见的措辞会被就地标记，供人工复核并改写。

**问：何时不该使用？**
答：不要用它编造缺失的证据、不要给现场候选人打分、不要产出最终录用决定。

## 开始使用

添加技能，把智能体指向面试官记录，设置 `lang`，并对示例运行以查看输出形态。

```bash
npx skills add <github-user>/<repo> --skill interview-notes-summarizer
```

本地 monorepo：`skills/interview-notes-summarizer/`。

## 选项

| 选项 | 取值 | 默认 |
| --- | --- | --- |
| `lang` | `en · zh · bilingual` | `en` |
| `structure` | `competency · star` | `competency` |
| `include_quotes` | `true · false` | `false` |

## 示例

参见 [../../output/walkthroughs/interview-notes-summarizer-walkthrough.md](../../output/walkthroughs/interview-notes-summarizer-walkthrough.md)。

## 许可

MIT
