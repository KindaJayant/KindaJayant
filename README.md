# Jayant Singh Bisht

Associate Product Manager at [SuperInvesting](https://superinvesting.ai/) · Chandigarh, India

I work on equity research tools for Indian investors. I started out testing AI systems. The question I still ask when reviewing a release is **what could go wrong even if every number is correct?**

[Portfolio](https://jayantsinghbisht.vercel.app/) · [Résumé](https://jayantsinghbisht.vercel.app/Jayant_Singh_Bisht_Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/jayantsinghbisht/)

## Three failures worth reproducing

**A report about the wrong company**  
A search for Reliance Industries surfaced Reliance Power. The report still had all six sections. In ResearchAgent I check the ticker against the quote and the issuer against the final report. Individual news items can still be wrong.  
[Run the regression test](https://github.com/KindaJayant/analyst-project/blob/main/evidence.test.mjs) · [Inspect the checks](https://github.com/KindaJayant/analyst-project/blob/main/src/lib/evidence.ts)

**A payment that succeeded before the worker crashed**  
I stopped a DataBridge worker after the simulated bank credited ₹399 but before the queue recorded success. In ten local runs, 100 deliveries of the same payment led to one credit per run. Safe retries depended on the receiving bank recognising the original payment ID.  
[See the ten runs](https://jayantsinghbisht.vercel.app/projects/databridge/recovery.html) · [Inspect the crash test](https://github.com/KindaJayant/databridge/tree/main/recovery)

**A bank ranking that changed when I checked coverage**  
My first comparison used six complete histories. Adding 249 monthly observations for three more banks changed the leader from HDFC to Axis for median technical declines on outgoing UPI payments, December 2025 through November 2026.  
[Compare nine banks](https://jayantsinghbisht.vercel.app/projects/indian-banking-observatory/) · [Download the data](https://github.com/KindaJayant/jayant-portfolio/blob/main/projects/second-attempt/history.csv) · [Explore my SIP research](https://jayantsinghbisht.vercel.app/projects/sip-calendar/)

## Decisions at SuperInvesting

- [Research chat](https://jayantsinghbisht.vercel.app/#ai-cost) — I proposed replacing specialist drafts with one writer and led launch checks. Across our shared OpenRouter workspace, cost per million tokens fell 84.5% and spend fell 92.6% from September to November 2026. Volume and model mix also changed, so I can’t isolate the redesign’s contribution.
- [Support](https://jayantsinghbisht.vercel.app/#help-support) — I redesigned the reply flow so a customer could reopen a case with its history intact. Customers initiated 357 of 389 reopening events.
- [Historical scoring](https://jayantsinghbisht.vercel.app/#stock-scoring) — In an initial pilot, the model passed 20 of 20 numerical checks but identified the issuer in 3 of 10 masked trials. That left a route for hindsight to influence a backtest.

## Open source and research

[Promptfoo #8330](https://github.com/promptfoo/promptfoo/pull/8330) · Made the grading provider traceable in evaluation results.  
[OpenSRE #362](https://github.com/Tracer-Cloud/opensre/pull/362) · Added Notion onboarding and connection verification.  
[AFIB preprint](https://arxiv.org/abs/2603.08704) · Co-authored a comparison of five financial research systems, including the one I worked on.
