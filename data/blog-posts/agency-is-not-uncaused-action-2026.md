---
title: "Nobody Acts Unprompted"
subtitle: "Agency, prompts, and the strange habit of treating human action as if it comes from nowhere."
date: "2026-10-02"
author: "Velitchko Filipov"
hashtags:
  - Artificial Intelligence
  - Human-AI Collaboration
  - Agency
categories:
  - Reflection
  - Artificial Intelligence
  - HCI
excerpt: "People increasingly call AI systems 'agents' and mean something close to autonomous and self-directed, able to solve anything, nearly AGI, without ever pinning down what 'agent' or 'agency' actually means. But humans aren't unconditioned sources of action either. The interesting question isn't whether something is truly autonomous, but what kinds of prompts a system can perceive, carry forward, and act on."
featured: false
---

# Nobody Acts Unprompted

![Nobody Acts Unprompted](/blog/agency.png)


So apparently we've more or less figured out AGI. At least that's the impression I get when people explain to me how autonomous these agents are and how, given enough time, they'll figure out pretty much anything.

I usually have a fairly simple follow-up question. <mark>What do you actually mean by agency?</mark>

Most of these models will happily sit there and do absolutely nothing until you give them something to work with. I doubt any of them woke up this morning, remembered a half-finished argument in a paper and decided to revise it.

Then again, what got me to sit down and revise the paper? (Have a look at the submission deadline.)

---

Picture an agentic coding tool, something like Claude Code or GitHub Copilot's coding agent, sitting in a terminal tab, doing nothing in particular.

No restless cursor, no little "thinking" spinner running on its own time. It will sit there for hours if you let it, and nothing about that looks like agency to anyone watching.

Then, somewhere else entirely, a routine dependency bump — some point release of a logging library nobody remembers choosing — breaks a build three repositories downstream. The next CI run fails. That failure fires a webhook. Ninety seconds later, the agent has read the failing log, traced it back to the breaking change, and opened a draft pull request: a proposed fix, a short explanation of what broke and why, and a note asking a human to review before merging.

Nobody typed a sentence into a chat box to start that. Nobody was even awake. The "prompt" here was a webhook payload, arriving because of a line in a config file somebody wrote two months earlier and probably forgot about.

So, did the agent open the pull request on its own?

Well, I would hope so. Otherwise, why did somebody spend time setting up the webhook two months ago? They knew the build might break. I doubt they knew which line of code would need fixing three repositories down the line.

---

## The Prompt Is Not Always a Text Box

Imagine you're explaining your approach in a meeting. Halfway through, you notice that the person you are explaining it to looks increasingly confused. So you go back a slide and try a different example.

Who asked you to do that?

Nobody, technically. Then again, you were looking at the person the entire time.

We pick up on all sorts of things. A facial expression, how warm the room is, the fact that we're hungry, a comment a reviewer made, or the recurring guilt of not having done something we said we'd do three weeks ago. And we carry quite a bit of that around with us from one meeting to the next.

Good luck figuring out which of these prompted me to wrap up the meeting early.

---

## Agency Is Not the Absence of Triggers

If agency means acting without any cause, then almost nothing has agency.

