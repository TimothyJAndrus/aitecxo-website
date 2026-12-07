---
title: 'The AI labs moved their own encryption deadline to 2027. Your purchase orders still assume 2035.'
description: 'AI models found weaknesses in internet cryptography. The labs moved their own fix to 2027. Hardware you buy this year may never get one.'
author: 'Timothy Andrus'
publishDate: 2026-12-07
tags: ['ai-operations', 'security', 'strategy', 'governance']
image: '/insights/ai-labs-moved-encryption-deadline-to-2027.jpg'
imageAlt: 'A row of identical slate-blue boxes on a white shelf, one with a small cracked orange padlock glowing at its edge.'
draft: false
---

Somewhere in your building is a device whose encryption can never be upgraded, and someone at your company approved the purchase this year. It will still be running in 2032 on the math it shipped with, and last week two AI labs told the government some of that math is weaker than anyone knew.

On December 5, OpenAI and Anthropic published a [joint statement](https://openai.com/index/joint-statement-recent-advances-cryptography/). While testing unreleased models, their researchers separately found weaknesses "in some of the cryptography that protects the internet." The flaws sit in the underlying mathematics and have always been there.

Three days earlier, the NSA told operators of national security systems to [immediately accelerate](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) the move to post-quantum cryptography, and [CISA, NSA and the National Cyber Director](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) issued a joint statement citing the labs' disclosures.

Most coverage filed this under quantum computing or AI safety. The operational sentence is a different one. The labs are moving the migration of their own systems "from several years out to the first half of 2027," with critical systems finishing earlier. The two organizations with the clearest view of what next year's models can do just pulled their own deadline in by years.

## Your plan's date was set for a different threat

If your company has a post-quantum plan at all, it is pegged to a quantum computer arriving someday, and to NIST's timeline for retiring today's public-key algorithms by 2035. That date assumed the threat was hardware: expensive, slow, and visible from a long way off.

This threat is software. It improves every few months, and you cannot watch its progress. The labs say their findings are no immediate threat to the public, and they are keeping the methods private. They also wrote that "American labs are not the only research labs." The next team to find something similar may not call the NSA first.

The NSA adds a problem that is already running: adversaries are collecting encrypted data today to decrypt later. Patient records, payroll files and acquisition documents need to stay private for a decade. If they can be read in 2030, they are exposed now.

A mid-market CFO will push back, and the case is reasonable. We are not a national security system. We do not write cryptography. Quantum has been ten years away for twenty years. Let the vendors handle it.

Half of that is right. You should not write cryptography, and most of your exposure will be fixed for you. AWS, Microsoft and your SaaS providers will ship the new algorithms in updates, and your cloud traffic will move when they flip the switch.

The other half is where the bill lands. The NSA singles out firmware signatures and hardware roots of trust because they "may be difficult or impossible to update after acquisition." That covers badge readers, firewalls, building controls, card terminals and clinical equipment. In healthcare, an imaging system or practice server that runs for ten years is normal. Every one bought this year without asking the question is a hardware replacement you have already scheduled, and you will pay for it at the worst possible time.

A vendor can patch software. Nobody can patch a purchase order.

## What to change this quarter

None of this needs a consultant or a budget line. It needs three questions asked in writing.

1. **Add one line to every hardware and security purchase.** Does this device support post-quantum signatures, or have a firmware path to them, and by what date? A vendor who cannot answer has told you something.
2. **Ask your top ten vendors for their migration date.** The AI labs gave theirs: first half of 2027. A vendor holding your customer data should be able to name one too.
3. **List where your long-lived data is encrypted, and with what.** The NSA's first step is exactly this inventory. You cannot triage what you have not listed.

The quantum computer was always a someday problem. The model that found these weaknesses already exists.

If you want help turning those three questions into a procurement standard your team can actually enforce, [let's talk](/contact).
