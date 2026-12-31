---
layout: post
title: "A Year I Could Not Have Predicted: From Self-Doubt to Tokyo"
date: 2026-12-31 19:00:00 +0900
description: "My first full year of PhD research, from Tübingen and Barcelona to Tokyo."
permalink: /2026-reflection/
---

*December 31, 2026 · Tokyo, Japan*

Around this time last year, I could hardly have imagined that I would be closing 2026 halfway across the world from home, doing a research internship at Sony.

I was six months into my PhD at [IMPRS-IS](https://imprs.is.mpg.de/) and had zero results. As the only researcher at my institute working on speech, I was still finding my way into a new research topic&community. Navigating the data privacy requirements of clinical research meant spending those first months developing ideas without being able to run any experiments. With no results to show, I increasingly found myself questioning my decisions and everything felt just dark.

## The First Glimpse of Light

After encountering the Interspeech talk of [Prof. Noerth](https://lme.tf.fau.de/persons/elmar-noeth/) and e-VoiceNet, I connected to [Paula](https://lme.tf.fau.de/persons/perez/) and had the opportunity to present my research ideas at a lab meeting at [FAU](https://lme.tf.fau.de/). As I mentioned, I had exactly zero experimental results to show, just literature review and research ideas. Yet, the encouragement and team-spirit I received that day gave me the confidence I needed.

With Paula's support and the remarkable patience of my co-authors (they had to endure five different versions of the manuscript and my repeated requests for feedback), we submitted what would eventually become my first Interspeech paper asking “Can we learn something from these hierarchical scores and different cognitive tests to detect cognitive decline early on?” We found they show distinct performance pattern across hierarchy based on their task nature (open vs closed ended) and hand-crafted features are not just “good to have” but can outperform self-supervised learning embeddings sometimes.

> **Paper:** [Beyond Binary: Speech Representations Across the Cognitive Score Hierarchy](https://www.isca-archive.org/interspeech_2026/kopar26_interspeech.html) — *Interspeech 2026*

## A Conference, a Birthday and An Unexpected Opportunity

Then came [ICASSP 2026](https://2026.ieeeicassp.org/) in Barcelona.

<figure>
  <img src="../icassp-barcelona.webp" alt="At ICASSP 2026 in Barcelona" width="720" loading="lazy">
  <figcaption>May 2026 · My first scientific conference, ICASSP in Barcelona.</figcaption>
</figure>

Despite having no paper to present, my supervisor, [Kerstin Ritter](https://www.hertie.ai/machine-learning/team/members/kerstin-ritter), supported me in attending the conference to get to know the research community. Coming from biomedical research, I just knew journal publications and was yet to discover what a conference of this scale looked like.

After spending the first day thoroughly lost, I decided to prepare a rather ambitious, minute-by-minute schedule of the sessions and posters I wanted to attend.

Tedious? Absolutely. Worth it? More than I could have anticipated.

It was at one of those posters that I met [Alkis](https://koudounasalkis.github.io/), who would later become my mentor at [Sony R&D](https://www.sony.com/en/SonyInfo/technology/) in Tokyo.

One thing I have come to appreciate about conferences is how naturally meaningful connections can form around a poster or waiting in line for lunch... Industry booths are wonderful places to explore opportunities, but there is something particularly special about meeting someone because you both happen to be curious about the same scientific direction.

If I remember correctly, it was on my 26th birthday, during ICASSP, that Alkis mentioned there might be an internship opportunity at Sony.

<figure>
  <img src="../birthday-barcelona.jpg" alt="Celebrating my birthday in Barcelona" width="420" loading="lazy">
  <figcaption>May 2026 · Turning 26 in Barcelona.</figcaption>
</figure>

I genuinely thought he was just being nice.

For those familiar with impostor syndrome, you might appreciate that I spent the next couple of weeks convincing myself there was no point in applying, as I was certain I stood no chance with one paper only, and that about pathological speech.

Shortly after returning to Germany, I found myself navigating a particularly challenging period in my personal life. Somewhere between all the uncertainty and a rather pragmatic "Well, what do I have to lose?", I finally submitted my application.

I am very glad I did.

## Learning to Question What Our Models Learn

Meanwhile, I was working on my second paper, this time for [SLT 2026](https://attend.ieee.org/slt-2026/). It was my first experience working with multilingual speech data from people with Parkinson's disease.

Our previous work had investigated whether speech could reveal cognitive decline. This time, I wanted to understand something more fundamental: **Are the signals our models learn actually disease-specific?**

Investigating what survives when speech models are transferred across different data distributions (here organised in 5 scenarios, tested on 9 SSL encoders) we showed that a PD classifier can distinguish pathological speech from healthy but fails to distinguish between pathologies.

A model that performs well is not necessarily a model that has learned what we intended it to learn.

> **Paper:** [Motor, Cognitive, or Corpus? What Survives Cross-Lingual Transfer in Speech-Based Parkinson's Detection](https://arxiv.org/abs/2608.13425) — *SLT 2026*

When the acceptance from Sony came, I was beyond thrilled. It also marked the beginning of several weeks of paperwork and uncertainty surrounding the practicalities of temporarily relocating to Japan as an international researcher based in Germany.

A very heartfelt thank you to the [immigration office in Tübingen](https://www.tuebingen.de/verwaltung/dienststellen/auslaenderamt) for making this process possible!

## Beyond Prediction

Over the summer, I also ventured into unfamiliar territory again, getting my hands on hardware to develop privacy-preserving, on-device conversational AI agents.

This brought me closer to the question that originally motivated my PhD: **Can conversational AI make cognitive and mental healthcare more accessible?**

It was my first hands-on experience with dedicated AI hardware, and I developed a newfound appreciation for the complexities of licensing, copyright and the legal considerations of building systems intended for real-world use.

(More on this in an upcoming demo paper, for which I am still looking for a suitable venue. If you have made it this far and have any suggestions, I would genuinely appreciate them. :))

## The September Madness

Then came September.

The Interspeech camera-ready deadline, the SLT rebuttal and the ICASSP submission somehow all found their way into the same week.

Our ICASSP submission was particularly special to me. Having investigated what speech models learn and whether those signals generalise, I wanted to understand what actually drives their predictions.

**What if we kept the speaker, their words and their cognitive condition exactly the same, but just changed the acoustics of the room?**

We found that introducing background noise or reverberation could change Alzheimer's disease predictions more than 50%, even though nothing about the patient's underlying condition had changed.

This was my first venture into developing a more mathematically grounded methodology involving counterfactual interventions and mechanistic interpretability, and probably the paper that challenged me most so far.

A very special thank you to [Sam](https://samgijsen.github.io/) and Alkis, who patiently went through countless iterations of the methodology with me, helping me make it both rigorous and clearly written, which was praised by all reviewers.

Mind you, my internship at Sony with Alkis had not even started, yet we had our first submission!

> **Preprint:** [Beyond Decodability: Do Acoustic Factors Drive Predictions in Speech-Based Alzheimer's Assessment](https://arxiv.org/abs/2610.01846) — *Submitted to ICASSP 2027*

## Two Flights That Changed My World

October was the month I travelled outside Europe for the first time in my life.

First, to Sydney for [Interspeech](https://interspeech2026.org/en-AU), and barely a week later, to Tokyo to begin my research internship at Sony R&D.

Sydney was also where I presented my very first scientific poster. I believe I managed about two hours of sleep the night before out of sheer excitement. Thankfully, my poster session was on the first day of the conference!

<figure>
  <img src="../interspeech-poster.jpg" alt="Discussing my research poster at Interspeech" width="720" loading="lazy">
  <figcaption>September 2026 · My first poster presentation at Interspeech in Sydney.</figcaption>
</figure>

<figure>
  <img src="../interspeech-koala.jpg" alt="A group photograph with the koala mascot at Interspeech" width="420" loading="lazy">
  <figcaption>September 2026 · A memorable moment at Interspeech with fellow researchers.</figcaption>
</figure>

At Sony, I took a step beyond clinical speech processing and into the world of general-purpose models.

<figure>
  <img src="../sony-tokyo.webp" alt="Sony office building in Tokyo" width="420" loading="lazy">
  <figcaption>October 2026 · A new research chapter at Sony R&D in Tokyo.</figcaption>
</figure>

Interestingly, although the application had changed considerably, I found myself returning to familiar scientific questions, more on this soon!

Moving from prediction to interaction has opened up an entirely new set of questions for me, many of which I hope to explore in 2027.

December then brought me to Palermo for SLT. Looking back at the person who arrived at ICASSP without a paper and with very little idea of how scientific conferences worked, it felt particularly special to return to this community and actually be recognized by many people as a contributing researcher. I understood from first hand how important the small conferences also are, SLT was informative but also it was very human and easy to connect with people, kind of like a sleepover with quite amazing people whom you share similar curiosity in life!

<figure>
  <img src="../slt-palermo.webp" alt="Presenting my Parkinson’s disease research poster at SLT" width="420" loading="lazy">
  <figcaption>December 2026 · Presenting our cross-lingual Parkinson’s disease research at SLT in Palermo.</figcaption>
</figure>

## What Does It Mean To Be Away From Home?

After seven years of living abroad, I thought I had a fairly good understanding of what it meant to be away from home.

Tokyo challenged that assumption.

I realised just how much Germany had become home to me and how different it feels to navigate a country where you can barely understand the language or even read the signs around you.

Yet, I have come to cherish so many of my everyday encounters here, the warmth of the people I meet, and my newly acquired ability to say “sumimasen” at an impressive frequency!

I already have a growing list of things I know I will miss dearly when I return home.

## Looking Towards 2027

Looking back, I spent much of 2026 questioning what our models had actually learned, how well they would generalise to unfamiliar environments and how they would respond to uncertainty.

Somewhere between Tübingen, Barcelona, Sydney, Tokyo and Palermo, I suppose I was figuring out much of the same about myself.

I have shared surprisingly little of my research journey publicly this year, I somehow felt it to be showing off? In 2027, I would like to change that and step out of my comfort zone of silence. I want to write more about the questions behind my research, the experiments that did not work, the findings that surprised me and the ideas I am still trying to make sense of.

2026 was everything I could not have anticipated.

Sometimes, I still have this strange feeling that I will wake up in Istanbul, running late for high school, and discover that all of this was just a very elaborate dream.

There is still so much I want to learn, build and understand. And I am deeply grateful to the collaborators, mentors and friends who have accompanied me through this rather extraordinary year.

**Being a scientist is deeply personal to me.** It is not just a job; it has become part of how I experience the world.

Happy New Year from Tokyo, on my way to convenience store to buy the last forgotten items for the new year’s celebration!
