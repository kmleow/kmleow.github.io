---
title: "The Year I Stopped Writing Code: Orchestration, Harnesses and the End of the Craft I Loved"
description: "A year-end reflection from a software architect who wrote no code in 2026: what replaced the craft, why the harness is the new moat, and why accountability still sits with humans."
pubDate: 2026-12-31
heroImage: "/images/heroes/the-year-i-stopped-writing-code.svg"
heroAlt: "Three-step flow from Intent (explicit ask) to Harness (context) to Outcome (verified), titled I Stopped Writing Code"
category: "Engineering Leadership"
tags: ["AI", "Software Architecture", "Orchestration", "Engineering Leadership", "Harness Engineering"]
author: "Leow Kah Man"
---

## Where the year ended up

In 2026 I did not write a single line of code.

That was the end of a long taper rather than a sudden break. I have been in a software architect role for a decade, writing less code each year, and 2026 is the year it reached zero. What forced the final step was pressure to deliver. Pressure forces adaptation. I found myself running three or more features concurrently, and the arithmetic stopped working. I could not review every line that three parallel streams produced. Reviewing code line by line, a practice I held as a professional baseline for most of my career, became infeasible rather than merely inconvenient.

I want to be precise about what I am claiming. I am not claiming software no longer matters. I am claiming that the part of the work I personally spent decades getting good at has moved somewhere else, and that I had to move with it.

## The part of engineering I loved is dead

I have written .NET since the framework betas, and for the last decade my role has been architecture rather than daily coding. I enjoyed the craft: naming things well, shaping a small function until it read like a sentence, arguing about patterns and boundaries. I wrote about it on this site.

That craft, writing code that another human would enjoy reading, is no longer where outcomes are decided. I am not going to pretend otherwise, and I do not think we should cling to it. Grieving it is reasonable. Defending it as though it still determines who wins is not.

The craft I loved has been automated. What remains is the judgement the craft used to teach me.

## What changed in my daily work

Some concrete shifts in my own routine:

- **Concurrency over depth.** I run several features at once and spend my time directing and checking, not typing.
- **Tests at volume.** The usual problem was too few tests. Now thousands can be written in a day, and the problem has inverted into too many. Curating what the tests actually prove has become the work.
- **Hobby projects finished.** Side projects I had procrastinated on for years were built in hours, sometimes days. I am not ready to talk about them yet.
- **UI is no longer a wall.** I was never good at UI development. With AI as the execution harness, I can now ship interfaces I would previously have avoided. I do not think this replaces specialist designers and front-end engineers. It lets a generalist like me get unblocked in a stack I do not know, and I still know the difference between my output and a specialist's.
- **Art on demand.** Nobody wants to read a website that is only text. Illustration that once required a commission can now be generated in seconds, and that changes what a reasonable publication looks like.
- **Consumption.** I no longer watch long YouTube videos. I ask AI to summarise them and read the summary.
- **Thinking away from the desk.** I can discuss my next project with an AI while out on a brisk walk. The desk is no longer where the design conversation happens.

## Accountability does not delegate

When something breaks, an AI cannot be held accountable. A human is. That sentence shapes most of how I now work.

Stronger models are good at guessing missing requirements, and that is exactly the risk: they can guess confidently and wrongly about what I expected. A better model does not remove the need to be explicit. It raises the cost of being vague, because the wrong assumption now arrives polished and plausible.

So the skill that matters is stating intent clearly, including the constraints I would previously have carried in my head.

## The harness is the competitive moat

If craft is not the differentiator, what is? My view: how well you orchestrate AI, who builds the best harness around it, and how many daily operations you can move to AI at equal or better outcomes.

By harness I mean the written context that removes guesswork. Mine describes, among other things:

- The collection of repositories and the purpose of each, so the agent knows which one to work in.
- The environments we have and which version runs on each.
- The branching strategy.
- How to build and deploy.
- Where to find information: the sources of truth for requirements, runbooks and documentation.
- Common gotchas, and the non-standard, organisation-specific ways of doing things that a model would otherwise trip over, because nothing in its training data could tell it.

The economic point is the one I find most useful: **removing guesswork lets a less capable model reach the required outcome faster and cheaper.** A frontier model with no context burns tokens guessing. A modest model with a precise harness can often do the job. The harness is a cost lever as much as a quality lever.

I also have no way to verify code line by line at this throughput, so I verify behaviour. I validate usability, not the code.

## Architecture did not die, the accumulated polish did

Software architecture is not gone. Good architecture is still required: boundaries, trust zones, data contracts, cost ceilings. These become the constraints you hand to the AI.

What has lost value is the slowly accumulated polish: the pattern catalogue knowledge and years-of-experience reflexes that used to take a decade to build. AI can advise on those well when it is given the right context. That ties back to orchestration. The scarce skill is giving the right context and judging the result, not remembering the right pattern.

## What happens when AI costs more than labour

Today AI is often cheaper than people for many tasks. Suppose that reverses and AI becomes more expensive than labour. Then, in my view, the long-standing logic of outsourcing to lower-cost labour markets weakens further, because the cost advantage that justified it shifts to whoever uses AI most efficiently. Cost efficiency of tokens then matters as much as cost efficiency of people.

## My 2027 prediction

I will write this down so I can revisit it next December: **we will see more solo and two-person companies challenging established players.** Both small and large firms have access to the same AI. The difference is how quickly each can turn a decision into a shipped change. A very small team has few layers between a decision and an action. A large organisation, however capable its people, often has to carry a decision through many layers of approval, and that takes time.

I want to be clear that this is not criticism of any specific company or of the people in large organisations. They carry real responsibilities, such as security, compliance and customers at scale, which a two-person company does not yet face. My claim is about structure and speed under shared tooling, and I may be wrong.

## Takeaways for engineering leaders

1. Treat the harness as a first-class engineering asset, owned and versioned like code.
2. Move craft into specifications, tests, guardrails and observability.
3. Be explicit. Better models make vague requirements more dangerous, not less.
4. Keep a named human accountable for every AI-delivered change.
5. Watch token economics. They influence tooling and cost decisions more than most of us expected.

I would like to hear where peers disagree.
