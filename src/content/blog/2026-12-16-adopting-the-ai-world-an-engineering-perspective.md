---
title: "Adopting the AI World: An Engineering Perspective"
date: 2026-12-16 12:00:00
tags:
    - ai
    - agile
    - engineering
    - dhaka-agile-conference
categories:
    - lecture
featured_image: https://img.sglab.ioritro.com/image/5dea7f4f-e939-4e87-9d49-fa34724c7e69.webp
description: My talk at the Dhaka Agile Conference 2026 on why engineers should adopt AI instead of adapting to it, and the flow i use to stay in control.
---

I spoke at the Dhaka Agile Conference 2026 on 12 December, organised by Agile Bangladesh and arranged through TechMasters, at Le Méridien in Dhaka. My topic was "Adopting the AI World: An Engineering Perspective", and yes, it says adopting, not adapting.

If you don't wanna read the whole thing, the slides are at the bottom.

![Speaker badge for the Dhaka Agile Conference 2026, 12 December, Le Méridien Dhaka](https://img.sglab.ioritro.com/image/c9319bb1-b82e-4fb1-9208-25a5a1791dd7.webp)

## Adopting, not adapting

Adapting is something that happens to you. Adopting is a choice you make, and it changes how you work as an engineer. AI is no longer an afterthought bolted onto the work, it's the vehicle for better efficiency and productivity, and it's also your companion while you do the work.

The room i was talking to is mostly engineers, and the world is a scary place for engineers right now. i said so on the first few slides: massive layoffs, roles being closed, positions that existed last year that are gone, engineering effort being refocused. The worst case is already here for a lot of people.

So what do we do about it? We can keep doing whatever we are doing and slowly get replaced, or we change how we work. That's the whole talk.

![Speaking at the podium during the talk](https://img.sglab.ioritro.com/image/dcbce1f6-4c07-4875-94ce-d2ba419e88f0.webp)

## The new role

Engineers are no longer "just" engineers. We are part of the whole product life cycle, and knowing what the code does is not enough anymore. Knowing what the product does, and why, is equally important.

If you don't know what the product does, adding features adds very little value, to the product or to you. That means knowing the product as a whole, the basics of where the market is going, and who the customers are and why they use it. You're not just an engineer, you're a product specialist engineer.

## The framework

The middle of the talk was one flow, from the idea to the delivery:

Idea → Understand → Gaps → Conflicts → Owners → Hold the leash → Test → Delivery

Shared knowledge sits underneath all of it, because it's what every engineer, and every AI, works from. i was clear on the slide that this is not a prescription, it's a philosophy. Take the parts that fit your team.

![Presenting "The framework: Everything is connected" slide](https://img.sglab.ioritro.com/image/170206bb-2baa-4041-bcc7-3981f7f4ea71.webp)

Each step has an AI part to it:

| Step | What you do | With AI |
|---|---|---|
| Understand | Find where the feature fits in the product and the system | Have it read the PRD against your codebase, docs and past tickets, and tell you what the feature touches |
| Gaps | Find what's missing between the feature and the rest of the product, before you build | Ask what the feature needs that the PRD doesn't mention: flows, data, edge cases |
| Conflicts | Map where it clashes with current behaviour, other features or the design | Have it trace the feature through the existing code and list every place current behaviour would change |
| Owners | Find who owns each gap and conflict | Turn each one into a clear question, in the language of the person who decides |
| Hold the leash | Check what the AI changed against the whole picture | Ask it to explain what it changed and what else that touches, then you decide if it fits |
| Test | Test the feature, not just the code | Have it draft test cases from the PRD and the app's real flows, not just from the code it wrote |

The example on the slides was a PRD that says "let customers split a payment". The PRD says split a bill across card and wallet, the system says refunds assume one payment per order, so partial refunds have nowhere to go. That one line is a conflict, and it comes with a question for the product owner: refund to the wallet first, the card first, or pro rata? That's the kind of thing you want to find before you build, not after.

## Knowledge can't live in one head

This is the foundation under the flow. Institutional knowledge belongs in shared knowledge bases that every engineer, and every AI, can use. AI is good at turning code, records and old docs into documentation that matches how the product actually works.

![The "Knowledge can't live in one head" slide on the main stage](https://img.sglab.ioritro.com/image/5dea7f4f-e939-4e87-9d49-fa34724c7e69.webp)

i gave a story from my own team for this one. We had a product that is years old, with no single source of truth. We dug in, matched what was written down against the code and the records using AI, and built a full spec system out of it. After that we built data sets from the specs to train a local model. Now anyone can ask, engineers, product managers, customer success, even the CEO, to check whether something can be done. It runs inside our own systems and gives reliable answers.

## Hold the leash

This is the one i care about most. You drive the AI, not the other way round. Don't just check the code it produced. Does it fit the whole picture? Does it change how the system behaves? And test the feature, not just the code, including how it works with the app as a whole.

i also went through some of the bad practices we have seen over the last two years.

## What to take away

Two things, for Monday morning.

1. Understand your domain. Not just the code, the business as well.
2. Make AI your companion. Use it to find the gaps in your understanding, and to plug them.

The last slide said it in one line: practical development, not just doing what was asked.

## The rest of the day

i got to connect with a lot of great people at the conference, and learned plenty of new things too. A few photos from around the hall:

![A session in the main hall, with attendees at round tables](https://img.sglab.ioritro.com/image/5fd7ab8f-bef9-4eb3-91ad-6f586fa408f1.webp)

![Selfie in front of the conference backdrop with another attendee](https://img.sglab.ioritro.com/image/a379eea9-b8be-4b99-a998-bf602b16a2c5.webp)

![A group photo on the conference stage](https://img.sglab.ioritro.com/image/8ca948ce-206e-4ec8-95f0-407decee1f74.webp)

My wife was in the audience too. Every time i looked up from the stage, i looked at her, and seeing her be proud of me was the best part of the whole experience.

## Thank you

Huge thanks to TechMasters for arranging this exchange of ideas, and to Agile Bangladesh for putting together the Dhaka Agile Conference 2026.

The slides are here: [Adopting to the AI World: An Engineering Perspective (PDF)](https://share.ioritro.com/wAWPdugf3D/Adopting-to-the-AI-World-An-Engineering-Perspective.pdf)
