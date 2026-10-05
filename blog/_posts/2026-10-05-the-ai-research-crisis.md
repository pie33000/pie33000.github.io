---
layout: post
title: "The AI research crisis"
date: 2026-10-05
category: Essay
summary: "When agents can implement, run and explain an experiment, what is left of the process that turns a student into a researcher? Notes on cognitive debt and the academic purpose crisis."
---

> **Disclaimer:** This blog post is only my own viewpoint after talking with a lot of students and researchers (Undergrad, Graduate, PhD, Postdoc, Teachers).

## Introduction

When I joined NYU in September 2025, research already felt like a field in transition. But I did not expect the way we work to change so quickly.

I graduated in France with a degree in applied mathematics and a minor in computer science and AI. Since joining NYU, I have been working at the CILVR Lab on different projects, mainly at the intersection of robotics and AI.

When I joined the lab, the day-to-day research process looked very different from what it does today. There was a real sense of excitement around robotics and AI: we were working in a field that seemed increasingly capable of reshaping not only the digital world, but the physical one as well.

At the time, we were practicing what Professor Pinto called "slow research": taking the time to identify questions that actually matter, understand the literature, design careful experiments, and learn from failure rather than optimizing only for speed or publication output. A typical day was split between reading papers, designing and running experiments, and discussing results with other researchers. At the time, this simply felt like research.

## The context

But starting in March 2026 with the revolution of AI agents like Claude Code or Codex, I started to code less and spend more time in the literature review, experimentation design and code review process.

I was actually one of the last people in the lab to adopt these tools. At first, they still required substantial steering and code review. But as the models improved, that started to change. I found myself coding less and reviewing more.

Then, for the first time in both my academic and industry experience, I started hearing a sentence that surprised me:

> **"I don't know, Claude did that."**

That sentence made me question what happens to the role of a researcher when experiments can be implemented and executed without the researcher fully understanding what happened underneath. Recently, I was reading the book *A Brief History of Intelligence* by **Bennett**: "By trying to skip simple planes and directly build a 747, they risked completely misunderstanding the principles of how planes work". The analogy feels increasingly relevant to AI-assisted research. Agents can sometimes take us directly to the "747": a working implementation, a successful experiment, or even a plausible explanation. But if you never built the glider, you may not know which parts actually make the system fly. Speed is incredibly seductive. But the time saved by AI only becomes intellectually valuable if we reinvest some of it into understanding.

At the same time, the systems themselves were becoming capable of performing tasks that previously required specialized research pipelines. We started seeing demonstrations of general-purpose models performing robotics tasks in zero-shot settings, sometimes matching or outperforming specialized policies. I want to add some nuance here, since this is highly dependent on the task. The point is not that specialized robotics research has become obsolete it clearly has not but that these demonstrations changed the psychological landscape for young researchers. If a general model can suddenly solve a problem you expected to spend years working on, what exactly should you work on next?

This was the beginning of what I came to think of as an *academic purpose crisis*: the growing uncertainty among young researchers about their role when AI can perform more and more of the technical work that once defined research.

I started to see more and more people feeling lost, without any real research purpose. I saw people becoming worried and doubting the purpose of doing research in robotics or AI.

Before developing my own point of view in more detail, let's first analyze the root cause.

## The essence of the problem

For me, the shift first became visible through coding. The immediate benefit was obvious: researchers could implement ideas faster, run more experiments, and move toward publishable results more quickly.

This setup is highly efficient for experienced researchers or late-stage PhD students. They have accumulated enough experience to leverage this boost in productivity. For the new generation, it may seem like a boost in efficiency at the beginning, but in the end, it can become technical debt and, even worse, cognitive debt. By *cognitive debt*, I mean obtaining a result without acquiring the understanding that would normally come from producing it yourself. Like technical debt, it may not hurt immediately. The cost appears later, when you need to debug an unfamiliar system, interpret a surprising result, or decide what experiment to run next. The risk appears when researchers begin delegating not only implementation, but also careful reading, experimental design, and interpretation. At that point, AI is no longer just accelerating the work; it can start replacing parts of the reasoning process itself.

This is not an argument against AI. I use these tools every day, and I think they are extraordinarily valuable. The question is how to use them without outsourcing the thinking we are trying to develop.

Science is not about writing papers. Writing can help clarify your thoughts, but the core of science lies elsewhere: identifying the right question, formulating hypotheses, designing experiments to test them, and iterating based on what you learn. This process forces you to challenge your assumptions, understand your failures, and gradually develop scientific judgment.

AI changes this learning loop because it can remove exactly the moments that once forced researchers to think: implementation failures, unexpected results, debugging, and the need to translate an idea into a working system. Coding is not valuable for its own sake, but it has traditionally been one of the ways researchers develop a deep understanding of a model: how its architecture works, where it fails, which parameters matter, and which new ideas emerge through implementation, debugging, and experimentation.

The consequences of this shift may already be starting to appear at a larger scale. What begins as cognitive debt at the individual level can eventually become a problem for the research community itself: producing more work does not necessarily mean producing more understanding.

The recent debate around ICLR 2027 is a good example. More than 60,000 abstracts were reportedly registered, although this should not be confused with the final number of valid submissions. At the same time, ICLR introduced new submission limits and explicitly raised concerns about low-quality and AI-generated papers, what is increasingly referred to as "AI slop." I don't think submission volume itself proves that AI is degrading science. But it illustrates the broader tension: when producing a plausible paper becomes dramatically cheaper, publication output becomes an even weaker proxy for scientific understanding. In the future, I wouldn't be surprised if publishing a paper required researchers to defend their work in front of a review committee, much like a PhD student defending a thesis.

## My opinion

I don't think AI created this problem from scratch. Academia has always produced large amounts of incremental research: work that makes small extensions to existing ideas rather than opening fundamentally new directions. That is not necessarily a bad thing.

Incremental research has historically served another important purpose. For young researchers, it is often how they enter a new field, learn its methods, understand its limitations, and gradually develop their own way of thinking. You reproduce existing work, modify it, fail, debug, read more, and try again. The scientific contribution may be incremental, but the learning process is not.

This is where AI changes the equation. If agents can perform much of the implementation, experimentation, and iteration involved in incremental research, young researchers may still produce results without going through the process that once helped them build expertise.

So, is AI going to kill academic research? I don't think so. But it may force us to reconsider how researchers are trained.

> **When execution becomes abundant, judgment becomes scarce.**

The difficult part of research increasingly becomes knowing which questions are worth asking, recognizing when a result is surprising, understanding what assumptions matter, and deciding what direction is worth pursuing. These abilities come from experience, knowledge, intuition, and scientific judgment and they are much harder to automate or acquire quickly.

The real question is no longer whether researchers should use AI. We will. The question is how to use it without automating away the process through which we learn to become researchers in the first place.
