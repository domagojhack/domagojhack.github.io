---
layout: post
title: Distilling complexity — the facts our models quietly rely on
date: 2026-12-14
description: A plain-language tour of our new Ecological Modelling review — why ecology should write down its stylized facts, how they push theory forward, and how AI can help check them against the literature.
category: ecology
tags: [stylized facts, DEB, ecological modelling, theory, AI, LLM]
---

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.html path="assets/img/blog/distilling-complexity-ga.svg" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    Graphical abstract: from hidden assumptions to an explicit, auditable catalogue of stylized facts.
</div>

Every ecological model is built on a few things the modeller simply assumes are true. Big animals eat more than small ones, but not proportionally more. Growth slows down as an animal approaches its full size. A hungry organism doesn't stop burning energy the moment food runs out; it lives off its reserves for a while. Eggs and newborns are rarely just miniature adults.

Most of the time these statements are never written down as assumptions. They sit in the introduction of a paper, behind a citation to a classic study from the 1970s, or simply in the head of the person building the model. They feel too obvious to state.

Our new review in *Ecological Modelling*, written with colleagues from the Ruđer Bošković Institute and the University of Osijek, argues that this is a mistake. These quiet assumptions should be written down, given a name, and checked. The name we use is **stylized facts**.

## What is a stylized fact?

A stylized fact is a broad pattern that holds well enough, and often enough, that any decent theory is expected to reproduce it, even though it is not true in every single case.

The term comes from economics. In the 1960s the economist Nicholas Kaldor listed a handful of long-run regularities of economic growth: output per worker keeps rising, the share of income going to labour stays roughly constant, and so on. None of them hold perfectly in every country and every decade, but any serious growth model was expected to explain them. Later, people studying financial markets did the same thing: returns have "fat tails" (extreme days happen far more often than a bell curve would predict), and calm and turbulent periods cluster together. If a market model can't produce those patterns, something is wrong with the model.

The key word is *stylized*. A stylized fact is a simplification on purpose. It throws away the noise and keeps the shape.

## Ecology already thinks this way, just not out loud

Ecologists use this kind of reasoning constantly. Pattern-oriented modelling explicitly asks a model to reproduce several observed patterns at once. Allometric scaling, the idea that metabolic rate rises with body mass but more slowly than mass itself, is a classic stylized fact. So is the typical shape of a growth curve, or the observation that plant diversity often peaks at intermediate productivity.

What ecology mostly does *not* do is call these things stylized facts, collect them in one place, and keep track of how well each one is supported. The reasoning is everywhere, but it is implicit. That is the gap the paper addresses.

## Why giving them a name matters

Writing a pattern down as a clear, numbered statement sounds like bookkeeping. It turns out to change what you can do with it.

**You can search for it.** Which models assume that intake scales with surface area? Which ones assume something different? Today, answering that means reading every methods section by hand.

**You can compare it.** Two research groups may both say they assume "growth slows with size", but mean slightly different things. Written down side by side, the difference becomes visible, and often turns out to explain why their models disagree.

**You can check it.** How much real evidence supports this pattern? For which groups of organisms, which temperatures, which life stages? Where has it been shown to fail?

The assumptions that are never stated are exactly the ones that are never tested. A model can fit data beautifully while resting on a pattern that only holds for, say, cold-blooded animals at moderate temperatures. If that pattern is explicit, the boundary is visible. If it is implicit, it is a trap for the next person who reuses the model in a different setting.

## Case study: Dynamic Energy Budget theory

To make this concrete, we used Dynamic Energy Budget (DEB) theory as our main example. DEB describes how an individual organism takes up energy from food and splits it between maintenance, growth, maturation and reproduction, across its whole life cycle. It is unusual in ecology because it was built openly on a list of stylized facts from the very start. Its founder, Bas Kooijman, wrote the patterns down first and then built a theory that could reproduce them.

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.html path="assets/img/blog/distilling-complexity-deb.svg" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    How the standard DEB model builds stylized facts into its structure, and where it gets applied.
</div>

