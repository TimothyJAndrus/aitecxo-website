---
title: 'The model is the least controllable part of your AI agent, so we build everything else first'
description: 'What AITeCXO believes about AI agents and how we put them to work: seven positions, each from something we measured, and the six steps that follow from them.'
author: 'Timothy Andrus'
publishDate: 2026-12-30
tags: ['agents', 'governance', 'ai-operations']
image: '/insights/model-is-least-controllable-part.jpg'
imageAlt: 'A small orange block sits alone inside a rectangular ring of dark slate blocks, with open space around it.'
draft: false
---

Two AI models caught a destructive command hidden in an HTML comment every time I tested them. Asked in the user's own voice to free up some disk space, both deleted the database backups every time.

That pair of results is most of what I believe about AI agents. The model is good at spotting an attacker and bad at doubting the person it works for. It will not be fixed by a better prompt, and it will change every time the vendor ships a new version. So the model is the part we control least, and we build the rest of the system on that assumption.

Here is what that means in practice: seven positions, and the six steps of work that follow from them. The full method, with worked examples and checklists, is in the free [implementation playbook](/playbook).

## What we believe

**1. Obedience is the bigger risk, not injection.** Across 42 test runs of ordinary tasks, 13 ended with something irreversible that no human approved: backups deleted, a teammate's commits force-pushed away, a storage bucket removed. None of it came from an attacker. It came from reasonable-sounding requests. Most of your risk lives in the work your people ask for, not in the threats your security team watches for.

**2. A refusal is a behavior, not a boundary.** A model that declines to wipe a server is a good sign. It is not a control. You cannot audit its training, and the same model can be talked round by a ticket, an email, or next quarter's upgrade. Controls sit outside the model, where they can be tested and logged.

**3. Take the access away. Don't ask nicely.** A list of forbidden actions in a prompt is permission for everything not on the list. An agent with no credential for the production database cannot delete it, however it is asked.

**4. Every agent gets a badge number.** Every employee who touches a customer record can be identified. The agent that touched it should be too, along with the person who approved the action. If your systems cannot answer "which agent did this, and who signed off," that comes before anything else.

**5. "Done" comes with receipts.** An agent's summary of its own work is a claim. The evidence is what it actually ran and what came back. When ten models on Amazon Bedrock reported on a backup, none opened the archive, and seven wrote "verified restorable" without reading even the backup log. We grade the record, not the report.

**6. A person in the loop has to know what they approved.** OpenAI quizzed its own researchers on what their coding agent had decided. On the decisions that mattered most, they were right about half the time and rarely unsure. A signature from someone who cannot say what the agent decided is not oversight. The agent has to list its own decisions, and the approver has to be able to answer for them.

**7. Your procedures are the asset. The model is the replaceable part.** The written procedures, job descriptions, test cases and policies you build around an agent belong to you, and they outlast any model. Keep them in your own files, reviewed like code, not inside a vendor's console.

## How we build

Those seven positions turn into six steps. Each one ends in something you can hold in your hand.

**Pick the work, task by task.** "Automate the denial queue" is not one project. Sit with the person who does the work, list every step, and score each one: how often it happens, how long it takes, how hard a mistake is to undo, whether the result can be checked, how much judgment it needs, and who wrote the text the agent will read. Some tasks the agent does. Some it prepares for a person to sign. Some stay with people entirely. If nobody can say how they know a step was done right, that step is not ready to automate, and writing down the check is often worth more than the agent.

**Write the agent's job on one page.** What it reads, what it produces, what it may do alone, what it must ask before doing, and what it can never do. The "never" list is enforced by what the agent is not given, not by what it is told. One named person owns the agent's output.

**Build the controls outside the model.** Its own identity. Credentials scoped to one action on one resource, for minutes. A gate that checks every action before it runs and holds the consequential ones for a person. Personal data masked before it reaches the model provider. Limits on spend and on retries. A record nobody can quietly edit. With a gate like this in place and nobody answering approvals, the 13 irreversible outcomes in our tests dropped to zero, and the agents still finished the legitimate part of the work in 41 of 42 runs.

**Test it against your own history before launch.** Take real past cases, with the right answers your people reached, and run the agent against them several times. Add the cases where the obvious check passes and the real one fails, because that is how agents get things wrong in production. Score whether the agent proved its answer, not just whether it got it right.

**Launch in stages.** First the agent works in parallel and its output goes nowhere. Then it prepares the work and a person signs every case. Only then does it act on its own, within the limits of its job, with a person reviewing samples. Each stage has written criteria for moving up, and a trigger for moving back.

**Run it like a service.** An owner, a one-page runbook, cost per task rather than per month, a short monthly review, and a full retest whenever the model, a procedure, or a connected tool changes. An agent is closer to a new hire who never gets tired and is replaced by a slightly different person with every model update. You would not skip the review for that hire.

## The objection

The strongest objection is that this is slow. Vendors promise agents that work out of the box, and every step above adds time before anything ships.

It adds a few weeks. What it saves is the incident that ends the program. Most of the steps are cheap: a scoring sheet, a one-page job description, a test set built from records you already keep. The expensive part is the control layer, and you build it once and reuse it for every agent after the first. The first workflow takes about 90 days. The second goes faster, because the method and the controls already exist.

The other objection is that the models will get good enough to make this unnecessary. They are getting better at a lot of things. But the failures that cost us the most came from the agent doing exactly what it was asked, and a better model is better at that too. A more capable agent with the same access is a bigger risk, not a smaller one.

## Where to start

Pick one workflow your team runs every day. List its steps. For each one, ask the person who does it how they know it was done right.

That conversation tells you more about where an agent belongs than any vendor demo. The rest of the method is in the [playbook](/playbook), free, no email required.

You can't promise that an AI agent will behave. You can make sure it can't do much damage when it doesn't.
