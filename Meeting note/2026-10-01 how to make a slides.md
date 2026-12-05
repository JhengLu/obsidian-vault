---
date: 2026-10-01
notion_title: "Oct 1 + how to make a slides"
source: https://app.notion.com/p/3ecf609fc8b680c19d7fdf1464481d74
tags: [meeting]
---

how many gpus do I need for the eval, rollout, what is the relative ratio there;

batched rollout time/batch size : eval time = 8:8. 8:10 (current system), and we want it to be 8:1

what is the ratio of gpus such that with the current overhead, the rollout never waits, the trainer is configurable and we could fix it;

we probably should not touch the trainer at this moment;

we should build a system that has guarantee,

a better time division;

whether the system could be general or not depends on the solution

Talk insight:

1. Need a intro for the broader problem: agentic browser-use; 4-5 slides
2. best baseline just follow the intro 100%, tag some explanation about the technique details and evaluations; introduce the work one by one
   1. each paper has 4-5 slides, replicate the paper’s intro; (no motivation), intro is enough
   2. 5-8 slides about each design and evaluation, assume each slide is about one minute
