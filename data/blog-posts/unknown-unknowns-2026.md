---
title: "The Questions We Did Not Know to Ask"
subtitle: "Unknown unknowns in research, requirements, and generative systems"
date: "2026-12-26"
author: "Velitchko Filipov"
hashtags:
  - unknown-unknowns
  - selection-bias
  - research-methodology
  - artificial-intelligence
categories:
  - Research & Rants
  - Artificial Intelligence
  - HCI
excerpt: "We want to know why people stopped using our system. So we put together a survey and distribute it through ... the system they stopped using. How often do we make similar choices when we define requirements or formulate research questions?"
featured: true
image: "/blog/unknowns.png"
---

![A researcher shines a flashlight on a few data points, wondering “I wonder what’s out there...” while entire networks stretch into the darkness.](/blog/unknowns.png)

> **My concern:** The most dangerous assumptions are the ones we don't recognize as assumptions.

Imagine you want to find out why people stopped using your system. You put together a survey and the next time someone logs in, you ask them to fill it out.

I'll let you think about that one for a second.

I've been thinking quite a bit about the design process lately. We talk to users, gather requirements, look at existing tools and decide what we can reasonably do within the scope of the project. We translate our observations into features, design an interface, implement it and eventually get around to evaluating the whole thing.

So far so good, right?

Now, in the admittedly silly example above, we know who we want to reach. We've just picked a pretty bad way of getting in touch with them.

What if we'd set out to find out how well the system supports our users, distributed the exact same survey and **never even considered** the people who stopped using it?

We could misunderstand a requirement and end up implementing the wrong thing. What bothers me more is that we could go through the entire design process and **never discover** the requirement in the first place.

