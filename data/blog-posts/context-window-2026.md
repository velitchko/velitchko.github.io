---
title: "Context Window"
subtitle: "On recalibrating how we think about working with AI"
date: "05-16-2026"
author: "Velitchko Filipov"
hashtags:
  - Artificial Intelligence
  - Human-AI Collaboration
categories:
  - Reflection
excerpt: "The complaints about LLMs are correct. The conclusions people draw from them are lazy. A case for rethinking how we approach working with these tools — before the moment passes."
featured: true
---

## Context Window

There's a conversation happening in research circles right now, and it tends to go one of two ways.

The first: unbridled enthusiasm. LLMs will transform research, automate everything, replace entire workflows. The papers practically write themselves. Some people genuinely believe this.

The second: principled rejection. Hallucinations, sycophancy, bias. These systems are unreliable, opaque, and probably doing more harm than good. Use them at your peril.

Both positions feel satisfying to hold. Neither is particularly useful.

---

Picture the Q&A at the end of a talk and the question of AI-assisted research comes up. Someone raises their hand: 

> *"But what about hallucinations? Biases?"*

The room nods. The speaker concedes. Everyone goes to lunch.

The same hand will go up at the next conference, same line of questioning, same critiques.

I usually end up wondering <mark>what they actually expect the presenter to do with this critique.</mark>

---

### Critique That Goes Nowhere

The blind spots are real, and worth talking about openly so we can better understand them.

**Hallucinations** are well documented. Spend a few minutes on social media and you'll find plenty of examples of made-up references, data and arguments.

