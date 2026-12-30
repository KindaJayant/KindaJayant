# Jayant Singh Bisht

I work on [SuperInvesting](https://superinvesting.ai/), an equity research product for Indian investors. I started in AI engineering and now work as an Associate Product Manager.

[Portfolio](https://jayantsinghbisht.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/jayantsinghbisht/) · [Résumé](https://jayantsinghbisht.vercel.app/Jayant_Singh_Bisht_Resume.pdf)

## Product decisions

[One question, seven drafts](https://jayantsinghbisht.vercel.app/#ai-cost) · I proposed one writer with access to research tools and led launch testing. We had to catch a new failure when the writer stopped gathering evidence too early. The case study separates an 84.5% drop in blended cost per million tokens from a 92.6% fall in total spend across the shared workspace.

[When a reply closed the ticket](https://jayantsinghbisht.vercel.app/#help-support) · I redesigned a one-way support form around a harder question. How can a customer tell us a fix failed without starting over?

[Can a model recognise a masked company?](https://jayantsinghbisht.vercel.app/#stock-scoring) · A point-in-time experiment that passed the numerical checks and exposed an identity leak.

## Reproduce the research

| Question | Explore | Inspect |
| --- | --- | --- |
| Did a different SIP start month change the outcome? | [Compare nine funds](https://jayantsinghbisht.vercel.app/projects/sip-calendar/#reliability) | [Cash-flow tests](https://github.com/KindaJayant/jayant-portfolio/blob/main/projects/sip-calendar/test.mjs) |
| What changes when bank complaints are adjusted for size? | [Switch the denominator](https://jayantsinghbisht.vercel.app/projects/indian-banking-observatory/#base) | [Data sources and limitations](https://github.com/KindaJayant/jayant-portfolio/tree/main/projects/indian-banking-observatory) |
| Can a worker retry after a bank has already credited the payment? | [Reconcile a file](https://jayantsinghbisht.vercel.app/projects/databridge/) | [Simulate a crash](https://github.com/KindaJayant/databridge/tree/main/recovery) |

To reproduce the payment test, clone [DataBridge](https://github.com/KindaJayant/databridge) and run `npm run test:crash` from the repository root. The test sends 100 deliveries, kills a worker after the simulated bank commits, then checks that recovery leaves one credit.

## Contributions

- [Promptfoo #8330](https://github.com/promptfoo/promptfoo/pull/8330) — exposed grading provider metadata so developers can trace a score to its evaluator.
- [OpenSRE #362](https://github.com/Tracer-Cloud/opensre/pull/362) — added Notion onboarding and connection verification.
- [Evaluating Financial Intelligence in Large Language Models](https://arxiv.org/abs/2603.08704) — co-authored a comparison of five systems on 95+ equity research questions. I worked on one of the systems evaluated.