<mark>These are the unknown unknowns</mark>.<sup>[1](#note-1)</sup> A user we didn't account for, a constraint on how they work, a different interpretation of a task or a consequence of using our system that never occurred to us.

_What question would we have put in the survey? And who would we have sent it to?_

## Unknown unknowns are not just missing data

What exactly are we uncertain about?

> We may know that a value is missing. _That is a known unknown._  
> We may know that a system behaves unpredictably. _That is also a known unknown._

If I know there's a value missing in my dataset, chances are I have a column for it.

What if it never occurred to me to collect that information in the first place? Or that an entire group of people is missing from the dataset? For that matter, what if my definition of success excludes an outcome that's important to them?

Suppose we're designing and developing a system. At some point we'll probably ask:

- What tasks should it support?
- Who's going to use it?
- Which workflows should it make faster or easier?
- What information should it collect, show, or act on?
- How will we know whether it succeeds?

All perfectly reasonable questions to ask when working on an initial design or prototype. I'm particularly interested in the last one, as quite a few of the decisions we make answering it end up determining what we can actually observe.

“If you can't measure it, you can't manage it.”

You've probably come across this one. Robert S. Kaplan and David P. Norton quote it at the very beginning of Chapter 2 of _The Balanced Scorecard_.<sup>[2](#note-2)</sup>

W. Edwards Deming had a slightly different take. He called that very assumption “a costly myth.”<sup>[3](#note-3)</sup> Some of the most important things going on in an organization are difficult to measure.

Take a dashboard showing how long it takes people to complete a task. We'd like to make their work easier. Time to completion is relatively easy to measure, visualize and report on, so we use it as a proxy.

Let's say we show the average completion time. Averaging is a way of aggregating observations.<sup>[4](#note-4)</sup> Which observations do we actually have, though?

Now suppose the people who take the longest to complete the task get frustrated and give up halfway through. If we only record completion times, the average can go down.

Great, we're getting faster.

Once we make that number the target, we can spend quite a bit of effort optimizing it and have very little to show for it as far as the people doing the work are concerned.<sup>[5](#note-5)</sup>

And that's assuming we got to observe the work to begin with. Did we see what people have to do to comply with formal or legal requirements? What about the informal arrangements they've made to get things done? Did the people most affected by our system have any say in what we decided to build?

> A system can meet every requirement it was given and still fail to address the most important part of the problem.

## Requirements analysis is an act of selection

We often describe requirements analysis as a process of discovery. In my experience, much of the work goes into deciding what to look at. We select:

- which users to interview
- which workflows to observe
- which problems to prioritize
- which data to collect
- which outcomes to measure
- which edge cases to treat as relevant
- which forms of knowledge to formalize

And yes, I realize we have to define the scope of a project at some point. Good luck interviewing everyone who has ever used your system (including the ones you can't reach with your survey).

What bothers me is how rarely we document or discuss these choices. Somewhere along the way, _the users we interviewed_ become _our users_.

In an interview I'm limited by what the person I'm talking to can articulate. With a survey I've gone ahead and formulated the questions for them as well. A dataset contains what someone decided to record, and a benchmark rewards whatever we chose to evaluate.

Interview the people who successfully completed the task and you may never find out why others abandoned it. Follow the documented workflow and you'll likely miss the workarounds that keep the organization running. We do something similar when we limit an evaluation to the outcomes we anticipated.

> By the time we sit down to analyze the data, we may have already excluded the people, the part of the workflow or the outcome that would've given us a reason to reconsider the whole thing.

## How do we make the invisible surface?

If I could give you a procedure guaranteed to find unknown unknowns, we'd have a bit of a problem with the terminology, wouldn't we?

**BUT!** We can make it easier for someone to point out where we've gone wrong.

For starters, write down what you're assuming. For example:

- The user understands the terminology.
- The available data is a reasonable representation of the phenomenon.
- The task has a stable definition.
- The system’s output will be used in the way we expect.
- The people affected by the system are represented by the people requesting it.

I'd be curious to see how much agreement you'd get on that last one alone.

Some of these assumptions will hold, others won't. My guess is most will come with a fairly lengthy _it depends_ (and possibly a heated discussion). Which is precisely why I'd like to have them written down.

So when you're doing the requirements analysis, have a look at who's missing.

Who doesn't use the system? Who tried it and stopped (and why)? Who's affected by a decision but has no say in the requirements? Who has to clean up after the system fails? Who knows how to do the work but would have a hard time explaining it using the terminology we came up with for the project?

I find this a useful way of revisiting the requirements. You go in expecting different opinions on how to solve a problem and it turns out you've been discussing entirely different problems.

Most evaluations focus on how well a system supports the intended task. Personally, I'd be very interested in the interactions where things went wrong. A failed interaction can reveal:

- a misleading category
- a missing state
- an unanticipated goal
- a hidden dependency
- an incorrect mental model
- a consequence that was never included in the requirements

Before we discard an interaction as noise, I'd like to know whether the person was even trying to do what we thought they were doing.

## Counterfactuals and the space around the observed data

Some of these questions got me interested in counterfactual reasoning (and what-if analysis). Going back to our dashboard, there are two slightly different questions I'd like to ask.

> A counterfactual asks what might have happened under a different condition.<sup>[6](#note-6)</sup><br />
> A what-if analysis asks how the result changes when an assumption or input changes.

Would the same person have completed the task had we given them the previous version of the interface?

And what would our dashboard look like if, alongside the average completion time, we plotted the fraction of people who started the task and never finished it?

We can change the dashboard, provided we recorded which tasks people started and can tell whether they finished them. Figuring out what the same person would've done with the previous interface takes a bit more than adding another plot.

What I like about doing this is how quickly you start questioning why you did the analysis the way you did in the first place. What happens if we:

- use a different operational definition?
- include a different population?
- exclude a particular outlier?
- change the time window?
- use another model?
- measure another outcome?
- treat an apparently irrelevant variable as relevant?

I'm not suggesting we spend the rest of our lives running every conceivable analysis. I'd like to know if our conclusion depends on a perfectly reasonable choice we made early on and subsequently forgot about.<sup>[7](#note-7)</sup>

> When we talk about robustness, we often ask how much noise we can introduce before the result changes. How much can we change the question?

## Research blind spots

There's something slightly amusing about having to specify, in considerable detail, how you intend to investigate something you don't know much about yet.

Before we even start a research project we're often expected to formulate the research question, specify the population, describe our approach and the methods we'll use, and explain how we're going to evaluate the results.

Try doing that for a phenomenon you don't have a name for yet.

It's considerably easier if there's already a dataset you can use, tools to analyze it and a fairly good idea of what constitutes a publishable result in your community. What happens to the things that don't quite fit? They may be:

- too new to have established terminology
- too ambiguous to fit a benchmark
- too small to appear in an aggregate analysis
- too interdisciplinary for one field
- too inconvenient for the prevailing explanation
- too difficult to measure with available methods

I think finding out that the categories we've been using to formulate a research question don't actually describe what we're observing is a pretty interesting research result in and of itself.

## Generative models and the space of things that do not exist

A generative model can combine patterns it learned during training and produce an answer that never explicitly appeared in the training data. It can also give you a very plausible explanation for something that doesn't exist.

That second bit tends to get generative models a pretty bad rap. And if I'm looking for factual information and get a <mark>hallucination</mark> instead, rightfully so.

Then again, what if I'm trying to come up with something I haven't thought of yet?

The model works with learned associations (most of us do too!). Some combinations correspond to things that are well documented. Others sound perfectly reasonable and have no counterpart in reality. What's interesting to me is how _useful_ some of these combinations could be, provided we don't confuse something the model made up with something we've just discovered.

Take the survey from the beginning of this post. Give a model the requirements and ask it to describe someone affected by the system who would never get to see the survey.

Now suppose it comes up with a person whose job it is to fix the mistakes made by the people using the system. They never log in themselves.

Do we have such a person in our organization?

I have no idea. But I now have a fairly specific question to ask the next time I talk to someone who works there.

And this is where it gets interesting for me. Depending on what we asked and what the model generated, are we looking at:

- an overlooked possibility
- a useful hypothesis
- a category error
- a fictional construction
- or a confident hallucination?

The model can suggest combinations we hadn't considered. We still have to figure out which of these, if any, describe the work people actually do.

I'd like to see generative systems used more often for this sort of structured disagreement. Give the model an assumption and ask it to come up with a situation in which that assumption doesn't hold. Then go and check.

After all, shouldn't we argue a bit more if we want to get better results? How much help is “You're absolutely right” going to be here?

## Conclusion

I'd like a tool that lets me explore a dataset to also give me some indication of what I've excluded from the analysis.

In the case of our dashboard, I can imagine adding a plot showing how many people abandoned the task. Provided, of course, we recorded that information.

What exactly do I visualize if we never recorded it?

I keep coming back to this when I think about the design of visualization tools. We spend a lot of time figuring out how to help someone explore their data. By then we've already decided who counts as a user, what constitutes a task, which requirements to implement and what we'll accept as evidence that we've met them.

Collecting more completion times won't tell us who gave up. A more powerful generative model might give us a very convincing explanation as to why they did. I'd still like to talk to them.

So here's a question I'd like us to ask a bit earlier, preferably while we're still figuring out what to study and how to go about it:

> What have we made impossible to notice?

---

## Notes & References

Below is a list of references so you can scan everything in one place.

<ol>
  <li id="note-1">
    <strong>Unknown unknowns</strong><br />
    Donald Rumsfeld, February 12, 2002, U.S. Department of Defense news briefing.<br />
    <a href="https://web.archive.org/web/20160406235718/http://archive.defense.gov/Transcripts/Transcript.aspx?TranscriptID=2636" target="_blank" rel="noopener noreferrer">Archived transcript</a><br />
    Extended: The well-known distinction between known and unknown unknowns. This post uses the idea specifically in relation to requirements and problem framing.
  </li>
  <li id="note-2">
    <strong>The Balanced Scorecard: Translating Strategy into Action</strong><br />
    Robert S. Kaplan and David P. Norton, 1996, Harvard Business School Press, p. 21.<br />
    <a href="https://books.google.com/books?id=mRHC5kHXczEC&amp;pg=PA21" target="_blank" rel="noopener noreferrer">Chapter 2, “Why Does Business Need a Balanced Scorecard?”</a><br />
    Extended: Kaplan and Norton quote the saying before discussing how measurement systems influence behavior. They don’t identify who coined it.
  </li>
  <li id="note-3">
    <strong>Myth: If You Can’t Measure It, You Can’t Manage It</strong><br />
    John Hunter, 2015, The W. Edwards Deming Institute.<br />
    <a href="https://deming.org/myth-if-you-cant-measure-it-you-cant-manage-it/" target="_blank" rel="noopener noreferrer">The W. Edwards Deming Institute</a><br />
    Extended: Quotes W. Edwards Deming’s rejection of the premise as “a costly myth.”
  </li>
  <li id="note-4">
    <strong>The Seven Pillars of Statistical Wisdom</strong><br />
    Stephen M. Stigler, 2016, Harvard University Press.<br />
    <a href="https://books.google.com/books?vid=ISBN9780674088917" target="_blank" rel="noopener noreferrer">Google Books</a><br />
    Extended: Stigler uses averaging to illustrate aggregation. The dashboard example asks which observations go into that average.
  </li>
  <li id="note-5">
    <strong>The Tyranny of Metrics</strong><br />
    Jerry Z. Muller, 2018, Princeton University Press.<br />
    <a href="https://press.princeton.edu/books/hardcover/9780691174952/the-tyranny-of-metrics" target="_blank" rel="noopener noreferrer">Princeton University Press</a><br />
    Extended: Develops the idea of “metric fixation”: treating a measurable proxy as the goal itself, which can distort organizational priorities and behavior.
  </li>
  <li id="note-6">
    <strong>Causality: Models, Reasoning, and Inference</strong><br />
    Judea Pearl, 2009, 2nd edition, Cambridge University Press.<br />
    <a href="https://bayes.cs.ucla.edu/BOOK-2K/" target="_blank" rel="noopener noreferrer">Author’s book page at UCLA</a><br />
    Extended: Explains how counterfactual reasoning addresses what would have happened under different conditions.
  </li>
  <li id="note-7">
    <strong>Increasing Transparency Through a Multiverse Analysis</strong><br />
    Steegen, T., Tuerlinckx, F., Gelman, A., and Vanpaemel, W., 2016, Perspectives on Psychological Science, 11(5), 702–712.<br />
    <a href="https://doi.org/10.1177/1745691616658637" target="_blank" rel="noopener noreferrer">doi.org/10.1177/1745691616658637</a><br />
    Extended: Demonstrates how conclusions can depend on reasonable analytical choices and how exploring those choices can improve transparency.
  </li>
</ol>

---

## How to Use This Post

### Share Your Experience

Feel free to:

- **Quote sections** that resonate with you
- **Share on social media** with `#unknownunknowns`
- **Start discussions** in your research community
- **Write your own response**—I'd love to read different perspectives

### Talk About It!

**Discussion**  
Have you worked on a project where you only discovered the most important requirement after you'd built the system?

How did you find out? What helped you spot an assumption, hear from someone you'd overlooked or ask a question that hadn't occurred to you initially?