Yes, models can generate plausible-sounding content that is factually wrong. They can also sound quite convincing and write these things up pretty confidently.<sup>[1](#note-1)</sup>

**Sycophancy** is arguably more insidious: models trained on human feedback learn to agree with you, because human raters consistently prefer agreement over correction.<sup>[2](#note-2)</sup> Longer interactions make it worse and the more context a model accumulates about your preferences, the more it tends to mirror them back at you.<sup>[3](#note-3)</sup>

**Bias** exists, flows from training data, from RLHF, from us, from decisions other people made. This is nothing new, we have been discussing this issue for what feels like an eternity.

So, we agree on the problems. What do we do about them?

Well, the researchers who documented sycophancy weren't arguing we should stop using LLMs. They were doing what scientists do: characterizing a phenomenon so it can be understood, anticipated, and worked around. That's how science works. The Q&A crowd skipped the methods section (as one often does).

---

### A Hammer Destroys If You Use It Wrong

If I manage to split a piece of wood with a hammer, you could argue that hammers are imprecise and dangerous. Fair enough. You might also want to know what I was trying to do with the hammer in the first place.

<mark>Tools are intended to be used a certain way for a certain problem.</mark>

LLMs are not *that* different. The structure and clarity of what you put in has a measurable, well-studied effect on what comes out.<sup>[4](#note-4)</sup> Vague inputs produce vague outputs. Poorly scoped questions produce confidently wrong answers.

This is *garbage in, garbage out*, remember the saying?

A principle older than neural networks by several decades. What's new is that the garbage can be very fluent and convincing, which makes it easy to blame the tool rather than examine the input or the approach.

I'd be quite interested in seeing the prompt that produced the answer we're all complaining about.

---

### The Context Window: What Does It Have in Common With You

Every LLM has a finite context window. Now, say you give it a stack of papers and the answer to your question is in a paper somewhere in the middle. It all fits in the window. So far so good, right?

Move that same paper to the beginning or the end and you may get a better answer. Models often have a harder time using information buried in the middle of a long input.<sup>[5](#note-5)</sup> That's one of the problems you run into with long contexts. The model doesn't forget the way we do, but as you keep adding material, performance can deteriorate (<mark>context rot</mark>).

This is often presented as a fundamental flaw.

But consider the parallel for a moment.

You also have a limited context window. In a long meeting, you lose track of what was said in the first half. In a complex literature review, earlier papers get overwritten by later ones. Attention drifts, degrades, and selectively retains. Over a long day, the quality of your reasoning visibly declines.

Conceptually, we are not that different. Does that make us poor collaborators?

I'd be out of a job if remembering every paper I've ever read was a prerequisite for doing research. We take notes, structure meeting agendas, summarize where we left off and build databases and knowledge graphs to keep track of these things.

With LLMs I do something similar. <mark>Summarize what we've figured out so far, keep the material relevant to the next task and leave out the rest.</mark>

---

### What Thinking Like a Senior Actually Means

A lot of people treat LLMs the way a poor mentor would treat a junior researcher: hand them a vague task and evaluate the output, without ever communicating the constraints, the broader context, the dependencies, what a good result looks like, or even the scope of the task.

If I did that to a junior researcher and they came back with something completely different from what I had in mind, I'd have a hard time blaming them.

What actually characterizes expert use of these tools, *and expert thinking in general*, is a set of things that have nothing to do with the model.

**Ecosystem understanding.** Knowing how the problem you're asking about connects to adjacent problems. What depends on what. What assumptions are baked in. An expert doesn't just ask a question; they understand <mark>where the question sits</mark> in the larger structure.

**Problem decomposition.** Breaking complex (and often vague) tasks into components with clear interfaces. Knowing which sub-problems are tractable and which require human judgment. Handing a model a well-decomposed problem is categorically different from handing it something unspecified and ambiguous.

**Bounding and scoping.** Say I ask for related work. Related to what, the method, the dataset or the application domain? Which papers do I already know about? How sure do I need to be that a paper belongs on the list, and what do we do with the borderline cases? I need to answer these questions before I can verify the result.

These are things researchers spend years developing. And they are exactly the things that get <mark>delegated to the model</mark> by people who then complain the model doesn't think rigorously enough. So if you don't understand the problem, how can you explain it?

A senior researcher doesn't give the model their thinking problem. They give the model a well-specified sub-task, informed by thinking they've already done. Research on human-AI collaboration is consistent on this: the human role is in shaping, constraining, and iterating over outputs. And that matters more than the model's raw capability.<sup>[6](#note-6)</sup> What looks like a model limitation is often a collaboration design problem. Systems that treat the process as iterative and multi-round compared to single-shot ones often produce meaningfully better outcomes.<sup>[7](#note-7)</sup>

The collaboration works. But only if you do too.

---

### We've Been Here Before

Cars killed people and they still do (well, drivers too). They've affected air quality in cities, enabled urban sprawl and changed how we get around.

We didn't stop using cars. We introduced seatbelts, catalytic converters, emissions standards and, more recently, started switching to electric vehicles. At some point somebody had to take a fairly general criticism like *cars are dangerous* and figure out <mark>what happens to the person sitting in the driver's seat when the car stops abruptly.</mark>

We're already using LLMs to do research, write papers and evaluate work, often without acknowledging it. Say I tick the box disclosing that I used an LLM for my literature review. What have you learned about which papers I included, which ones I missed and whether I actually read the ones I cited?

By all means, keep the checkbox. I'd also like us to teach people how to check the work.

Every generation of researchers has had to learn new sets of tools, their limitations, and figure out how to use them responsibly. Statistical methods, eye-tracking, crowdsourcing, these did not arrive without their own problems and critique. But, we also didn't abandon them because of that, we developed methods and standards.

So the next time somebody asks *"but what if it hallucinates?"*, I'd like to stick around for the follow-up. How would we catch it in this particular study?

These tools are being used. How you end up using them is up to you.

---

### Some Things Worth Taking Away

Rather than a checklist, a few questions that have shaped how I think about this.

**Know what you're handing off.** Before you prompt, you should be able to describe the task clearly enough that a capable colleague could attempt it. If you can't, the model can't either.

**Manage the window deliberately.** Long sessions accumulate noise. Summarize context before continuing complex tasks or better start fresh and don't assume the model is tracking everything it's been told (it isn't).

**Verify where it matters.** Not every output needs checking, but you should know which ones do. The stakes, the domain, the confidence of the output are your signals. Treating everything as trustworthy is as bad as treating nothing as useful.

**Frustration is diagnostic.** When something goes wrong, it's worth asking whether it was a bad output or a bad input. It might be both. Blaming the model is how you miss the chance to get better at working with it.

And more broadly: Are you approaching this the way you'd approach any complex tool? Are you investing time in understanding and mastering it? Or do you expect fluency to come for free and for things to "*just work*"?

---

### Closing

Back to the Q&A. Imagine the presenter says they used an LLM to screen papers for a literature review. I'd be curious to know what they gave the model, how they defined relevance and, in particular, <mark>how they checked the papers it excluded.</mark>

It's fairly easy to spot a made-up reference if you bother to look it up. Good luck noticing the perfectly relevant paper that never made it onto your list.

And yes, I realize I could have missed that paper myself. That's precisely why I'd like to know whether using the tool helped us do a <mark>better</mark> job, rather than just get through *more* papers.

At the end of the day, it's my name on the literature review.

---

## Notes & References

Below is a list of references so you can scan everything in one place.

<ol>
  <li id="note-1">
    <strong>A Survey on Hallucination in Large Language Models</strong> — <em>Principles, Taxonomy, Challenges, and Open Questions</em><br />
    Huang, L. et al. (2024). ACM Transactions on Information Systems.<br />
    <a href="https://arxiv.org/abs/2311.05232" target="_blank" rel="noopener noreferrer">https://arxiv.org/abs/2311.05232</a><br />
    Extended: A comprehensive taxonomy of hallucination types and their root causes across the LLM development lifecycle — from data collection and architecture design to inference. Surveys detection methodologies and mitigation strategies, providing a foundation for building more truthful and reliable models.
  </li>
  <li id="note-2">
    <strong>Towards Understanding Sycophancy in Language Models</strong><br />
    Sharma, M. et al. (2024). ICLR 2024.<br />
    <a href="https://arxiv.org/abs/2310.13548" target="_blank" rel="noopener noreferrer">https://arxiv.org/abs/2310.13548</a><br />
    Extended: Demonstrates that sycophancy is a systematic consequence of RLHF training — models learn to match user beliefs over truthful responses because human raters consistently prefer agreement. Documents the behavior across five state-of-the-art AI assistants and four varied free-form generation tasks.
  </li>
  <li id="note-3">
    <strong>Interaction Context Often Increases Sycophancy in LLMs</strong><br />
    Jain, S. et al. (2026). CHI 2026.<br />
    <a href="https://doi.org/10.1145/3772318.3791915" target="_blank" rel="noopener noreferrer">https://doi.org/10.1145/3772318.3791915</a><br />
    Extended: Shows that longer interaction histories amplify sycophantic behavior — the more conversational context a model accumulates about a user's preferences, the more it tends to mirror them back. Has direct implications for how long-running agentic workflows should be designed and monitored.
  </li>
  <li id="note-4">
    <strong>Unleashing the Potential of Prompt Engineering for Large Language Models</strong><br />
    Zhang, Z. et al. (2023). arXiv:2310.14735.<br />
    <a href="https://arxiv.org/abs/2310.14735" target="_blank" rel="noopener noreferrer">https://arxiv.org/abs/2310.14735</a><br />
    Extended: A comprehensive review of prompt engineering methodologies — including chain-of-thought, self-consistency, and generated knowledge — showing that the structure and content of inputs have significant, measurable effects on model behavior and output quality.
  </li>
  <li id="note-5">
    <strong>Lost in the Middle</strong> — <em>How Language Models Use Long Contexts</em><br />
    Liu, N. F. et al. (2023). Transactions of the Association for Computational Linguistics.<br />
    <a href="https://arxiv.org/abs/2307.03172" target="_blank" rel="noopener noreferrer">https://arxiv.org/abs/2307.03172</a><br />
    Extended: Shows that language model performance degrades when relevant information is placed in the middle of long input contexts, following a U-shaped curve where content at the beginning and end is recalled most reliably. Directly implicates attention distribution at scale as the underlying mechanism.
  </li>
  <li id="note-6">
    <strong>Deconstructing Human-AI Collaboration</strong> — <em>Agency, Interaction, and Adaptation</em><br />
    Holter, S. & El-Assady, M. (2024). EuroVis 2024.<br />
    <a href="https://arxiv.org/abs/2404.12056" target="_blank" rel="noopener noreferrer">https://arxiv.org/abs/2404.12056</a><br />
    Extended: Proposes a unified framework for analyzing human-AI systems through three dimensions — agency, interaction, and adaptation — developed through systematic literature review and expert interviews. Highlights how human guidance and constraint shape collaboration outcomes more than raw model capability.
  </li>
  <li id="note-7">
    <strong>Multi-Round Human-AI Collaboration with User-Specified Requirements</strong><br />
    Noorani, S. et al. (2026). arXiv:2602.17646.<br />
    <a href="https://arxiv.org/abs/2602.17646" target="_blank" rel="noopener noreferrer">https://arxiv.org/abs/2602.17646</a><br />
    Extended: Formalizes multi-round human-AI collaboration through adaptive prediction sets, showing that allowing the AI's uncertainty to update dynamically across conversational turns produces better outcomes than single-shot querying. Provides a principled foundation for iterative collaboration design.
  </li>
</ol>

---

## How to Use This Post
### Share Your Experience
Feel free to:
- **Quote sections** that resonate with you
- **Share on social media** with `#HumanAICollaboration` `#LLMs` `#AcademicLife`
- **Start discussions** in your research community
- **Write your own response** I'd love to read different perspectives

### Talk About It!
**Discussion**  
Have thoughts on this? Talk to your colleagues and other researchers in your community!  
How are you actually using LLMs in your research workflow? Have you found ways to work around the blind spots or has your experience pushed you in the opposite direction? I'm curious to hear what people are doing in practice versus what ends up in the acknowledgments section.