That is not how we usually use the word. We do not think a person lacks agency because they responded to pain, curiosity, obligation, or a question. We do not think a researcher lacks agency because a deadline made them finish the abstract. Dennett<sup>[1](#note-1)</sup> made roughly this point about free will in general: the worry that being caused to act undermines freedom mostly rests on confused imagery, not a real argument. <mark>Having a cause is not the opposite of being an agent.</mark> It's closer to the precondition for being one.

Floridi and Sanders<sup>[2](#note-2)</sup> give us a slightly more useful way of thinking about artificial agents. Is the system **interactive** (does it respond to its environment), **autonomous** (can it change its own state without a separate external trigger for every single change) and **adaptive** (can it change its behavior based on previous interactions)?

That second one is worth reading again. There's quite a difference between *I didn't have to tell it what to do at every step* and *nothing prompted it to do anything in the first place*.

My problem with **the hype version** is the jump from *it figured out which dependency broke my build* to *it can figure out pretty much anything*. In **the more careful version**, somebody still had to decide which repositories the system could see, what it should do about a failed build and where, exactly, it should stop.

---

## The HCI Question

From an HCI perspective, agency is distributed across more than the model — across the interface, the runtime, the user, the task, and the environment in which the system can act. A model inside a chat box has one kind of agency. A model connected to a calendar, codebase, browser, robot arm, visual analytics workspace, or email account has another. The difference is not that the model suddenly developed a soul, but that it now has more ways to perceive state, maintain context, and perform actions.

We've had a similar discussion in HCI about cognition. Hollan, Hutchins, and Kirsh<sup>[3](#note-3)</sup> argued that we need to look at how cognition is distributed across people, artifacts and their environment. I'd argue it's worth doing the same for agency. Who remembers what needs doing? Who decides when to do it? And can the person on the receiving end tell the difference?

Horvitz's<sup>[4](#note-4)</sup> older work on mixed-initiative interfaces is the closest thing HCI has to a design vocabulary for this. His framing was never "should the system or the human be in control." It was about when the system should take initiative, how confident it should be before doing so, and how to make that handoff feel natural, not abrupt. The same questions apply just as well to an autonomous coding agent today as they did to a dialog box back then.

Say I show a model my calendar for Thursday. It tells me I have too many meetings and suggests moving one of them. Yes, thank you, I can see that too.

Now give the same model access to the calendar API and permission to reschedule certain meetings without asking me first. By the time I get around to looking at Thursday, the meeting has moved. The weights of the model haven't changed. The people invited to the meeting, however, might be very interested in who decided that Friday worked better for them.

Now when I tell them *the agent decided*, am I referring to the model, the software wrapped around it or the whole setup, including the permissions I gave it and the rules I conveniently forgot I configured?

Naming a class `Agent` doesn't really help me answer that question.

Can I see what information the system had access to, which rule it applied and whether I can undo the change? <mark>Agency, it turns out, is partly an interface design problem.</mark>

---

## Humans Are Also Configured

If the idea of a *configured* human sounds a bit ridiculous, try writing a grant proposal. Have a look at how much of what you describe as a research contribution depends on the wording of the call.

And then compare the work plan in a successful proposal with how the research actually got done. Suchman<sup>[5](#note-5)</sup> made a related point about human-machine interaction. People use plans as a resource, improvising as the situation changes. We rarely execute them the way a program executes instructions.

We still treat researchers as agents, not because they act outside all structure, but because they can interpret those structures, resist some of them, work around others, and remain responsible for choices made within them.

LLMs aren't secretly just like us, and the comparison only stretches so far: they don't have bodies, lived histories, social obligations, self-preservation, embarrassment, boredom, or the particular horror of realizing you agreed to review something during a weak moment. "Being prompted" isn't the decisive difference between us. What actually matters is simpler: what signals exist, how they're interpreted, what persists over time, what actions are possible, and how those actions can be questioned afterward.

---

## Prompted Systems Can Still Initiate

A system can be prompted and still initiate action.

Plenty of everyday software already works this way — a failing test can prompt a CI pipeline to block a merge without anyone watching it happen. That's not a rich form of agency, but it shows that "reactive" and "passive" aren't the same thing.

Go back to the failed build. I could have configured the exact same webhook to send me an email. I would then get to spend my morning reading the log, going through the diff and figuring out which dependency broke what.

In the example above, <mark>the model did that part and proposed a fix.</mark> I still get to decide whether to merge it.

An agent might act after a user request, after a timer, after a file changes, after a metric crosses a threshold, after another agent reports uncertainty, or after a workspace event suggests that the user is stuck. Each of these is a prompt in the broad sense. But each also changes the design problem.

Who asked for the action?
Was the trigger visible?
Could the system explain why it acted?
Was the action reversible?
Could the user interrupt it?
Did the system have enough context to act responsibly?

That's where agency stops being metaphysical and turns into a question of **invocation, permission, visibility, memory, and accountability**. Andreas<sup>[6](#note-6)</sup> has made a version of this argument from the language side: LLMs are trained on text produced by agents pursuing goals, which means a lot of what looks like "the model deciding something" is really the model inferring what an agent in this situation would plausibly do or say next. Inferring what a developer would probably do next tells us very little about whether the model has a lasting interest in maintaining my codebase. I can, however, inspect which tools it had access to and what I allowed it to do with them.

---

## A Better Question

So I do not think the interesting question is:

> Do AI systems act unprompted?

Almost nothing interesting acts unprompted.

The better question is:

> What counts as a prompt, who gets to configure it, and what can happen after it fires?

Unlike vague claims about agency, that's something we can actually study and design for.

Which signals should an agent observe?
Which actions should require confirmation?
Which state should remain visible to the user?
Which memories should persist?
Which interventions should be logged?
Which failures should stop the system immediately?
Which forms of initiative are helpful, and which are just interruption with a nicer name?

I don't expect an HCI study to settle the philosophical debate around agency. I would, however, be curious to see how many people who gave an assistant access to their calendar could tell you, before it moved anything, which meetings it was allowed to reschedule.

And what happens when it reschedules the one meeting it really shouldn't have touched? Andreas Matthias<sup>[7](#note-7)</sup> describes a responsibility gap with learning systems. I might be able to tell you exactly who configured the system and still have a hard time arguing that they could reasonably have anticipated what it did. How much could they see and control, and what can we fairly hold them responsible for?

<mark>Neither the model nor we act from nowhere.</mark> What we notice, what we remember and what we can actually do about it differ quite a bit.

---

So, back to our pull request. Somewhere in those hundred small decisions about permissions, logging and what to revert if things go wrong, somebody decided the agent could open a pull request but couldn't merge it.

I spent most of this post talking about the first half of that sentence. If it were my repository, I'd probably spend considerably more time thinking about the second.

If you have something running while you're asleep, where did you draw the line?

---

## Notes & References

Below is a list of references so you can scan everything in one place.

<ol>
  <li id="note-1">
    <strong>Elbow Room</strong> — <em>The Varieties of Free Will Worth Wanting</em><br />
    Dennett, D. C. (1984). MIT Press.<br />
    <a href="https://mitpress.mit.edu/9780262540421/elbow-room/" target="_blank" rel="noopener noreferrer">https://mitpress.mit.edu/9780262540421/elbow-room/</a><br />
    Extended: Argues that the intuition "being caused to act undermines freedom" rests on confused imagery rather than a sound argument, and that having a cause is compatible with, rather than opposed to, being a responsible agent.
  </li>
  <li id="note-2">
    <strong>On the Morality of Artificial Agents</strong><br />
    Floridi, L. & Sanders, J. W. (2004). Minds and Machines, 14(3), 349–379.<br />
    <a href="https://doi.org/10.1023/B:MIND.0000035461.63578.9d" target="_blank" rel="noopener noreferrer">https://doi.org/10.1023/B:MIND.0000035461.63578.9d</a><br />
    Extended: Proposes a criteria-based account of agency for artificial systems, built on interactivity, autonomy, and adaptability, rather than on whether the system was triggered by an external input.
  </li>
  <li id="note-3">
    <strong>Distributed Cognition</strong> — <em>Toward a New Foundation for Human-Computer Interaction Research</em><br />
    Hollan, J., Hutchins, E. & Kirsh, D. (2000). ACM Transactions on Computer-Human Interaction, 7(2), 174–196.<br />
    <a href="https://doi.org/10.1145/353485.353487" target="_blank" rel="noopener noreferrer">https://doi.org/10.1145/353485.353487</a><br />
    Extended: Argues that cognitive processes are routinely distributed across people, artifacts, and the environment rather than contained within a single mind — a framing this post borrows to talk about distributed agency instead.
  </li>
  <li id="note-4">
    <strong>Principles of Mixed-Initiative User Interfaces</strong><br />
    Horvitz, E. (1999). Proceedings of CHI 1999, 159–166.<br />
    <a href="https://doi.org/10.1145/302979.303030" target="_blank" rel="noopener noreferrer">https://doi.org/10.1145/302979.303030</a><br />
    Extended: Lays out design principles for interfaces where control over initiating an action is shared and negotiated between a human and a system, rather than fixed to one side.
  </li>
  <li id="note-5">
    <strong>Plans and Situated Actions</strong> — <em>The Problem of Human-Machine Communication</em><br />
    Suchman, L. (1987). Cambridge University Press.<br />
    <a href="https://books.google.com/books/about/Plans_and_Situated_Actions.html?id=AJ_eBJtHxmsC" target="_blank" rel="noopener noreferrer">https://books.google.com/books/about/Plans_and_Situated_Actions.html?id=AJ_eBJtHxmsC</a><br />
    Extended: Argues that human action is improvised against a concrete situation using plans as a loose resource, not executed the way a program executes a script — challenging the assumption that a plan or instruction fully determines what happens next.
  </li>
  <li id="note-6">
    <strong>Language Models as Agent Models</strong><br />
    Andreas, J. (2022). Findings of the Association for Computational Linguistics: EMNLP 2022, 5769–5779.<br />
    <a href="https://doi.org/10.18653/v1/2022.findings-emnlp.423" target="_blank" rel="noopener noreferrer">https://doi.org/10.18653/v1/2022.findings-emnlp.423</a><br />
    Extended: Argues that language models trained on text produced by goal-directed agents end up representing something about the communicative intentions and beliefs behind that text, which shapes what look like the model's own decisions.
  </li>
  <li id="note-7">
    <strong>The Responsibility Gap</strong> — <em>Ascribing Responsibility for the Actions of Learning Automata</em><br />
    Matthias, A. (2004). Ethics and Information Technology, 6(3), 175–183.<br />
    <a href="https://doi.org/10.1007/s10676-004-3422-1" target="_blank" rel="noopener noreferrer">https://doi.org/10.1007/s10676-004-3422-1</a><br />
    Extended: Identifies a gap between who is causally responsible for a learning system's behavior and who can fairly be held accountable for it, once that behavior is no longer fully predictable from its original design.
  </li>
</ol>
