---
title: "refhub"
subtitle: "On building something real with agentic workflows"
date: "07-05-2026"
author: "Velitchko Filipov"
hashtags:
  - Artificial Intelligence
  - Human-AI Collaboration
categories:
  - Reflection
excerpt: "Building refhub taught me things about agentic development I couldn't have learned any other way. On what it actually means to write with agents, not just alongside them."
featured: true
---

## refhub

Say you read a paper, go through the related work, open another five papers and, somewhere along the way, figure out that two groups of people have been working on more or less the same problem using completely different terminology.

So you add the papers to your reference manager.

Great. Where do you put the part you just figured out?

For years I wanted a reference manager where I could work with the relationships between papers as a network, instead of trying to reconstruct them from a list of titles and metadata every time I came back to a topic. I kept thinking _somebody should really build this_.

Well, apparently somebody had a free weekend. That's how I started working on [refhub.io](https://refhub.io/).

---

The nice thing about a side project is that you get to decide what's in scope. The problem, in this particular case, is that I got to decide what was in scope.

A few months into my weekend prototype I was working on the frontend, the backend, the graph infrastructure, authentication, exports, citation parsing, sharing and all the little edge cases you only find out about once somebody other than you uses the thing.

If you look at the [GitHub org](https://github.com/refhub-io) now, there are eleven repositories. A CLI, a browser extension, a serverless backend, agent skills, and more. At some point I had to start treating refhub as an <mark>environment I needed to manage.</mark>

---

I've been writing about AI-assisted work for a while now.  
Thinking about human-AI collaboration, context windows, hallucinations, the gap between how people think these tools work and how they actually do.

But there's a difference between writing about something and building something with it.  
Between describing a phenomenon and being inside it for a year.

What building refhub actually taught me was this:

> _Agentic workflows are not about automation. They're about delegation, and delegation is a skill._

---

### What "Agentic" Actually Means

If by _agentic_ you mean that I can chain prompts, have an LLM call tools, write files and run code, then yes, I had that working fairly early on.

What took me considerably longer to figure out had very little to do with <mark>which model I was using.</mark>

I started refhub the same way most side projects start: impulsively and without enough planning.  
The first two weeks were fast. I was generating code, features were appearing, things were running.

At one point I had a `refhub-claude` repo and a `refhub-codex` repo (both gone now). If you're wondering why I needed two separate repositories doing overlapping things in slightly different ways, well, I didn't.

Decisions made in one session contradicted decisions made in another. Neither session had enough context to pick up on this. There was, however, one person present in both sessions.

I had been very productive. I had managed to build <mark>a mess that looked like a system.</mark>

---

### The Management Problem

There's a framing I keep returning to, borrowed loosely from how good engineering teams work.

A senior engineer doesn't hand a vague spec to a junior and evaluate the output.  
They break the work into well-defined tasks, provide context for each one, review outputs with domain knowledge, and iterate.  
The output quality is determined as much by how the work is organized and delegated as by who executes it.

With agentic workflows, you're the senior.  
The agent is very capable and very literal and will execute exactly what you describe with great confidence.

Early in the build, I wasn't giving it the right things to do.  
I was handing it my thinking problem.

> _"Build a citation graph component."_  
> _"Add sharing functionality."_  
> _"Figure out the data model for collections."_

Take _"Add sharing functionality."_ Share what exactly? A paper? A collection? The entire vault? Can the other person edit it? What happens if I change my mind and revoke access?

I could get a working implementation without answering any of these questions. The agent would just go ahead and answer them for me. Whether the rest of the system agreed with those answers was a different issue altogether.

And yes, I realize I've written about this exact problem before. Apparently I should also read my own blog.

The architectural split that exists now — frontend in `refhub.io`, backend in `.netlify`, automation in `refhub-cli`, agent surface in `refhub-skill` — didn't come from a plan.  
It came from finally being honest about what needed to be separated so that each piece could be reasoned about cleanly.  
The org README calls this `// clean_boundaries`.  
That's not a design principle someone wrote at the start.  
It's a lesson <mark>extracted from six months of the alternative.</mark>

---

### What Changed

At some point I started approaching sessions differently.

Before writing a single prompt, I would write a brief document. Not a spec, not a detailed PRD. Just: _what is the task, what are the constraints, what does done look like, what must not change, and how the agent should validate the result._  
Four things. Sometimes five sentences, sometimes twenty. But always written before anything else.

The output improved. More often than I'd like to admit, though, I got stuck writing the brief. Usually on the part about what must not change. I'd remember a dependency, think of an edge case or realize I was assuming something I hadn't bothered to write down anywhere.

<mark>Writing the brief forced me to think.</mark> Turns out I needed it at least as much as the agent did.

---

### Agentic Writing Is Not Different From Any Other Writing

This is the part I didn't expect.

Building refhub required writing code, yes. But it also required writing documentation, writing the onboarding copy, writing the help text, writing the emails, writing the marketing page.

All of it.

And all of it followed the same pattern.  
<mark>Garbage in, garbage out</mark> applies as much to prose as it does to code.

When I handed an agent a vague content brief, I got fluent, confident, generic copy that sounded like every SaaS landing page written in the last three years.  
When I handed it a specific brief — _here is the user, here is what they've just done, here is the job they're trying to accomplish, here is the tone, here are the things this should not say_ — the output was genuinely useful. Sometimes better than what I'd have written myself.<sup>[1](#note-1)</sup>

If I can't explain to somebody what happens when they share a collection, I probably shouldn't be writing the help text for it yet. Or implementing it, for that matter.

---

### The Context Problem, Lived In

I wrote about context rot earlier this year. With refhub I also got to spend quite a bit of time figuring out what I'd forgotten to tell a perfectly fresh session.

Complex features took multiple sessions. Each session accumulated context: architectural decisions made in previous sessions, API choices, naming conventions, edge cases discovered and addressed. When I started a new session without explicitly reconstructing that context, the agent would helpfully undo work I'd already done, reintroduce patterns I'd specifically moved away from, or just be confidently wrong about how the system worked.<sup>[2](#note-2)</sup>

I developed a habit of starting each session with a context document.  
A living file, updated at the end of each session, summarizing: what exists, what decisions have been made and why, what the current task is, what is in scope, what is not.

It added maybe ten minutes per session.  
It saved hours of untangling.

Over time it became something I couldn't imagine working without.  
The context document was the <mark>memory the agent didn't have.</mark>  
My job was to maintain it.

---

### What I Was Actually Learning

Somewhere around month three I started noticing something that was harder to name.

I was getting faster.  
But it wasn't because the agent was getting better (it wasn't, I was using the same models).  
It was because I had developed a set of skills I hadn't had before.

**Breaking work into bounded tasks.** I had gotten much better at recognizing when something was too large to delegate and decomposing it until it wasn't.

**Writing precise interfaces.** Before implementing anything, I was writing the interface first: inputs, outputs, constraints, failure modes. This made the implementation almost mechanical.

**Iterating deliberately.** Instead of trying to get a perfect output in one shot, I had learned to treat first drafts as exploratory. Use the output to understand the problem better, then revise the brief, then try again.

**Recognizing where judgment was mine.** I can ask an agent to implement the permissions for a shared collection. I'd rather decide who gets to edit my collection myself. It took getting a few of these decisions wrong to figure out where to draw the line.

None of these are things you develop by reading about agentic workflows.  
They're things you develop by <mark>building something and paying attention to where it breaks.</mark>

---

### The Recursive Part

Somewhere in the later months of the build, something happened that I'm still not entirely sure how to describe.

Refhub grew a `refhub-skill` repo: an MCP skill that lets agents operate the API and CLI directly.  
And then it grew a `refhub-paper-drafter` repo: an agent skill for drafting HCI and visualization research papers _from a refhub vault_.

The tool built to organize research papers had become something that could help write them.

Remember those two groups working on the same problem? If I record that relationship in the vault, I don't have to rediscover it when I sit down to write the related work. And since the skill can traverse the vault, <mark>I don't have to explain it all over again to the agent either.</mark>

Given how much time I spent maintaining a context document for the codebase, you'd think I'd have made that connection a little earlier.

---

### The Part Nobody Talks About

Would it have taken me longer to build refhub on my own? Yes.

Would I have built all twelve repositories? I doubt it.

There are parts of a side project that exist in a zone of _"this is probably too hard for the time I have"_. Infrastructure that needs careful thought. Features that require understanding a domain I'm not expert in. Documentation that would take a weekend to write properly.

If I can explain how a feature works, getting a first draft of the documentation no longer has to eat up the entire weekend. Which means I might actually get around to writing it.

In quite a few cases <mark>the part that took me the longest was figuring out what I wanted in the first place.</mark> I still had to do that myself.

---

### Some Things That Actually Helped

Not a framework. Just habits that stuck.

**Write the brief before you prompt.** Even for small tasks. Especially for small tasks, because those are where you're most likely to assume you understand something you don't.

**Maintain a context document.** A single file per project, updated at the end of each session. What exists. What was decided. What's in progress. What is not.

**Use first drafts to understand the problem.** The output of a first prompt is often most useful as a mirror. It shows you what your brief communicated and what it didn't.

**Know when to stop.** If I've explained the same thing three times and I'm still getting something I don't want, I stop and reread the brief. More often than I'd like, the agent has done exactly what I asked for. Time to rewrite the brief.

**Treat writing and code the same way.** Whether it's an API or a paragraph of help text, I want to know who's going to use it, what they're trying to do, what constraints apply and how I'll know if it works.

---

### Closing

refhub still isn't finished.  
Side projects don't finish; they reach a state where they work well enough that you start using them instead of building them.

I use it now. I use it constantly.  
And occasionally I open the codebase and look at some section I built three months ago and remember the session, the brief I wrote, the conversation that produced it, the three iterations before it was right.

It's a different way of working than I had before.

Some of those three iterations probably took longer than writing the code myself. Then again, some of that code wouldn't exist at all.

The org README has a section called `// structure_over_vibes`.  
I wrote it near the end, once I knew what I meant by it.  
If a concept matters, it should exist explicitly in the model and the API.  
Not as a convention someone needs to remember. As a real thing.

I'd apply the same reasoning to what I put in a prompt. Otherwise, a few months down the line, somebody gets to figure out why two parts of the same application have completely different ideas about what it means to share a collection.

> _And given the size of the development team, I have a pretty good idea who that somebody is._

---

## Notes & References

Below is a list of references so you can scan everything in one place.

<ol>
  <li id="note-1">
    <strong>Large Language Models as Writing Assistants</strong> — <em>Impact of Specificity and Constraint on Output Quality</em><br />
    Lee, M. et al. (2024). CHI 2024.<br />
    <a href="https://doi.org/10.1145/3613904.3642625" target="_blank" rel="noopener noreferrer">https://doi.org/10.1145/3613904.3642625</a><br />
    Extended: Studies how the specificity of prompts and constraints shapes output quality in writing tasks, finding that highly constrained prompts with explicit audience and purpose descriptions produce outputs rated significantly more useful and on-target than open-ended generation tasks. Has direct implications for copy and documentation workflows.
  </li>
  <li id="note-2">
    <strong>Lost in the Middle</strong> — <em>How Language Models Use Long Contexts</em><br />
    Liu, N. F. et al. (2023). Transactions of the Association for Computational Linguistics.<br />
    <a href="https://arxiv.org/abs/2307.03172" target="_blank" rel="noopener noreferrer">https://arxiv.org/abs/2307.03172</a><br />
    Extended: Demonstrates that model performance degrades when relevant information is placed in the middle of long input contexts. Content at the beginning and end of a context window is recalled most reliably, while content buried in the middle is systematically underweighted. This has direct practical implications for long agentic sessions where early architectural decisions are least likely to be honored in later outputs.
  </li>
  <li id="note-3">
    <strong>Deconstructing Human-AI Collaboration</strong> — <em>Agency, Interaction, and Adaptation</em><br />
    Holter, S. & El-Assady, M. (2024). EuroVis 2024.<br />
    <a href="https://doi.org/10.1111/cgf.15108" target="_blank" rel="noopener noreferrer">https://doi.org/10.1111/cgf.15108</a><br />
    Extended: Frames human-AI collaboration around three axes — agency distribution, interaction modality, and adaptation over time — and finds that the human role in shaping, constraining, and iterating over AI outputs is the primary determinant of collaboration quality, independent of the capability of the model itself.
  </li>
  <li id="note-4">
    <strong>From Prompt Engineering to Prompt Design</strong> — <em>Structured Approaches to Complex Task Delegation</em><br />
    Reynolds, L. & McDonell, K. (2024). arXiv:2102.07350.<br />
    <a href="https://arxiv.org/abs/2102.07350" target="_blank" rel="noopener noreferrer">https://arxiv.org/abs/2102.07350</a><br />
    Extended: Distinguishes prompt engineering (iterative trial-and-error) from prompt design (structured decomposition of task requirements before generation). Argues that the latter produces more consistent results across model versions and task types, and transfers better across different models and domains.
  </li>
  <li id="note-5">
    <strong>Cognitive Offloading and Human-AI Task Allocation</strong><br />
    Hemmer, P. et al. (2023). ACM CHI 2023.<br />
    <a href="https://doi.org/10.1145/3544548.3580942" target="_blank" rel="noopener noreferrer">https://doi.org/10.1145/3544548.3580942</a><br />
    Extended: Investigates how humans allocate tasks between themselves and AI systems, finding that high performers develop calibrated models of AI competence and adjust delegation accordingly — while low performers either over-delegate (trusting outputs too broadly) or under-delegate (failing to extract value from available tools). The distinguishing factor is not intelligence but task decomposition skill.
  </li>
</ol>
