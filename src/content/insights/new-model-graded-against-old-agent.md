---
title: 'Your new AI model scored 93% against your old agent. Nobody checked what the old agent missed.'
description: 'When the old agent writes the answer key, a model swap can pass every test and keep every mistake. A small human-labeled set fixes it.'
author: 'Timothy Andrus'
publishDate: 2026-12-28
tags: ['ai-operations', 'agents', 'evaluation', 'governance']
image: '/insights/new-model-graded-against-old-agent.jpg'
imageAlt: 'Two matching grids of slate blue squares overlap, slightly offset, and a single orange square rests apart from both in open white space.'
draft: false
---

A new model that scores 93% against your current AI agent has learned that agent's mistakes along with its answers. The test that approved the switch cannot see those mistakes, because the old agent wrote the answer key.

That is not a hypothetical. It is how one of the better-run model migrations of the year was measured, and the write-up says so plainly.

## What Zuora actually measured

Zuora runs an AI agent that triages telemetry anomalies across thousands of customer tenants. It handles 80 to 100 alerts a day and returns one of four verdicts: P2, P3, P4, or no incident. It ran on Claude Sonnet 4.5. Zuora wanted to move it to Qwen3.6-27B, an open-weight model it could customize.

[AWS published the project last week](https://aws.amazon.com/blogs/machine-learning/zuora-closes-the-agent-optimization-loop-turning-production-traces-for-agentic-rl-with-amazon-bedrock-agentcore-and-amazon-sagemaker-ai/). Out of the box, the new model caught 45.3% of P2 incidents on live shadow traffic. After an optimized system prompt and reinforcement learning on production traces, it caught 93.3%. No human labeling required.

Most readers will file that under "open models catch up." Read how the 93.3% was defined:

> Zuora has no human labels at scale, so we treat the production agent's verdicts as the reference.

Recall here is the share of the old agent's P2 incidents that the new agent also flags. The training reward compares each new verdict with the old agent's verdict on the same alert. So the new model was taught to agree with the old one, then graded on how well it agreed.

A real P2 that the old agent called "no incident" does not exist anywhere in that scorecard. If the new model catches it, the reward treats the catch as a disagreement.

## The verdicts nobody reviews

The write-up also notes that on-call engineers "review the incidents that it raises." That is the normal design, and it leaves a gap. Nobody reviews the alerts the agent closed quietly. The old agent's misses were invisible in production, and now they are invisible in the evaluation too.

Move this out of engineering and it gets expensive. Picture a claims agent at a dental group that decides which denials are worth appealing. Finance wants it on a cheaper model. The vendor reports 94% agreement with the current agent. Every denial the current agent wrongly wrote off is still being written off, and the deck says the migration was a success.

The strongest objection is that Zuora did this correctly. For a migration, "did we break anything?" is exactly the right first question, and agreement with the incumbent answers it. Labeling thousands of sessions by hand would have cost far more than the project. All of that is true. Agreement is the right test for regression. It is the wrong test for correctness, and the steering committee will hear "93% recall" as correctness.

## Three things to require before a model swap

**A small answer key written by people.** Two hundred cases labeled by whoever would know: the on-call engineer, the billing coordinator who can tell a genuinely ambiguous denial from a lazy one. Sample the quiet verdicts on purpose ("no incident," "don't appeal"), because those are the ones no human has seen.

**Disagreements go to a person, not into the error column.** Where the new model and the old one split, someone looks. Some of those splits are the new model being right, and a pipeline that scores them as failures trains that ability away.

**Report the number by its real name.** "Agrees with our current agent 93% of the time" belongs on the slide. "93% recall" does not, unless the reference was built by people.

None of this slows the migration much. A few hundred labels is a week of part-time work for the people who already do the job. It is also the only part of the evaluation that can tell you whether the agent you are replacing was any good.

When the old agent writes the answer key, a perfect score only proves you copied it.

If you are planning a model swap and want a second set of eyes on how it will be graded, [I can help](/contact).
