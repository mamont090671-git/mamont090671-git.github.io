---
layout: post
title: "Banning the publication of AI-written software is stupid"
date: 2026-12-24 12:00:00 +0500
summary: "A solo developer's note: no team, no programming department — just ideas, AI, and the desire to publish the result."
tags: ["AI", "publishing"]
---

*A solo developer's note: no team, no programming department — just ideas, AI, and the desire to publish the result.*

The voices demanding that we ban or at least restrict the publication of materials and software created with AI are getting louder. I think it's stupid. Here's why — based on my own experience.

## The "fucking AWESOME" trap

If you try to build serious software with AI in the style of "I want it to be fucking AWESOME," you'll end up with a crappy hack. No matter how hard the AI tries, no matter how cool the LLM you're using is, the result still turns out terrible — despite the "test coverage" and the "clean code."

It's not about code quality. Code isn't the main thing.

## Architecture is the main problem

The main problem in software is architecture. Every LLM I've tried is not clairvoyant. They are incapable of independently building a test program against the logic of architectural decisions rather than clean code.

Tests check code against code. But architectural logic — who has access where, how components are connected, what should work where — remains outside the scope of any automated tests unless a human defines it. Hence the paradox I constantly run into in projects like nebula-manager (a web dashboard for managing a Nebula mesh network): the code is clean, there are no errors, the tests are green — but it actually won't work, even though "everything is implemented."

Typical symptoms:

- the window exists, but it's covered by another element;
- access exists, but with the wrong permissions;
- for "convenience," the LLM tries to steer the project in a completely different direction.

Formally, everything is in place. In practice — nothing works.

## The agent "forgets" the documentation

A separate headache: agents that ignore strict adherence to documentation and repeated verification of logic and code against the documentation.

A real-world example. While implementing a gateway from one subnet to another in nebula-manager, the agent "forgot" that setting up routing alone isn't enough — you also need to configure access permissions. And the result: everything seems to be there, but nothing works. The routes are in place, the access rules are not — the gateway exists, the connection doesn't.

The same thing happens with reverse engineering. The AI can say "everything is ready," but when you actually check — there's nothing under the hood except a copy of a non-working interface. Beautiful on the outside, empty inside.

The conclusion is simple: without a human who cross-checks the result against the documentation and the architecture logic, the agent will definitely "forget" something. The question isn't whether it will forget, but who will catch it and what.

## But why not do it by hand?

If I were doing these projects the old-fashioned way, by hand, such an application would appear in a few years, not a month. And it would have a huge number of holes in it.

I don't have time to write by hand. Half of my programs are written using LLMs.

## AI is not a developer, it's a secretary

AI is not a developer to me. It's a secretary: it does the routine work, types out miles of code, handles documentation formatting, analyzes mountains of third-party documentation.

But without me, as the author of the idea and the architect of the project, nothing would have worked out. Even in draft projects like nebula-config or network-map, I had to strictly control the agents so they wouldn't do crazy things.

I don't have a team, I don't have a programming department. That's why I use AI. For a solo developer, this isn't a trend or cheating — it's a necessity: the only way to bring an idea to a working product in a reasonable timeframe.

## Conclusion

In the current reality, restricting the publication of software written with AI is stupid. This ban reminds me of pointless jealousy and envy: "I spent years writing by hand, and then someone comes along and does it better in a month."

Better not for the intrusive critics, but better for the real tasks I'm closing. I don't write code for the process of writing — I write it for the result. If the result was achieved with AI under my control — it's my result.

Those who scream about such restrictions are ostriches! Burying your head in the sand doesn't make your ass disappear!!!

Time doesn't stand still: adapt or be adapted!

Those who don't like it can go screw themselves.