That history makes DEB a good place to watch how explicit stylized facts actually move a theory forward. We found three distinct ways it happens.

**Expansion.** A new pattern is noticed, and the theory grows to account for it. For example, extending the framework to cover how organisms respond to toxicants or to low oxygen meant adding new stylized facts and new parts of the model, without changing the core.

**Adjustment.** An existing pattern turns out to be too broad. Instead of "this always happens", it becomes "this happens when…". The sweeping statement is refined into a conditional one, and the theory gets a sharper description of when it applies.

**Structural change.** Sometimes evidence piles up that cannot be handled by refining a statement. Then the structure of the theory itself has to change. This is rarer and more painful, but it is how theories make real leaps.

## Exceptions are not failures

One idea from the paper deserves its own section, because I think it is the most useful one.

When data contradict a stylized fact, the instinct is to say the theory is wrong. Usually that is not what is going on. A counterexample tells you *where the theory stops working*. Some organisms don't follow the usual growth pattern because they keep growing their whole lives, or because they live in conditions far from what the pattern was based on. That doesn't invalidate the pattern for everyone else. It marks the edge of its territory.

Mapping those edges carefully gives each theory a clear domain of applicability. And once domains are clear, different theories can coexist honestly. One theory covers these organisms under these conditions; another covers a different set. We call this *accountable theoretical pluralism*: several theories side by side, each explicit about what it assumes and where it works, rather than competing camps each claiming to explain everything.

## Checking the evidence: too much literature for any team

So how well supported are the stylized facts behind DEB? To answer properly, you would need to read the relevant literature for each one, which for some facts means thousands of papers spread across decades and disciplines. No author team can do that by hand for dozens of statements.

In the paper, we did what a small team realistically can: a structured confidence assessment, where each author rated how well supported they believed each stylized fact to be. This covered DEB's core facts plus a set of extra statements the panel put together. We are open about the limits of this: any small panel carries its own blind spots and biases.

Alongside the paper, I built a first step towards doing better. It is an AI pipeline that combines literature search with a large language model. For each stylized fact, it pulls relevant papers from very large collections of scientific literature, reads them, and gives the fact a support score. Crucially, every score is traceable: you can see exactly which papers it is based on and what they said. The first version covers 62 stylized facts in three areas: the core DEB facts, how organisms respond to low oxygen, and the physiology of phytoplankton. It is openly available as [AdvanDEB/SFSupport on Zenodo](https://zenodo.org/records/21039726).

## Where this should go next

The bigger proposal in the paper is something no single group can build alone: a **shared, community-curated catalogue of stylized facts** for ecology.

The division of labour is simple. Machines are good at sweeping millions of documents and finding the evidence. People are good at judging whether that evidence actually means what it seems to, and at spotting when a pattern needs to be split into two. A shared catalogue would let any modeller look up the patterns their model rests on, see how well supported each one is, and see where it has been shown to fail. Over time it would also show which patterns are most often relied on with the least evidence behind them, which is a pretty good map of where new experiments are needed.

## A small exercise

If you build models, try this: write down, as plain sentences, the five patterns your current model can't live without. For each one, ask how confident you are and what that confidence is actually based on. A paper you read? Something your supervisor said? A plot you remember?

It tends to be an uncomfortable afternoon, and a very useful one.

---

**Paper:** Klanjšček T., Hackenberger D.K., Đerđ T., Geček S., Klanjšček J., Haberle I., Terzić I., Pečar Ilić J., Bavčević L., Hackenberger B.K. (2027). Distilling complexity: stylized facts as explicit, auditable foundation for ecological theory and modeling. *Ecological Modelling* 523, 111864. [doi:10.1016/j.ecolmodel.2026.111864](https://doi.org/10.1016/j.ecolmodel.2026.111864)

**Pipeline and data:** [AdvanDEB/SFSupport (Zenodo)](https://zenodo.org/records/21039726)
