---
layout: post
title: "A Year I Could Not Have Predicted: From Self-Doubt to Tokyo"
date: 2026-12-31 19:00:00 +0900
description: "My first full year of PhD research, from Tübingen and Barcelona to Tokyo."
---

*December 31, 2026 · Tokyo, Japan*

Around this time last year, I could hardly have imagined that I would be closing 2026 halfway across the world from home, doing a research internship in industry.

I was six months into my PhD at IMPRS-IS. Six months might sound short in retrospect, but back then, it was literally my entire PhD. :)

I’d come to computer science by way of molecular medicine. What I wanted to know was whether conversational AI could help make cognitive and mental healthcare more accessible. I started with a question I thought I could get my hands around. What can we learn about someone’s cognitive abilities from their speech?

I was the only person at my institute working specifically on speech. While we worked through the privacy requirements for using clinical recordings, I spent months developing ideas I couldn’t yet test. With no results to show, I increasingly found myself questioning my decisions.

Then I got to present my ideas at a lab meeting at FAU with Paula Andrea Pérez-Toro. I had exactly zero results to show. I still remember how much it meant to have people who knew the field get excited about the questions themselves.

With Paula’s encouragement and the patience of my co-authors, who I believe read five versions of the manuscript and kept answering my requests for feedback, we submitted my first Interspeech paper.

Across 5,754 recordings of cognitive assessments, we found that the kind of speech task mattered. So did the question we asked of the recording. Learned speech representations generally worked better for predicting finer-grained scores. For classifying mild cognitive impairment, hand-crafted acoustic features came out ahead.


**Interspeech 2026** — [Beyond Binary: Speech Representations Across the Cognitive Score Hierarchy](https://www.isca-archive.org/interspeech_2026/kopar26_interspeech.html)


## A very tedious schedule

My supervisor, Kerstin Ritter, supported me in going to ICASSP in Barcelona even though I had no paper to present. It was my first scientific conference. Coming from biomedical research, I was familiar with journal submissions. I was completely unprepared for the sheer size of ICASSP.

After getting thoroughly lost on day one, I sat down and made a minute-by-minute plan of the sessions and posters I wanted to see. It took ages. I found it incredibly boring.

One of those posters is where I met Alkis Koudounas, who would later become my mentor at Sony.

If I remember correctly, it was on my 26th birthday when he mentioned there might be an internship opening. I genuinely thought he was just being nice. For the next couple of weeks, I did absolutely nothing about it. I was that sure I didn’t stand a chance.

There’s something lovely about meeting someone at a poster. You’ve both stopped in front of the same piece of research. You already have something to talk about. In our case, that conversation eventually led to the internship I spent weeks talking myself out of applying for.

Back in Germany, I was going through a difficult time personally. At some point I thought, *Well, what do I have to lose?* And I finally applied.


## What was the model picking up?

While I waited, I started working with multilingual Parkinson’s speech data for the first time. I wanted to know which patterns a model trained in one language could still recognise in another.

One result stayed with me. In a new dataset, our Parkinson’s classifiers gave similarly high probabilities of Parkinson’s to speakers with Parkinson’s disease and to speakers with dementia. How specific to Parkinson’s was the signal we had found?


**IEEE SLT 2026** — [Motor, Cognitive, or Corpus? What Survives Cross-Lingual Transfer in Speech-Based Parkinson’s Disease Detection](https://arxiv.org/abs/2608.13425)

Then Sony offered me the internship. I was beyond thrilled. I also had several weeks of paperwork ahead of me to figure out how to move temporarily to Japan as an international researcher living in Germany. I’m very grateful to the immigration office in Tübingen for making that process as smooth as possible.

That summer I got to work directly with hardware for the first time, building DIPSy, an on-device conversational agent for structured mental health interviews. It brought me back to the part of my PhD question that had drawn me to speech in the first place. What would it take to hold a useful conversation while keeping sensitive data on the device?

I learned quite a bit about licensing and copyright along the way, too. We’re preparing a demo paper, and if you’ve made it this far and have a favourite venue for a project like this, I’d love to hear from you. :)


## Same speaker, same words, different room

September brought the Interspeech camera-ready, the SLT rebuttal and the ICASSP submission within a few weeks of one another.

For the ICASSP paper, we took a recording, kept the speaker and their words exactly the same, and changed the background noise or reverberation. Could that alone change a model’s prediction about Alzheimer’s disease?

It could. Noise had the strongest effect, even though we’d found no significant difference in signal-to-noise ratio between the two groups in the original recordings.

This was my first time combining counterfactual experiments with mechanistic interpretability. Sam Gijsen and Alkis went through countless revisions with me to make the maths and the reasoning easier to follow. My internship with Alkis hadn’t even started yet!


**ICASSP 2027 · Submitted** — [Beyond Decodability: Do Acoustic Factors Drive Predictions in Speech-Based Alzheimer’s Assessment?](https://arxiv.org/abs/2610.01846)


## On the other side of the poster

October was the month I travelled outside Europe for the first time in my life. I flew to Sydney for Interspeech. I was so excited about presenting my first poster that I slept about two hours the night before. Thank goodness my session was on the first day.

A week later, I was in Tokyo to start my research internship at Sony R&D. I’d gone from studying clinical speech to working on general-purpose audio-language models, and I recognised a familiar question. When a model picks up on something in a person’s voice, how can we tell whether that information actually changes what it does?

By December, I was presenting our Parkinson’s work at SLT in Palermo. In Barcelona I’d needed a timetable just to find my way around. Now someone else could put my poster on theirs.


## Home, from Tokyo

After seven years of living abroad, I thought I knew what it felt like to be away from home. It took moving to Tokyo to realise just how much Germany had become home, and how much Turkish culture (and food!) was part of my everyday life there.

It’s a very different experience to be somewhere you can barely understand what people are saying and often can’t even read the signs. I’ve come to cherish the warmth of so many small encounters here. I can now say *sumimasen* at an impressive speed, and I already have a list of things I’ll miss dearly when I leave.

In 2027, I’d like to write more about the questions behind the papers, especially the results that made me rethink what I thought I knew.

Sometimes I still think I’ll wake up in Istanbul, late for high school, and discover that all of this was just a very elaborate dream.

Being a scientist is deeply personal to me. When I think about this year, I keep coming back to the people who took my questions seriously when I had zero results, who read draft number five, and who stopped to talk at a poster.

To my collaborators, mentors and friends, thank you. Happy New Year from Tokyo!

*Serli*
