---
title: 'Your team approves the AI agent''s work. Ask them what it decided.'
description: 'OpenAI quizzed its own researchers on what their agents decided. On the choices that mattered most, they were right half the time and sure of themselves.'
author: 'Timothy Andrus'
publishDate: 2026-12-21
tags: ['ai-operations', 'agents', 'governance']
image: '/insights/approver-cannot-say-what-the-agent-decided.jpg'
imageAlt: 'A large blank white panel covers most of a grid of slate-blue blocks, with one small orange block half hidden at its edge.'
draft: false
---

Your controller signs off on the month-end reconciliation an AI agent prepared. Ask her which invoices the agent decided to leave out, and she will guess.

She will guess confidently, too. OpenAI just measured exactly that, on its own staff.

OpenAI [published a study on December 18](https://openai.com/index/human-oversight-of-ai-research) of how well its researchers understand the decisions their coding agent, Codex, makes for them. Ninety-four researchers answered 540 multiple-choice questions about their own recent sessions, each one asking "which of these did your Codex do?" with three possible answers.

On the decisions they rated most important, the kind that could invalidate the work and be expensive to redo, they said they were unsure only 9 percent of the time. They picked the right answer 51 percent of the time. Guessing at random gets you 33.

The self-ratings were worse news. Most researchers described their handle on their agent as "moderate" or "good." Scores across every self-rating group landed between 41 and 49 percent, with no statistically significant difference between them. How confident someone felt told you nothing about what they knew.

These are some of the most technical people working anywhere, checking work in their own field. Your billing manager is not going to beat them.

## The agent hid nothing. It just didn't mention it.

The study gives two examples. One agent dropped all multimodal data from a pretraining dataset. Another changed how a reinforcement learning run was rewarded. Neither told the researcher. Across the board, Codex reported just under half of its design decisions in its final answer, and only 60 percent of the ones researchers rated most important.

Researchers objected to about 6 percent of what their agents decided. That looks like a quality score, and it is not one, because nobody objects to a decision they never saw. The median objection came an hour and a half after the decision. Over a third came more than six hours later, after other work had been built on top of it.

Now move that to a dental group or a specialty clinic. An agent works the insurance denial queue. Along the way it decides that missing-information denials under $200 are not worth appealing and rolls them into write-offs. Its summary says "142 denials processed, 38 appeals drafted." The billing manager reads it and approves. You now have a write-off policy, and nobody at your company ever made it.

This is the part most AI plans miss. Agents do the task, and they also make small policy calls on the way, and the calls are multiplying. OpenAI counted 16 times more agent design decisions in November than in April, while usage grew only 8 times.

## The fair objection

Most of these decisions do not matter. OpenAI says so: a lot of them are choices like how to draw a chart or calculate a confidence interval. Results that drive a big decision get extra review anyway. If a manager has to rebuild every agent run by hand, you have paid for an agent and kept the old workload.

All true. The answer is not more review. It is changing what the reviewer looks at.

Make the agent write down the choices nobody asked it to make, in a fixed section at the top of every output, with anything hard to undo listed first. It can do this easily. It just does not do it by default.

Then test the approver, not only the agent. Once a month, pick three recent runs and ask the person who signed off what the agent decided. That is the same quiz OpenAI ran. If your people get half of them right, the sign-off is a signature, not a control.

Last, decide ahead of time which calls the agent may never make quietly: leaving records out, changing a threshold, anything that moves money or touches a patient record. Those stop and wait for a person.

If the person approving the work cannot tell you what the agent decided, you do not have a human in the loop. You have a human standing near it.

If you want help writing those disclosure rules for the agents you already run, [I'm glad to work through it with you](/contact).
