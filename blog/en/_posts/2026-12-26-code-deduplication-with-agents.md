---
layout: post
title: "code deduplication with coding agents, a workaround"
tags: [ai, tools]
description: "Coding agents write again what the project already has, and I have not found a real solution. The workaround I use, a scan and a second agent as judge before the merge, with its numbers..."
image: /assets/img/code-deduplication-card.png
related:
  - /blog/en/2026/10/27/code-freeze.html
  - /blog/en/2026/10/27/cmdfound.html
---

<style>
figure.dd { margin: 2em 0; font-family: 'PT Sans', sans-serif; color: #ccc; line-height: 1.4; }
.dd figcaption { color: #ccc; font-size: 1.05em; margin-bottom: .9em; }
.dd small { display: block; color: #999; font-size: .85em; margin-top: .8em; }
.dd-row { margin: .7em 0; }
.dd-row div:first-child { display: flex; justify-content: space-between; gap: 1em; margin-bottom: .25em; }
.dd-row b, .dd-key b { color: #fff; font-weight: normal; white-space: nowrap; }
.dd-bar { height: 14px; }
.dd-bar i { display: block; height: 100%; background: #777; border-radius: 0 4px 4px 0; }
.dd-stack { display: flex; gap: 2px; height: 26px; }
.dd-stack i { display: block; background: #555; min-width: 3px; }
.dd-stack i:last-child { border-radius: 0 4px 4px 0; }
.dd-stack i.mid, .dd-key i.mid { background: #a5a5a5; }
.dd-bar i.hot, .dd-stack i.hot, .dd-key i.hot { background: #d2505b; }
.dd-key { display: flex; flex-wrap: wrap; gap: .4em 1.6em; margin-top: .8em; }
.dd-key i { display: inline-block; width: 11px; height: 11px; margin-right: .5em; background: #555; border-radius: 2px; }
.dd-key i.mid { background: #a5a5a5; }
.dd-key i.hot { background: #d2505b; }
figure.dd-stats { display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); gap: 1.2em; }
.dd-stats b { display: block; color: #fff; font-size: 2em; font-weight: normal; line-height: 1.2; }
.dd-stats span { color: #999; font-size: .95em; }
</style>

## {{ page.title }}

###### {{ page.date | date_to_string }}

Since I started writing code with agents I have had the same problem: they
write again what the project already has. The new function works and its tests
pass, so nothing complains, and a few weeks later the same rule lives in four
places and a fix reaches one of them. "Don't repeat yourself" is in the
instructions of my projects, and it keeps happening.

I think this is still an open problem. What follows is a workaround, running
on two private projects.

<figure class="dd dd-stats">
<div><b>10,416</b><span>verdicts on pairs of functions that look alike</span></div>
<div><b>4.1%</b><span>of them were orders to merge the pair</span></div>
<div><b>6 min 24 s</b><span>added to the median branch, in one of the projects</span></div>
</figure>

### Before this

In May I tried a hook that refuses a new file unless its first lines say what
was searched. It can only check that the comment is there.

Then I read everything myself. In
[cmdfound](/blog/en/2026/10/27/cmdfound.html) I signed the functions one by one
with [code-freeze](/blog/en/2026/10/27/code-freeze.html), and the repeated ones
came out. That works for about 200 functions. The next project has more than
2,700, with several agents adding to it every day.

### The workaround

    branch
      ├─ copied blocks (jscpd)
      ├─ same code, other names
      └─ similar bodies
             │
             ▼
    judge, another agent
      ├─ different ──► recorded
      ├─ leave ──────► recorded
      └─ merge ──────► goes back
             │
             ▼
    all answered ──► main

The scan is a normal program. For copied text it uses
[jscpd](https://github.com/kucherenko/jscpd), which found 29 of 42 old copies
of ours in 1.3 seconds. Functions that were rewritten need somebody to read
them, and that is the judge, a small agent that did not write the code. The
merge waits until every pair has an answer.

<figure class="dd">
<figcaption>What was answered</figcaption>
<div class="dd-stack" role="img" aria-label="9,523 different, 464 alike but leave them, 429 merge them"><i style="flex:9523"></i><i class="mid" style="flex:464"></i><i class="hot" style="flex:429"></i></div>
<div class="dd-key"><span><i></i>different <b>9,523</b></span><span><i class="mid"></i>alike, leave them <b>464</b></span><span><i class="hot"></i>merge them <b>429</b></span></div>
<small>Both projects, November 16 to December 26, 2026.</small>
</figure>

"Leave them" matters. Without that answer you get functions with five flags to
save four lines. An exception needs a written reason, and it ends when the code
changes.

### What had to change

At first the pairs were chosen by similar names. In the second project that was
316 pairs and no duplicates. Comparing the bodies did find them. The best
example is a set of video player controls copied into six pages, with things
renamed. The volume step was already 0.05 in some and 0.1 in others, and of 19
commits that touched a player, 15 repeated the change in several files.

<figure class="dd">
<figcaption>Equal lines found between two of those players, of 249</figcaption>
<div class="dd-row"><div><span>jscpd, comparing the text</span><b>17</b></div><div class="dd-bar"><i style="width:6.8%"></i></div></div>
<div class="dd-row"><div><span>ignoring the names</span><b>233</b></div><div class="dd-bar"><i class="hot" style="width:93.6%"></i></div></div>
</figure>

### What it costs

<figure class="dd">
<figcaption>Time added to a branch until it is merged, 7 min 16 s on average</figcaption>
<div class="dd-row"><div><span>the test suite, again</span><b>5 min 48 s</b></div><div class="dd-bar"><i class="hot" style="width:100%"></i></div></div>
<div class="dd-row"><div><span>the scan</span><b>49 s</b></div><div class="dd-bar"><i style="width:14.1%"></i></div></div>
<div class="dd-row"><div><span>the judge</span><b>38 s</b></div><div class="dd-bar"><i style="width:10.9%"></i></div></div>
<small>60 branches of one project, December 22 to 26. The median is 6 min 24 s, and one in ten pays over 14 min 43 s. The time to write the fix is not included, I do not have it measured.</small>
</figure>

The expensive part was my own mistake: the check ran after the tests, so a pair
without an answer meant running everything again.

<figure class="dd">
<figcaption>205 runs that got to the check</figcaption>
<div class="dd-stack" role="img" aria-label="86 passed, 31 had something else to fix, 88 only lacked a verdict"><i style="flex:86"></i><i class="mid" style="flex:31"></i><i class="hot" style="flex:88"></i></div>
<div class="dd-key"><span><i></i>passed <b>86</b></span><span><i class="mid"></i>something else to fix <b>31</b></span><span><i class="hot"></i>only a verdict missing <b>88</b></span></div>
</figure>

### Why agents do it

My guess was the context limit. I asked the agents of both projects and went
through the logs, and found no evidence of it. They reuse what has a name. When
two functions share three steps in a row there is nothing to search for,
because nobody has extracted them yet.

A paper from September, [RepoReuse](https://arxiv.org/html/2609.35357), saw
agents read at least 98.9% of the functions they had written before, and reuse
between 67.0% and 86.4%. What helped was a list of what already exists.

<figure class="dd">
<figcaption>Reuse of their own earlier functions, in RepoReuse</figcaption>
<div class="dd-row"><div><span>no memory</span><b>30.0%</b></div><div class="dd-bar"><i style="width:30%"></i></div></div>
<div class="dd-row"><div><span>with the full source</span><b>29.2%</b></div><div class="dd-bar"><i style="width:29.2%"></i></div></div>
<div class="dd-row"><div><span>with a list of the interfaces</span><b>67.8%</b></div><div class="dd-bar"><i class="hot" style="width:67.8%"></i></div></div>
<small>Work in progress: Python libraries, and one model in this test.</small>
</figure>

### What other people do

- **Rules in AGENTS.md**, what I saw the most.
  [Claude Code's documentation](https://code.claude.com/docs/en/memory.md) says
  there is no guarantee that they are followed.
- **Review by a person.** GitHub
  [recommends](https://github.blog/ai-and-ml/generative-ai/agent-pull-requests-are-everywhere-heres-how-to-review-them/)
  searching for an existing version of every new helper.
- **Review by another agent**, as in Claude Code's
  [/simplify](https://code.claude.com/docs/en/commands.md).
- **A limit in CI.** Sonar
  [allows 3%](https://www.sonarsource.com/blog/how-to-optimize-sonarqube-for-reviewing-ai-generated-code/)
  of duplicated code by default.
- **Cleanup on a schedule.**
  [OpenAI](https://openai.com/index/harness-engineering/) spent Fridays
  cleaning by hand, it did not scale, and now agents do it.
- **Leave the copies.** There is
  [a case for it](https://justinholt.com/blog/the-case-against-dry-in-the-agentic-age/):
  a change to a copy breaks one place, a change to a shared function breaks
  many. I agree for markup. For business rules I do not, and neither does its
  author.

One [experiment](https://www.javieraguilar.ai/en/blog/ask-the-agent-to-refactor/)
compared several of these with three agents. Only asking for a refactor
improved the code of all three, and one of them sometimes silenced jscpd with a
comment. I did not find anybody who shows that this is solved.


### Why it is only a workaround

- It arrives late. The copy is already written when the check finds it.
- Of every 24 answers, 23 do not ask for a merge.
- Any edit to a function, even far from the shared lines, opens its pairs
  again. One has come up about 35 times, always "different".
- The judge sees two functions and no architecture. Some of its orders had to
  be overruled.

What I would like is for the agent to know, before writing, that the thing
exists. If you have solved this, tell me in the comments.

That's it, happy hacking! &#128522;
