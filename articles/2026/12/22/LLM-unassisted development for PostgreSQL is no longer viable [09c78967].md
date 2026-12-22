---
id: "09c789679a613cdf"
title: "\"LLM-unassisted development for PostgreSQL is no longer viable\""
url: "https://postgresql.org/message-id/flat/CA%2BTgmoaX%3D51j7nyJkLpoy%2BnggcK%3DxP31v8Om9Ff_Pxo-Pzt7Lw%40mail.gmail.com"
link: "https://postgresql.org/message-id/flat/CA%2BTgmoaX%3D51j7nyJkLpoy%2BnggcK%3DxP31v8Om9Ff_Pxo-Pzt7Lw%40mail.gmail.com"
source: "PostgreSQL Mailing List Archives"
domain: "postgresql.org"
source_type: "community"
collector: "hackernews"
date: "2026-12-22T09:34:02Z"
published_date: "2026-12-22"
collected_at: "2026-12-22T13:03:44Z"
authors: ["MrBuddyCasino"]
language: "en"
summary: "Hi hackers,\nI started writing this as a reply to Robert Haas's thread [1],\nbut felt my message grew to something else, hence this thread.\nI just can't see why we'd want to commit PostgreSQL patches faster\nthan we can understand them.  I'd feel the same way even if LLMs\nwrote perfect code.\nI've been experimenting with LLM-assisted coding since December 2, 2022,\nwhen a friend told me about this…"
tags: []
orgs: ["OpenAI"]
topics: ["agents & coding", "models & research"]
content_source: "fulltext"
word_count: 19667
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51004026"
score: 10
comments: 0
community: "Hacker News"
---

# "LLM-unassisted development for PostgreSQL is no longer viable"

PostgreSQL Mailing List Archives · MrBuddyCasino · 2026-12-22

Hi hackers,
I started writing this as a reply to Robert Haas's thread [1],
but felt my message grew to something else, hence this thread.
I just can't see why we'd want to commit PostgreSQL patches faster
than we can understand them.  I'd feel the same way even if LLMs
wrote perfect code.
I've been experimenting with LLM-assisted coding since December 2, 2022,
when a friend told me about this new thing called ChatGPT.
I think LLMs can be a net positive if you're careful.  What I find
most dangerous about them is how obedient they are.  Give one a
problem and it'll find some way to "solve" it.  When an LLM gives me
a PostgreSQL patch that seems to work, I ask the same model to find a
bug in it.  Quite often it finds one.
Why would it generate code that it "knows" is buggy?
Maybe it's not that different from how humans code, though.  I
sometimes implement the happy path first.  If I know there's a case
I'm leaving for later, I can at least make the code throw an error
when it gets there.
I think LLMs have brought the cost of developing some products down to
basically just the cost of energy.  I mean the ones where there are no
right or wrong answers.  For software where an answer can be factually
wrong, I think development has gotten cheaper too, but not nearly as
much.
Before LLMs, I don't think you saved much development time just
because your users could live with the occasional bad result.  For human
developers, it's not actually faster to write code they don't
understand, since the codebase then quickly becomes unmaintainable and
development inevitably slows down.
With LLMs, this has changed.  Progress can be made quickly, at the cost
of no one understanding the code in detail.
Two examples come to mind:
- Text-to-image generation: There is no one "correct" answer.  The
result can be good or bad to varying degrees.
- A spam filter is somewhere in between.  I get to decide what counts
as spam in my inbox.  For each message, the filter either gets that
call right or it gets it wrong.
I'd happily use a spam filter that gets 99.9% of my mail right.  If
PostgreSQL returns 999 of the 1,000 rows that match my WHERE clause,
I'm filing a bug report.
The new vibe coding culture seems perfectly suited to products where
users can live with the occasional bad result.  I think it's inherently
unsuitable for PostgreSQL.  I trust it to keep my data safe.
There was a good article on Hacker News the other day:
"The spectrum between coding and vibe coding"
(https://dmitryfrank.com/articles/ai_for_coding_in_2026)
To me, it seems quite obvious that for a mission-critical project like
PostgreSQL, we should never exceed the "vibetyping" level.  That is,
using LLMs to generate code is fine as long as you've designed it and
fully understand it.
I can absolutely see why a group of people would want to do the opposite
and experiment with a "VibegreSQL" fork coded entirely by LLMs, where
humans just come up with features and fully automate the development
pipeline.
I'm not that interested in VibegreSQL myself, but I think it could be good
for PostgreSQL if it existed.  A separate project would give hackers
who want to commit patches faster than they can understand them a
place to do just that.  They could try out new ideas there first, and
VibegreSQL could be used by applications that are perfectly fine with
their queries producing correct answers most of the time.
I also think there would be some overlap between the people interested
in PostgreSQL and those interested in VibegreSQL.  I think the most
difficult part would be recruiting users for VibegreSQL who are willing
to jeopardize their data for the extra features and performance it
offers.  I think most vibe-coded products would still default to "Just
Use Postgres."
If I post a patch to -hackers, I should be able to explain every line.
I admit I haven't always lived up to that myself.
Suppose I leave something out of a prompt because I think it's obvious.
Even a perfect LLM could do exactly what I asked and still make the
opposite assumption.  If that detail also gets left out of its English
summary, I can agree with every word of it and still be wrong about
what the code does.  That's why I want to read the code myself.
I've been experimenting with the "vibetyping" approach for a long time.
My advice is to let all your LLMs look for bugs before you sit down to
review the patch yourself.  When a model finds one, ask it to write
a regression test and show you that it fails for the reason the model
gave.  Then ask it to fix the bug and show you that the same test
passes.  Repeat until they can't find any more bugs.  Only then look
at the code yourself.  Otherwise, you risk wasting your review time
if bugs are later found in the code you just reviewed.
Suppose I go beyond "vibetyping" and vibe code a prototype locally.
I can try it out and get some confidence that the feature would be
useful if implemented correctly.  At that point, why not just post
the prompt I used?  Hackers could review the prompt itself and say
what they'd change about the feature.
If there's some agreement on what would be worth pursuing, I can
work out how I want to implement it and have the LLM write the patch.
Once I understand the code and think it's ready for review, I can
post it.
I'm not suggesting any hard policy or anything, because I know we stay
away from such things, which I agree is good.  I just think we need to
think actively about these things, and since we're a community where we
all want to collaborate, I don't think there's any conflict here.
I think even the hackers submitting the most LLM-assisted patches would
also welcome some guidance and some informal new protocols for coping
with this new reality.
/Joel
On Tue, Dec 8, 2026 at 7:14 AM Joel Jacobson <joel(at)compiler(dot)org> wrote:
> I just can't see why we'd want to commit PostgreSQL patches faster
> than we can understand them.  I'd feel the same way even if LLMs
> wrote perfect code.
I mean, the problem here from my point of view is that we're now
living in a world where computers are finding bugs extremely quickly,
and the humans are not keeping up. Now that is not to say that I
really want to start blindly committing things to the tree without
human understanding, because I agree with you that along that path
lies disaster. But the current situation is not sustainable, either.
People's patches on -hackers are getting ignored more than ever
before, and it's always been a problem to some degree. Many committers
have almost given up on getting any new features done, because the
backlog of bug fixes is crushingly large. Some people's time, like
mine, is being rerouted heavily into security work, and there's no
real end in sight.
I don't want to spend the rest of my career fixing bugs in other
people's code, or my own, while the backlog of unfixed bugs grows ever
larger and more and more promising feature patches are ignored because
nobody has time to look at them. I would argue that, even before LLMs
hit the scene, PostgreSQL was struggling to find and train enough new
committers and contributors. Sure, we had a steady stream of good new
people entering the development community, but we also had a lot of
people get burned out and move on, or get burned out and keep
contributing but with more personal guardrails in place to keep
themselves from losing their mind. Now, because of the increased
mailing list traffic and the absolute onslaught of bugs and security
issues, the problem is way, way worse.
Now, none of that is to say that we should just have LLMs do
everything and abdicate thought. But we also cannot ignore the fact
that LLMs are rapidly becoming better than humans both at finding bugs
and at fixing them. The finding is stronger than the fixing, and
judgment about what to fix and how is even more lacking, but any patch
that anyone commits in 2026 without checking it for issues with an LLM
is going to find that it has issues, and I suspect what we're going to
find increasingly is that it's not good enough to just use some LLM,
you have to use a really strong LLM or the issues you didn't find will
be surfaced by the more powerful tool somebody else throws at them, or
a better-steered tool with more effective guidance about what to
investigate.
This means that LLM-unassisted development for PostgreSQL is no longer
viable. If you choose not to use the tools, you're leaving it to
someone else to run them for you: a reviewer, a committer, a
hyperscalar's vulnerability-scanning program, likely multiple of the
above. On anything other than the most trivial patch, there are going
to be findings that matter.
I kind of think that sucks. I became a programmer because I enjoy
coding, and I like to think I'm pretty smart. Some people might say
that I like thinking that I'm smart a little too much, and I would
have difficulty refuting that allegation. I'm glad that on my own
personal laptop, I can write code however the heck I want and nobody
gets to say that I did it wrong. But when I'm coding on PostgreSQL, or
reviewing someone else's code, the entire Internet gets to say that I
did it wrong, and that is, in fact, what the entire Internet is doing.
And given all that, I think we have to ask how we can get more
leverage out of LLMs. In order to get to do the fun parts of
development -- designing features, solving architectural problems,
discussing design ideas with other hackers -- I have to be able to
keep up with the flow of bug and security reports and still have some
time left over. Right now, I am not able to do that, and what I am
hearing is that zero committers are able to do that. I don't think I
can actually overstate how bad this is. The percentage of my email
that I have time to read is tiny. The percentage of the issues that
pass before my eyes that I can fix is tiny. Every fix requires far
more effort on my end than it did from whoever reported the problem.
Often, it requires far more effort from my end than it did from
whoever sent the patch, because if the patch breaks something, the
other committers are going to look at me, not the author.
So I really, really need tools that can reduce my workload right now.
I need ways to know what issues are outstanding, which ones have
patches, and which of those patches an LLM reviewer thinks are good,
and which of those patches are in areas of the code that I understand.
I need to be able to use an LLM to do as much of the work on each
patch as possible, so that hopefully someday I can spend time on real
engineering instead of fixing comments that somebody put in the wrong
place, or downloading a patch only to find out that it's riddled with
issues that a 15-second review pass with an LLM can find. Every time I
do that latter thing, it wastes an hour of my time or more, reading
through the review report and writing up all the issues and sending
them back to the submitter. For the past few weeks I almost haven't
stopped working from the time I wake up in the morning until the time
I go to sleep at night, and I feel like every day I'm *much* further
behind at the end than at the beginning.
That is obviously not going to be workable long term. So IMHO, there
are only two ways forward. One is we find a way to use the tools that
are finding all the bugs to fix them so that we, as humans, can do
interesting engineering again someday. The other is that we decide
PostgreSQL is a hobby project that isn't expected to be solid enough
to use for real production workloads, and then ignore all the bug and
security reports that we don't feel like fixing.
-- 
Robert Haas
Databricks
Hi Joel and Robert,
On Tue, Dec 8, 2026 at 9:30 AM Robert Haas <...> wrote:
> On Tue, Dec 8, 2026 at 7:14 AM Joel Jacobson <joel(at)compiler(dot)org> wrote:
> > I just can't see why we'd want to commit PostgreSQL patches faster
> > than we can understand them. I'd feel the same way even if LLMs
> > wrote perfect code.
>
> I mean, the problem here from my point of view is that we're now
> living in a world where computers are finding bugs extremely quickly,
> and the humans are not keeping up.
I agree with Joel's core point here. We should not commit code that
we cannot stand behind. For a database, "mostly right" is never good
enough. The patch author still has to own the design and correctness.
At the same time, I share Robert's concern about sustainability. One
factor we should not underestimate is how fast models are improving.
Even compared to six months ago, the jump is dramatic. Frontier
models now understand PostgreSQL internals much better. They can
already reason about subtle bugs and assist with code review. Our
assumptions from earlier this year are already getting stale. That
trend does not seem to be slowing down.
> So I really, really need tools that can reduce my workload right now.
> I need ways to know what issues are outstanding, which ones have
> patches, and which of those patches an LLM reviewer thinks are good,
> and which of those patches are in areas of the code that I understand.
This feels like the real bottleneck. The question is not whether to
use LLMs. The question is how fast we can adapt our workflows.
Two things seem especially important:
1. Patch authors should do more verification up front. Authors can
use strong models to find bugs and write regression tests first.
That keeps obvious issues from wasting committer time.
2. Committers need better tooling for triage and review. Otherwise,
the flood of bug reports and patches will only get worse.
I like to use LLMs to solve this LLM-driven workload. One big advantage of
LLMs is breadth. They have solid working knowledge across all areas.
I do not presume to know the ideal workflow for committers. Recently, I
built a client called pgthreads to explore what Robert described. It
pulls threads from pgsql-hackers and pgsql-bugs into one UI. It adds a
GitHub-style diff view and supports MCP for agents.
In my workflow, I ask LLM to fanout unanswered bug reports to pre-filter
them. It leaves its notes in the UI rather than on the list. Then I
review the diff myself in the same view. It also includes a sandbox
feature. That lets me spin up a patched build quickly for human review.
This has been very helpful for my own workflow. I do not know how well
it would fit other people's workflows. If folks are interested, I would
be happy to improve it further.
I want PostgreSQL to stay strong for the next 30 years. The rest of
the software world is moving much faster now. I am worrying if our process
stays stuck on manual triage and review, we risk losing momentum.
[1] https://github.com/Shihao-Zhong/pgthreads
Thanks,
Shihao
On Tue, Dec 8, 2026 at 9:30 AM Robert Haas <robertmhaas(at)gmail(dot)com> wrote:
> I mean, the problem here from my point of view is that we're now living in
> a world where computers are finding bugs extremely quickly,
> and the humans are not keeping up.
This is true, but the situation is also not as bad as it might seem. There
are a finite number of bugs to be found in our existing code, and once we
get through that initial pain, the tide should shift again. More
importantly, we are holding existing new code to a higher level of review
than ever before, so our overall code quality is increasing, meaning that
the number of bugs found in our code by LLMs will someday change from a
tsunami to a droplet. How long that takes, I don't know, but that's the
future I see.
> you have to use a really strong LLM or the issues you didn't find will be
> surfaced by the more powerful tool somebody else throws at them, or a
> better-steered tool with more effective guidance about what to investigate.
>
Great point.
I need to be able to use an LLM to do as much of the work on each patch as
> possible, so that hopefully someday I can spend time on real engineering
> instead of fixing comments that somebody put in the wrong place, or
> downloading a patch only to find out that it's riddled with issues that a
> 15-second review pass with an LLM can find. Every time I do that latter
> thing, it wastes an hour of my time or more, reading through the review
> report and writing up all the issues and sending them back to the submitter.
That kind of gets into a separate issue, which is that there is no
coordination between people, so a bug report or patch may be looked at by
one person, by zero people, or by 30 people. Maybe all 30 read it, but
someone replies first, and they then "own" it. The other 29 have really
just wasted a lot of time (not totally wasted, per the "many eyeballs"
theory, but still...). I'd be happy to dig into more bug reports and help
triage/fix them, but part of the reason I do not is that by the time I do,
someone smarter and faster than me (e.g. all the committers) has already
waded in. I do agree the committers are overwhelmed at the moment. I don't
know the solution, but there are definitely some inefficiencies built into
our existing workflows that are not helping.
-- 
Cheers,
Greg
On Tue, Dec 8, 2026 at 10:25 AM shihao zhong <zhong950419(at)gmail(dot)com> wrote:
> 1. Patch authors should do more verification up front. Authors can
> use strong models to find bugs and write regression tests first.
> That keeps obvious issues from wasting committer time.
Correct. And we need a way to verify whether or not they did that.
> 2. Committers need better tooling for triage and review. Otherwise,
> the flood of bug reports and patches will only get worse.
Also correct.
On Tue, Dec 8, 2026 at 10:29 AM Greg Sabino Mullane <htamfids(at)gmail(dot)com> wrote:
> This is true, but the situation is also not as bad as it might seem. There are a finite number of bugs to be found in our existing code, and once we get through that initial pain, the tide should shift again. More importantly, we are holding existing new code to a higher level of review than ever before, so our overall code quality is increasing, meaning that the number of bugs found in our code by LLMs will someday change from a tsunami to a droplet. How long that takes, I don't know, but that's the future I see.
I don't even know how to respond to this. It's so totally disconnected
from the reality that I inhabit that I'm almost at a loss for words. I
marked this email unread three times and came back to it later hoping
that I would have better luck thinking of a constructive response the
next time.
My belief is that, basically, everything you've said here is wrong.
While it is in some sense true that there are only a finite number of
bugs, it's not true in a way that makes any difference in real life.
It's like saying that there are only finitely many grains of sand on
the seashore, so once we throw them all into the ocean the beach will
be gone. But the ocean washes the sand back onto the shore, and it
also breaks down rocks to create new sand. And in a similar way,
models are continually getting better at finding bugs, and any new
development work we do is going to create new bugs. So the torrent
isn't theoretically never-ending: if we freeze new feature development
from now until models stop improving, some unknown number of years
from now, and we only work on bug fixes from now until we clear the
backlog, then yes, we would have no bugs any more.
But that will also kill the project. At our current rate of
bug-fixing, we will all literally die of old age before all the bugs
are fixed, even if the models stop improving in the near future, which
I bet they won't. And our current rate of bug-fixing is unsustainable,
because the committers (and I'm guessing, many others) are already
sick and tired of doing nothing but bug fixing. Even if catching up is
theoretically possible -- and I'm not sure it is, because the models
may continue to improve for the foreseeable future -- people are going
to start quitting the project long before we do. I suspect some people
are quiet-quitting already.
On Tue, 08 Dec 2026, Greg Sabino Mullane <greg(at)turnstep(dot)com> wrote:
> I'd be happy to dig into more bug reports and help
> triage/fix them, but part of the reason I do not is that by the time I do,
> someone smarter and faster than me (e.g. all the committers) has already
> waded in.
I am working in this direction: I already categorized all threads on
bugs/hackers into bugs/features/refactoring/performance
improvements/etc (visible on hackorum), and I am currently processing
all bugs with LLMs: writing a reproducer for them, verifying if they
were already fixed or not (if yes, by which commit), if not which
branches are affected, bisecting the commit causing it, and also
triaging them between low/medium/high, so far I've done around 2000
threads (everything back to 2023), and there's around 2800 more to
process (back until 2017). All that is left is the dashboard part for
it, and then I'll make this public for everyone. It clearly won't be
perfect, but it is at least a starting point, without this, nobody has
to chance to look at the several thousands existing bug reports, or
the 100+ new every month.
> This is true, but the situation is also not as bad as it might seem. There
> are a finite number of bugs to be found in our existing code, and once we
> get through that initial pain, the tide should shift again.
I don't feel this positive about this. Hackers is a quite depressing
mailing list in the last few months:
- When I start a thread about a feature/idea, it has very little
chance to receive any reply (especially from committers), as everyone
is focusing on bugs so much. But other contributors are the similar,
the overall ratio of emails about bugs vs everything else was 30-70
earlier, now it's 60-40 and steadily getting worse and worse. I
recently started to work on statistics about this[1] based on the
classification I mentioned above: the number of active major/big
feature threads increased by 40% compared to previous release cycles,
yet committer replies to them dropped significantly: the ratio of how
many threads receive committer replies is half of what it used to be,
and the average number of responses is 1/4.
- Bug fixes are also hit and miss, it seems like small trivial fixes
are usually noticed and committed early, but more complex cases quite
often fall into the same category as bigger features.
- Reviewing bug threads (which seems more practical than features, as
those are much more likely to get committed currently) is also
relatively boring: these fixes most of the time don't require
difficult design questions, LLMs find the proper approach more often
than not. Apart from the question of "could we fix this differently,
would that be better?", most of the reviews in the past months are:
(1) reading the patch for unnecessary LLM comments (2) pointing out
tests that shouldn't be committed (3) running LLM reviews and pointing
out remaining issues/corner cases not handled by the patch. So much of
this could be automated/avoided. (And I do hope that we can automate
it, that's why I already mentioned in another thread[2] and on discord
that I plan to simply publish my LLM-review automation and its
results, so people can look at it directly. I am a bit late with
publishing this, I was planning to do that a week earlier, mainly
because I got distracted with the bug triaging part.)
[1]: https://percona.community/blog/2026/12/03/the-day-postgresql-stood-still/
[2]: https://www.postgresql.org/message-id/CAHdozsTTzh2Rhz5m0LMwy7zBOz3EzQCnuoTAGi7DPwJpLO0X-Q%40mail.gmail.com
Robert Haas <robertmhaas(at)gmail(dot)com> wrote:
> On Tue, Dec 8, 2026 at 10:25 AM shihao zhong <zhong950419(at)gmail(dot)com> wrote:
> > 1. Patch authors should do more verification up front. Authors can
> > use strong models to find bugs and write regression tests first.
> > That keeps obvious issues from wasting committer time.
> 
> Correct. And we need a way to verify whether or not they did that.
Shouldn't then LLM review be integrated somehow into the CF application?
-- 
Antonin Houska
Web: https://www.cybertec-postgresql.com
On Tue, Dec 8, 2026, at 15:29, Robert Haas wrote:
> On Tue, Dec 8, 2026 at 7:14 AM Joel Jacobson
> <joel(at)compiler(dot)org> wrote:
>> I just can't see why we'd want to commit PostgreSQL patches faster
>> than we can understand them.  I'd feel the same way even if LLMs
>> wrote perfect code.
>
> I mean, the problem here from my point of view is that we're now
> living in a world where computers are finding bugs extremely quickly,
> and the humans are not keeping up.
Robert, when we met at PGConf.EU in Valencia, you told me about
the situation.  I promised you I'd try to do "something" to help.
With this email, I bring you that "something":
https://pgcommitfest-triage-demo.duckdns.org
It's based on this reasoning:
My gut feeling is that PostgreSQL has not become a buggier
software project over the last few years.  Instead, my guess is
that the avalanche of bug reports is mostly due to LLMs finding
bugs in old code.  There are bugs in new code too, of course, but
I suspect they're appearing at about the same rate as before.
Even before the LLM era started, there were, of course, bug reports
by hackers who spotted bugs just by looking at code, without any
report from users hitting the bug in production.
Some bugs are, of course, difficult to detect in production, so
this categorization isn't perfect.  But I don't think any triage
strategy can ever be perfect.
So, I asked Codex to classify the Bugfix patches in the Open and
Draft CFs, deriving a YES/NO "Reported in production" value for
each patch.  This lets us see how selective the field might be,
assuming the classification is accurate.
The split is striking!  Codex marked only 16 of the 382 Bugfix
patches in the Open CF as "Reported in production".
If we believe that -- all other things being equal -- a human
having a problem in production should be given priority over a bug
found by an LLM without a known production report, then this seems
like an attractive sorting dimension.
My conclusion is therefore that the very first thing to flag
for a bug report is whether it happened to a user in production:
1. Reported in production: [YES/NO]
Second, I think we need these two fields:
2. Likelihood: [Low/Medium/High]
3. Severity: [Low/Medium/High]
Or maybe just a single Priority field.
Just as the people handling triage in hospitals are trained nurses,
these fields would need to be set by experienced hackers who agree
on what the values mean.
However, having these fields in the Commitfest system would at
least mean that the workload of setting them could be spread among
a group of hackers, and the values would only need to be set once
per patch.
Likelihood and Severity should, of course, be set regardless of
whether the bug was reported in production.  But by setting
"Reported in production" first, which LLMs are hopefully good
enough to derive automatically for us, we could prioritize the
manual work of setting Likelihood and Severity.
I totally understand and agree that the situation is very complex.
Security bugs already have their own reporting and handling
procedures.
However, when making difficult decisions, it certainly helps to
have more data, but only if the data is of high quality.  Otherwise,
we'd just be wasting time that could be spent fixing bugs.
The prototype was fully written using Codex.  It's meant to give
you an idea of what it would feel like to have these fields in
the system:
Open CF -> Bugfix triage:
https://pgcommitfest-triage-demo.duckdns.org/63/?tag=1
Bugfix overview:
https://pgcommitfest-triage-demo.duckdns.org/bugfix-overview/
Notice the "Reported in production only" checkbox.
Here is the branch:
https://github.com/joelonsql/pgcommitfest/tree/codex/bugfix-triage-prototype
Zsolt, I know about your Hackorum project.  I just wanted to try
adding these fields to Commitfest to see how that would feel.
I think the two approaches complement each other nicely.
I look forward to any feedback!
On Tue, 08 Dec 2026, Antonin Houska <ah(at)cybertec(dot)at> wrote:
> Shouldn't then LLM review be integrated somehow into the CF application?
and
On Tue, 08 Dec 2026, Joel Jacobson <joel(at)compiler(dot)org> wrote:
> Zsolt, I know about your Hackorum project. I just wanted to try
> adding these fields to Commitfest to see how that would feel.
> I think the two approaches complement each other nicely.
I know, the commitfest is more official and widely used than hackorum
is. I also considered offering that as an idea to the commitfest
developers, and I might still do (the same scripts that process and
associate the data to hackorum could also post info to the commitfest
app with an api, since I already know which threads have commitfest
entries)
However, the reason I am not prioritizing them is because only 40% of
the committed patches have CF entries, and less than 40% of the patch
submission overall have CF entries. If we focus on doing something as
"commitfest only", we ignore 60% of the patch threads, and that's a
significant amount. That's already the reason why hackorum is running
CI and automatic branch creation for all patches, to cover the
remaining 60%. I understand why back when it was created writing a
manual submission application was a good idea, but I think today, with
more resources, LLMs and other automations available, we shouldn't
rely on users doing chores manually, when we can automate things.
> 2. Likelihood: [Low/Medium/High]
> 3. Severity: [Low/Medium/High]
I am using one severity/impact field, and several other helper fields
(for example the effect: corruption / wrong results / crash / error /
cosmetic), another field describing if it is an ordinary easy to hit
bug or soemthing that requires a very specific setup, but otherwise
the idea seems to be similar. (And it also has an check to detect if
somebody sends a possibly security issue to bugs/hackers, and to not
publish anything automatically for those).
On Tue, Dec 8, 2026 at 4:14 PM Zsolt Parragi <zsolt(dot)parragi(at)percona(dot)com> wrote:
> I know, the commitfest is more official and widely used than hackorum
> is.
This is why I'm proposing a bug tracker in
http://postgr.es/m/CA+TgmoadFyA0pAM-4FzE6tXyj=cp-798ZZSMmTDU92FHgdQkTA@mail.gmail.com
You've built something on hackorum, Jeff Davis has got his AI annex
thing, and here Joel has got another thing. Lots of people have things
they've built to try to deal with this, but there's no agreement to
all try to use the *same* thing, so there's a lot of duplication of
effort here. The results are also, IMHO, not that great. People
building systems around the list can't make up for the fact that the
list itself is inundated. I grant you that it's inevitable that
something will be inundated, but it doesn't have to be pgsql-hackers.
Also, I think having the structure -- what's open/closed, what's
related, what's been AI-reviewed, etc. -- should be properties we
store and update in a shared system, not reconstructed from emails.
cfbot does that, and that's part of the value it provides (or tries to
provide).
Also, on hackorum specifically, it really looks like it wants to be my
email client, and I have zero interest in replacing my email client.
On Wed, Dec 9, 2026, at 14:53, Robert Haas wrote:
> On Tue, Dec 8, 2026 at 4:14 PM Zsolt Parragi <zsolt(dot)parragi(at)percona(dot)com> wrote:
>> I know, the commitfest is more official and widely used than hackorum
>> is.
>
> This is why I'm proposing a bug tracker in
> http://postgr.es/m/CA+TgmoadFyA0pAM-4FzE6tXyj=cp-798ZZSMmTDU92FHgdQkTA@mail.gmail.com
>
> You've built something on hackorum, Jeff Davis has got his AI annex
> thing, and here Joel has got another thing. Lots of people have things
> they've built to try to deal with this, but there's no agreement to
> all try to use the *same* thing, so there's a lot of duplication of
> effort here. The results are also, IMHO, not that great. People
Not sure you looked at my thing yet.  I have not created something
new.  I've just built upon the existing commitfest app.  The demo
is just on a different server so you can play with it.  The goal is
of course to improve the official commitfest app.
I think we should at least try some incremental improvements
of our existing tooling.
As a contributor, I'm actually quite happy with the mailinglist,
cfbot, and commitfest app.  I think it kinda works, but totally
understand why committers don't think so, and I want to help
to improve your working conditions.
On Wed, 09 Dec 2026, Robert Haas <robertmhaas(at)gmail(dot)com> wrote:
> Also, I think having the structure -- what's open/closed, what's
> related, what's been AI-reviewed, etc. -- should be properties we
> store and update in a shared system, not reconstructed from emails.
> cfbot does that, and that's part of the value it provides (or tries to
> provide).
Hackorum is the same in this regard: tags, triage info, open-closed,
bug/not-a-bug/etc all stored in the database. Similarly all the
LLM-processing for the bugs I am doing is stored in the database, and
then for the triage info the LLM classification will be only the
initial value, users can edit and change it.
I agree that consolidating efforts into a single application would be
better, but then also trying different approaches and seeing how each
of them work is also useful.
> Also, on hackorum specifically, it really looks like it wants to be my
> email client, and I have zero interest in replacing my email client.
If you have a separate traditional issue tracker, you replace your
email client with that, and then you can no longer read it as emails
(or at least it will be in a different format). With hackorum, you can
read the emails as email or online, the list remains there as-is. For
bugs, I'll add a dashboard/overview for the classification, LLM
reproducers and other information, and then if you want you can look
up bugs and their relations there, while keeping the conversation
itself with a normal email client.
On Tue, Dec 8, 2026 at 9:30 AM Robert Haas <robertmhaas(at)gmail(dot)com> wrote:
>
> On Tue, Dec 8, 2026 at 7:14 AM Joel Jacobson <joel(at)compiler(dot)org> wrote:
> > I just can't see why we'd want to commit PostgreSQL patches faster
> > than we can understand them.  I'd feel the same way even if LLMs
> > wrote perfect code.
>
> I mean, the problem here from my point of view is that we're now
> living in a world where computers are finding bugs extremely quickly,
> and the humans are not keeping up. Now that is not to say that I
> really want to start blindly committing things to the tree without
> human understanding, because I agree with you that along that path
> lies disaster. But the current situation is not sustainable, either.
> People's patches on -hackers are getting ignored more than ever
> before, and it's always been a problem to some degree. Many committers
> have almost given up on getting any new features done, because the
> backlog of bug fixes is crushingly large. Some people's time, like
> mine, is being rerouted heavily into security work, and there's no
> real end in sight.
I take issue with the idea of fixing bugs at machine-speed when those
bugs were generated at human speed. Right now we have the problem of
bugs being _found_ at machine speed, but those bugs were generated at
human speed -- over the course of 30 years (which is the problem). As
soon as we start committing fixes at machine speed, we will also be
generating bugs at machine speed. And that sounds terrible. Jeff's AI
Annex reported two bugs in features I had committed recently (one a
few weeks ago, the other a year-ish ago). Both were reviewed by
multiple people using multiple LLM models (granted the more recent one
by more advanced models). I would really like to avoid generating new
bugs at machine speed.
- Melanie
On Wed, Dec 9, 2026, at 15:25, Melanie Plageman wrote:
> ... As soon as we start committing fixes at machine speed, we will also be
> generating bugs at machine speed. And that sounds terrible.
+1
This was extremely well articulated.  I failed to express this idea
concisely myself.  Thanks!
On Wed, Dec 9, 2026 at 9:25 AM Melanie Plageman
<melanieplageman(at)gmail(dot)com> wrote:
> I take issue with the idea of fixing bugs at machine-speed when those
> bugs were generated at human speed. Right now we have the problem of
> bugs being _found_ at machine speed, but those bugs were generated at
> human speed -- over the course of 30 years (which is the problem). As
> soon as we start committing fixes at machine speed, we will also be
> generating bugs at machine speed. And that sounds terrible. Jeff's AI
> Annex reported two bugs in features I had committed recently (one a
> few weeks ago, the other a year-ish ago). Both were reviewed by
> multiple people using multiple LLM models (granted the more recent one
> by more advanced models). I would really like to avoid generating new
> bugs at machine speed.
That's an interesting point, and I agree that there's a risk there.
But I'm still having a hard time with the idea that we want to go on
as we are.
On Tue, Dec 8, 2026 Robert Haas <robertmhaas(at)gmail(dot)com> wrote:
> none of that is to say that we should just have LLMs do
> everything and abdicate thought.
On Wed, Dec 9, 2026 Melanie Plageman <melanieplageman(at)gmail(dot)com> wrote:
> Both were reviewed by multiple people using multiple LLM models
> (granted the more recent one by more advanced models).
An AI reviewer is modeled on the human brain, so it carries the
same kind of risk as a human reviewer: it can be confidently
wrong, and it can miss what it was not steered to look at.
Melanie's example shows this.
That is why I think our existing review process matters more now,
not less. The process exists because no single reviewer, human or
not, is reliable enough on their own.
On Tue, Dec 8, 2026 Antonin Houska <ah(at)cybertec(dot)at> wrote:
> Shouldn't then LLM review be integrated somehow into the CF
> application?
+1. My suggestion is simple: add AI reviewers to the process
alongside the natural-intelligence reviewers we already have
(that's us :-)), and keep the review standard unchanged. An AI
review can be one more reviewer on a patch. It should not replace
any step, lower the bar for what gets committed, or count as the
author understanding their own code.
Best regards,
Henson
On 2026-Dec-09, Melanie Plageman wrote:
Yeah, I agree 100% with this.  And I want to point out that a bug
reporter that finds a ton of bugs using an LLM and then throwing the
report at us without any further consideration is not doing anything
very valuable.  I think we should, at the very least, ask those people
to include a well-considered patch together with their report, or else
just don't report anything at all.  (Some reporters do this already.)
I mean, it's one thing if a user runs into a problem and they want it
fixed.  That's on us, 100%.  But if it's somebody running LLMs all day
to find cases that no actual user really cares all that much about, then
the effort we require from them should go way up.
-- 
Álvaro Herrera               48°01'N 7°57'E  —  https://www.EnterpriseDB.com/
"I'm always right, but sometimes I'm more right than other times."
(Linus Torvalds)
https://lore.kernel.org/git/Pine(dot)LNX(dot)4(dot)58(dot)0504150753440(dot)7211(at)ppc970(dot)osdl(dot)org/
> On 10 Dec 2026, at 11:35, Álvaro Herrera <alvherre(at)kurilemu(dot)de> wrote:
> I mean, it's one thing if a user runs into a problem and they want it
> fixed.  That's on us, 100%.  But if it's somebody running LLMs all day
> to find cases that no actual user really cares all that much about, then
> the effort we require from them should go way up.
It's also worth considering that a bug which is X years old has been in
production for X years in mission critical systems without getting reported.
(This is not strictly true since we have dropped the ball on many bugs reported
over the years.) There is absolutely value in fixing it, and we should, but it
should reflect on our prioritization.  Sometimes an obscure LLM-found 30 year
old bug warrants a stop-the-world response and sometimes it can be handled with
less urgency leaving room for the features users look forward to.
--
Daniel Gustafsson
On 12/10/26 12:01, Daniel Gustafsson wrote:
>> On 10 Dec 2026, at 11:35, Álvaro Herrera <alvherre(at)kurilemu(dot)de> wrote:
> 
>> I mean, it's one thing if a user runs into a problem and they want it
>> fixed.  That's on us, 100%.  But if it's somebody running LLMs all day
>> to find cases that no actual user really cares all that much about, then
>> the effort we require from them should go way up.
> 
> It's also worth considering that a bug which is X years old has been in
> production for X years in mission critical systems without getting reported.
> (This is not strictly true since we have dropped the ball on many bugs reported
> over the years.) There is absolutely value in fixing it, and we should, but it
> should reflect on our prioritization.  Sometimes an obscure LLM-found 30 year
> old bug warrants a stop-the-world response and sometimes it can be handled with
> less urgency leaving room for the features users look forward to.
I wonder if using a bug tracker couldn't make this communication of 
expectations more clear. So both users and LLMs can know that we saw the 
bug report but do not plan to fix it any time soon, e.g. by closing it 
with a special status/tag saying that this is an obscure bug we do not 
believe real users will hit.
-- 
Andreas Karlsson
Percona
On Thu, Dec 10, 2026 at 12:36 PM Andreas Karlsson <andreas(at)proxel(dot)se> wrote:
> I wonder if using a bug tracker couldn't make this communication of
> expectations more clear.
>
Why not using github issues and pull requests?
When I started to interact with the list I thought it was merely to keep an
entry barrier high enough to filter the uncommitted contributors, but I
never discovered the real answer.
---
Alexandre Felipe
On 12/10/26 2:04 PM, Alexandre Felipe wrote:
> On Thu, Dec 10, 2026 at 12:36 PM Andreas Karlsson <andreas(at)proxel(dot)se 
> <mailto:andreas(at)proxel(dot)se>> wrote:
> 
>     I wonder if using a bug tracker couldn't make this communication of
>     expectations more clear.
> 
> 
> Why not using github issues and pull requests?
> When I started to interact with the list I thought it was merely to keep 
> an entry barrier high enough to filter the uncommitted contributors, but 
> I never discovered the real answer.
My personal opinion: The Github UI is pretty horrible for long 
discussions of complex topics plus we would then be at the mercy of 
Microsoft's whims and low uptime. So while we would gain some things we 
would lose a lot.
But my comment above was not about which particular technology to pick 
but about the general idea of using any bug tracker, preferably one 
better than Github.
--
Andreas Karlsson
Percona
On Thu, Dec 10, 2026 at 5:35 AM Álvaro Herrera <alvherre(at)kurilemu(dot)de> wrote:
> Yeah, I agree 100% with this.  And I want to point out that a bug
> reporter that finds a ton of bugs using an LLM and then throwing the
> report at us without any further consideration is not doing anything
> very valuable.  I think we should, at the very least, ask those people
> to include a well-considered patch together with their report, or else
> just don't report anything at all.  (Some reporters do this already.)
>
> I mean, it's one thing if a user runs into a problem and they want it
> fixed.  That's on us, 100%.  But if it's somebody running LLMs all day
> to find cases that no actual user really cares all that much about, then
> the effort we require from them should go way up.
Well, I have a couple of thoughts about this. One is that the question
of how valuable reports are is a separate question from where to put
them. If the reports are not valuable, then relegating them to a bug
tracker, as I proposed in the nearby thread, becomes even more
appealing relative to having them on the list. But the other is that I
think there is intellectual distance between whether a bug was found
in production and whether it is important to fix. The clearest example
of this is a security issue: once somebody demonstrates that you can
root the server, the fact that nobody found that exposure pre-LLM is
cold comfort. But to some extent this also applies to regular bugs. I
don't really like leaving a bug that crashes the server or makes
queries return wrong answers or that could hypothetically destroy data
go unfixed just because nobody's managed to find it by hand. Is that
just me? Maybe.
But overall I feel that a lot of people are finding working on
PostgreSQL much less pleasant now than they were finding it a year
ago. I'm happy to see us choose whichever strategies we believe will
help us reverse that trend. I was sort of hoping that automatically
cranking out fixes for simple bugs would be one of the strategies we
could employ, but the results from this experiment are not impressive:
in just eight test cases, one thing that probably isn't a bug got
accepted as being one, one patch appears to contain a clear
brown-paper-bag error, and some of the others seem to have subtler
errors. I need to go back over all the comments here and think them
through more carefully, but it's already clear to me that the results
here are significantly worse than what I was hoping and expecting.
But I don't think that means we should just do nothing. We don't have
agreement at this point on what the problems are, let alone the
solutions. But I anticipate that if we don't do anything differently,
life as a PostgreSQL hacker is going to go on sucking. There's a
certain number of people who are saying things some version of "well
if we just do a one-time catchup on all of the old bugs, then
everything will be fine." I just don't buy it. At our current rate of
progress, that one-time cleanup isn't going to be completed before I
retire, and I bet we're going to start losing contributors and
committers a lot faster than that.
On Thu, Dec 10, 2026, at 17:28, Robert Haas wrote:
> ... I don't really like leaving a bug that crashes the server or makes
> queries return wrong answers or that could hypothetically destroy data
> go unfixed just because nobody's managed to find it by hand. Is that
> just me? Maybe.
No, I feel the same way.  If we can show that a bug can destroy data,
I think we should fix it however we found it.
I think we should put "Reported in production" in the ORDER BY clause
and leave it out of the WHERE clause.
Suppose two bugs are equally severe.  We know a user has hit one in
production, and we have no such report for the other.  All else being
equal, we I think should prioritize the first one.
On 2026-Dec-10, Joel Jacobson wrote:
> On Thu, Dec 10, 2026, at 17:28, Robert Haas wrote:
> > ... I don't really like leaving a bug that crashes the server or makes
> > queries return wrong answers or that could hypothetically destroy data
> > go unfixed just because nobody's managed to find it by hand. Is that
> > just me? Maybe.
> 
> No, I feel the same way.  If we can show that a bug can destroy data,
> I think we should fix it however we found it.
Note I did not say we shouldn't fix these bugs.
-- 
Álvaro Herrera               48°01'N 7°57'E  —  https://www.EnterpriseDB.com/
"The problem with the future is that it keeps turning into the present"
(Hobbes)
On Thu, Dec 10, 2026, at 17:56, Álvaro Herrera wrote:
> On 2026-Dec-10, Joel Jacobson wrote:
>
>> On Thu, Dec 10, 2026, at 17:28, Robert Haas wrote:
>> > ... I don't really like leaving a bug that crashes the server or makes
>> > queries return wrong answers or that could hypothetically destroy data
>> > go unfixed just because nobody's managed to find it by hand. Is that
>> > just me? Maybe.
>> 
>> No, I feel the same way.  If we can show that a bug can destroy data,
>> I think we should fix it however we found it.
>
> Note I did not say we shouldn't fix these bugs.
Yes, I know.  I wasn't sure what Robert was referring to, if
anything, or whether he was just making a statement that wasn't
meant as a reply to something you said.
On Thu, Dec 10, 2026 at 11:56 AM Álvaro Herrera <alvherre(at)kurilemu(dot)de> wrote:
> Note I did not say we shouldn't fix these bugs.
I didn't mean to accuse you of anything, or anybody really. I'm just
caveating the usefulness of a "reported in production" classification.
I do think it has some utility, but not tons and tons.
On Thu, Dec 10, 2026 at 10:37 AM Robert Haas <robertmhaas(at)gmail(dot)com> wrote:
>
> On Thu, Dec 10, 2026 at 11:56 AM Álvaro Herrera <alvherre(at)kurilemu(dot)de> wrote:
> > Note I did not say we shouldn't fix these bugs.
>
> I didn't mean to accuse you of anything, or anybody really. I'm just
> caveating the usefulness of a "reported in production" classification.
> I do think it has some utility, but not tons and tons.
>
> --
> Robert Haas
> Databricks
>
>
I've been following this discussion with great interest. While I
agree that we should not commit code we don't understand, I also
share the concern that our current development and review process
may not be sustainable given the rate at which LLMs are finding
bugs.
I wonder if we are overlooking another opportunity: using AI to
accelerate human understanding, rather than just code generation
and verification.
When we write code ourselves, we naturally accumulate knowledge
about the existing architecture, historical context, design
decisions, and their trade-offs. With AI-generated code, we risk
skipping much of that learning process. But I don't think this
has to be an inherent limitation of AI-assisted development.
Alongside generating a patch, we could use LLMs to produce:
Historical analysis of the existing implementation, including
relevant commits and previous mailing list discussions.
Alternative designs and their trade-offs, including approaches
taken by other database systems.
The assumptions and invariants that the implementation relies on.
Explanations of important implementation decisions, potential
failure scenarios, and evidence supporting correctness.
These explanations should be grounded in source code, historical
references, and reproducible experiments, and should themselves
be subject to verification.
I'm not suggesting that we flood the mailing list with lengthy
AI-generated documents. Rather, such material could help authors
develop a deeper understanding of their own patches before
submission, and help reviewers avoid reconstructing the same
engineering context from scratch.
For a project with decades of accumulated engineering knowledge
like PostgreSQL, this could also help make that knowledge more
accessible to new contributors and reduce our dependence on
the expertise of a relatively small number of developers.
Rather than lowering the bar for what humans must understand
before committing a patch, perhaps we should explore how AI
can help humans reach that bar faster, or even raise it.
Regards,
Haibo
On 2026-Dec-10, Haibo Yan wrote:
> For a project with decades of accumulated engineering knowledge
> like PostgreSQL, this could also help make that knowledge more
> accessible to new contributors and reduce our dependence on
> the expertise of a relatively small number of developers.
> 
> Rather than lowering the bar for what humans must understand
> before committing a patch, perhaps we should explore how AI
> can help humans reach that bar faster, or even raise it.
Yeah, this sounds good to me, except I don't think we need to raise the
bar, as it's already quite high.  Until now, becoming a Postgres code
contributor has been a slow endeavor; with an LLM assistant it can be
much quicker.  Of course, said contributor needs to take that personal
journey seriously, which is slower than just sending whatever patches
and review text the LLMs produce.
-- 
Álvaro Herrera         PostgreSQL Developer  —  https://www.EnterpriseDB.com/
"We’ve narrowed the problem down to the customer’s pants being in a situation
of vigorous combustion" (Robert Haas, Postgres expert extraordinaire)
The discussion so far has managed to avoid few non-technical elephants
in the room:
* LLMs have a large tail of ethical and environmental issues attached to
them. An individual can probably ignore that, a community can't. If
we're going to endorse LLM use in some form, we ought to be honest and
acknowledge that whatever value is extracted from them, it somehow
outweights the issues.
* Extensive use of LLM for patch generation can undermine trust in the
project.
I believe those points are important to take into account when thinking about
the subject.
On Fri, Dec 11, 2026 at 6:11 AM Dmitry Dolgov <9erthalion6(at)gmail(dot)com> wrote:
> * LLMs have a large tail of ethical and environmental issues attached to
>   them. An individual can probably ignore that, a community can't. If
>   we're going to endorse LLM use in some form, we ought to be honest and
>   acknowledge that whatever value is extracted from them, it somehow
>   outweights the issues.
>
> * Extensive use of LLM for patch generation can undermine trust in the
>   project.
This community has successfully ignored ethical issues that I care
about a great deal for years. I have zero interest in igniting a
bigger flamewar here, so I'm not going to be more specific. But I will
be upset if we decide that LLMs are the one thing where we're going to
take a strong moral and ethical position.
Also, what would even be the point of some kind of project stance
against LLMs? I think it's obvious that the overwhelming flow of
traffic on this mailing list is entirely due to LLMs, and that the
overwhelming majority of contributors are using LLM heavily, including
most of the committers. Taking a strong stance that people should not
do what practically everybody is already doing doesn't make any sense.
We can reasonably ask people not to do certain kinds of things with
LLMs, but even there, I think it is pretty important that we not adopt
policies that are self-defeating. Right now, we're living in a world
where we don't want bots to email the list (which is reasonable) but
where huge numbers of people attempting to contribute are frustrated
because nobody is replying to their emails (which is also reasonable).
When I review patches, I regularly find that the patch thread has been
sitting there for weeks or months, and the person attempting to
progress that patch has therefore been blocked for all of that time.
If that's because the thread needs design inputs from a senior hacker,
fair play; we only have so many of those, and there are only so many
hours in the day. But a lot of those patches are just *broken* in ways
that an LLM can easily find and point out, and it seems stupid to me
to say that the person who wrote the patch should just sit there and
wait, possibly for a very long time, for a human to point out to them
what a tool could have told them automatically, especially because
there is a very high chance that the human will find the problem by
running that exact same tool. This whole workflow doesn't avoid any
LLM use whatsoever; it just takes up a lot more of everyone's time.
I am not endorsing the use of LLMs, and I'm not asking the PostgreSQL
community or any individual within it to endorse the use of LLMs. I
don't think the community *should* do anything like that; lots of
people, including me, have concerns about them, and endorsing them
would be dismissing those concerns and essentially engaging in
politics in a way that the community has traditionally chosen not to
do. But I do think we need to face reality: LLMs are here, they're not
(probably) going away, and all of the LLM-findable bugs in our code
are going to get found. The only thing we get to decide is whether
we're going to try to find them early and fix them before commit, or
at least before release, or whether we're going to let bug hunters,
security researchers, and AI companies continue mail us gigantic
reports with hundreds of defects in software we've already shipped. I
don't think the latter choice is one that will strengthen the
PostgreSQL community.
Hi Robert,
On Fri, Dec 11, 2026 Robert Haas <robertmhaas(at)gmail(dot)com> wrote:
> But I do think we need to face reality: LLMs are here, they're not
> (probably) going away, and all of the LLM-findable bugs in our code
> are going to get found.
I think of an LLM as a planner. We declare what we want in SQL, and
the planner decides how to execute it. Handing work to an LLM is
similar: a person says what they want, and the LLM decides how to do
it. Like SQL before it, coding itself now seems to be moving into an
era where we describe the what rather than the how.
Most developers building a small web front end rarely look at EXPLAIN.
The planner usually produces a reasonable plan, and LLMs have likewise
become quite accurate. Even when a less-than-ideal result makes things
somewhat slower, productivity is the virtue in that area. For them,
LLM-written code is one more plan they rarely need to inspect.
We are different, though. We are the people who build PostgreSQL's
planner and executor, and we have to solve the performance and
concurrency problems that they leave to the database. We are the ones
who have to check every node of the plan with EXPLAIN ANALYZE. Because
we must secure the highest level of correctness and the best possible
performance, we should accept what LLMs produce with care. In this
specialized area, there is still a role left for us.
When I was stuck on a project, the dozens of bug reports that AI found
for me became an important starting point for moving forward. Those
reports pointed to the areas where I lacked knowledge.
The point is not to treat AI as a person but how we handle mistakes.
Just as we correct a colleague's mistakes without blaming them, people
can simply correct the AI's mistakes, and the AI can be used to
correct people's mistakes.
When I use AI to fix defects in code, I don't fix them myself even
when I easily could. Instead, I patiently explain the reasoning, the
way one would guide a junior developer, and let the AI change the code
only once I judge that it has understood well enough. If I fix it
myself, the AI is left without the reason, and in later work it may
repeat the same mistake or undo my fix. Conversely, when the AI keeps
pushing back, it has often turned out that the mistake was mine, so I
ask it to explain its reasons. Doing it this way keeps the AI's mental
model aligned with mine and keeps the loop of correcting each other
from breaking.
Since an AI forgets what it understood once a session ends, I keep the
results of the work in documents to hand them over between sessions.
This memory lives in a separate directory for each CommitFest entry
and each bug. I record the progress of ongoing work in a history
document as it happens, and periodically summarize it into a document
that keeps only the current state and the next steps. A new session
starts by reading these documents, and of course the mails from
reviewers on the patch's thread are passed along as well. I think of
the history as a person's short-term memory and the periodic summary
as their long-term memory.
I also use AI for quality checks. I give it the list of commits that
were changed and ask, through a workflow that calls many LLMs in
parallel, for verification of the code, tests, comments, and
documentation. The workflow consists of a red team that tries to find
as many defects as possible even at the cost of false positives, a
defense team that tries to refute those findings, and final judges who
weigh both sides and rule on each one. I then review even the minority
reports, the dissenting opinions that lost in the ruling, myself.
For reasoning about the safety of the code, I have it use a top-tier
model. In a codebase as large as PostgreSQL, I additionally ask it to
reason about and verify safety at the call sites, and to propose
additional tests based on that. It also checks the behavior by
combining thousands or tens of thousands of queries, and where needed
compares the results against other DBMSs running in Docker.
Of all my AI-assisted development, this step is where the most tokens
go. In my past experience, this kind of review took weeks and needed a
quality team and a development team of many people; now I can get it
back within an hour.
Even so, there is one rule I keep. In an area I don't know well, it is
fine to start with human-in-the-loop, where the AI leads and I check
its work. But before I submit a patch, I have to raise my
understanding until it becomes AI-in-the-loop, where I lead and the AI
assists. Reviewers are dealing with me, not with the AI. I submit only
when I can explain, without the AI, why each change is needed and how
it affects its call sites. Correcting the AI through explanation and
carrying memory over in documents are, in the end, ways of raising my
own understanding to that level.
Even if this mail does not reduce the committers' review burden, I
hope it helps raise the quality of the patches being submitted.
On Fri, Dec 11, 2026 Robert Haas <robertmhaas(at)gmail(dot)com> wrote:
> The only thing we get to decide is whether we're going to try to find
> them early and fix them before commit, or at least before release,
And Alvaro, upthread:
> But if it's somebody running LLMs all day to find cases that no actual
> user really cares all that much about, then the effort we require from
> them should go way up.
I'm one of those people, so let me be open about it and offer
something concrete.
I'm a fairly new contributor; my first patch was committed in
September. I use LLMs every day, but I don't just send what a model
writes. Most of my time goes into the machinery around the model: it
works in a sandbox, every number it reports is measured by code and
not written by the model, and nothing reaches this list until it has
been re-run outside that loop and I have read it.
One piece of that machinery is pg_claim_gate. I spent the last five
weeks on it, and it is now public under the PostgreSQL License:
https://github.com/Manuelreyesbravo/pg_claim_gate
The idea is that whoever sends a report or a patch also sends a claim
the tool can check, so the reader sees what PostgreSQL actually does
before spending time on it. The claim says what the report says (the
SQL that shows it, the expected result, the commits it names), and
the tool runs it on real builds of those commits, in a sandbox,
several times each. The answer is a verdict: whether it reproduces,
whether the named fix removes it, where the behaviour flips, and
whether a patch fixes it without breaking the regression tests its
files select.
Measured against committed fixes, with the committer's own test as
the oracle, and sealed in the repository:
- Finding the fix commit: 198 decided bisects on two disjoint sets
(88 and 110), no wrong commit.
- A two-point check on 141 fixes nobody had looked at: precision
124/125.
- Finding where a bug starts is the weak part. On 18 new fixes,
chosen before any run, it answered 11: none named a wrong commit,
only 2 named the commit the fix cites, and the other 9 are
"present since X, possibly older" bounds.
It is not meant to replace anything proposed here. It could sit next
to Zsolt's reproducers in hackorum, the CF, or the bug tracker Robert
proposed, as a check that runs before a human spends time. The README
and the "Not stated" sections of the result tables say what it does
not cover.
I'd welcome any feedback. And if someone wants to try it on a report
they are looking at, I'm happy to write the claim for it.
Regards,
Manu
On 8 Dec 2026, Zsolt Parragi wrote:
> I plan to simply publish my LLM-review automation and its
> results, so people can look at it directly.
I'd be curious to see which parts of your setup have worked for you.
These workflows seem pretty personal. I've seen people borrow ideas
from each other, but rarely seen anyone adopt someone else's whole
setup. One example authors can try on their own patches before posting
is Nikolay Samokhvalov's pgroast [0]. Its --self mode looks for
objections to the proposed design.
As a patch author, what I value most in a review is learning something
I can use on the next patch.
Ethan Tran got me into the habit of checking which plans my tests
actually use [1]. Robert helped me understand why a query cancel has
to wait while a backend holds an LWLock [2]. From Melanie's VACUUM
test I learned how to make a test reliably reach the case where the
invariant matters [3]. All these were in reviews.
That chance to learn from each other is what I value in an AI-assisted
review too. If you tell me what you checked and why you expected a
different result, I can follow your reasoning and tell you where my
understanding differs.
Thanks!
Best regards, Andrey Borodin.
[0] https://github.com/NikolayS/pgroast#run
[1] https://postgr.es/m/6BA807D4-3E33-4975-A90F-E56EFB01BFEA@quwin.dev
[2] https://postgr.es/m/CA+TgmoarL2nTionJxAgJcuOWm3S9d0hBMHmQ78-6HoO1JgphHQ@mail.gmail.com
[3] https://postgr.es/m/CAAKRu_ZLPxDGTPWc4cq2=BJczUMP1w5jEJ6oX24vSy124AtbZw@mail.gmail.com
On Sat, 12 Dec 2026, Andrey Borodin <amborodin(at)acm(dot)org> wrote:
> I'd be curious to see which parts of your setup have worked for you.
> These workflows seem pretty personal. I've seen people borrow ideas
> from each other, but rarely seen anyone adopt someone else's whole
> setup.
I didn't only publish my setup, I also published its results as it is
reviewing all patches sent to hackers/bugs[1]. We found this useful
internally as it reviews all projects we are working on, and since we
were already using it for patch reviews, it was only one additional
step to make it completely public. While I didn't know about it until
recently, it is quite similar to sahiko.dev[2] used by the linux
kernel, and both projects started around the same time, so it's also
not a unique idea.
[1]: https://postgr.es/m/CAN4CZFP0VZ%3D4qkTkySegEqwNKrRmtQGWGhU%2B1-8KejuM_LN6OA%40mail.gmail.com
[2]: https://github.com/sashiko-dev/sashiko
On 12 Dec 2026, Zsolt Parragi wrote:
> We found this useful internally as it reviews all projects we are
> working on
I should have asked a clearer question. Which parts have people come
back to use on their next patch? Yura's reply [0] is just the kind of
feedback I had in mind. He spent two days working through the findings
on his patch. I'd also be curious whether a reviewer has picked up a
question from the tool and followed it somewhere interesting.
An author may just want a problem solved. As a reviewer, though, I
think I owe the author enough work to understand the patch and explain
any objection I pass on. Even with unlimited committer time, plenty of
patches would never go in. If either of us learns something we can use
next time, that review still did something for the project.
My impression is that we already have more AI tools than people asking
for them. If a patch and its review are both generated and nobody
learns anything from either, I share Dmitry's concern about the energy
cost. One such run is cheap. Doing it for every patch adds up.
[0] https://postgr.es/m/3177f577-de35-4055-8bad-abe732eec39d@postgrespro.ru
On Sun, 13 Dec 2026, Andrey Borodin <amborodin(at)acm(dot)org> wrote:
> I'd also be curious whether a reviewer has picked up a
> question from the tool and followed it somewhere interesting.
> ...
> As a reviewer, though, I
> think I owe the author enough work to understand the patch and explain
>any objection I pass on.
I completely agree, and that's how I used the tool myself so far. And
that usually requires reading the more detailed parts of it, not only
quickly reading the bug descriptions, and thinking things through. As
for the general public use, I can only hope that people will do it
responsibly, but it's only been a few days, we have to see how it
goes.
Right now, we have many people copy-pasting clearly claude written
reviews to the list (and usually with less detailed prompts,
autoreviewer quite often finds things when they say something looks
good). I don't think we can do worse than that.
Ideally everybody would do this before sending the patch, and the
overall quality of initial patches would increase, but we are not
there yet. I also plan to create some content (either blog posts or
videos) explaining people how they could replicate most of it locally,
for their own patches, but that still requires having multiple AI
subscriptions (or it will result in less detailed results).
> If a patch and its review are both generated and nobody
> learns anything from either, I share Dmitry's concern about the energy
> cost. One such run is cheap. Doing it for every patch adds up.
The initial reaason why I started to run this for all patch
submissions, and not only for some I selected manually was to help me
figure out what to review: if something looked interesting, but the
LLMs reported many issues, that by itself is a good signal that
somebody should take a look at that patch.
The other reason why I think this could be useful is because people
should focus more on the higher level review, the understanding part,
and my hope is that this will help them in that, both by providing
some pointers (specific things that are likely wrong), and by taking
off some of the workload from humans, so they can spend more time
focusing on the design.
On Sun, Dec 13, 2026 at 8:54 AM Zsolt Parragi <zsolt(dot)parragi(at)percona(dot)com> wrote:
> Right now, we have many people copy-pasting clearly claude written
> reviews to the list (and usually with less detailed prompts,
> autoreviewer quite often finds things when they say something looks
> good). I don't think we can do worse than that.
>
> Ideally everybody would do this before sending the patch, and the
> overall quality of initial patches would increase, but we are not
> there yet.
+1.
> I also plan to create some content (either blog posts or
> videos) explaining people how they could replicate most of it locally,
> for their own patches, but that still requires having multiple AI
> subscriptions (or it will result in less detailed results).
Could be interesting, but I wouldn't want to replicate what you have
right now. It needs some serious work on making the results palatable
for humans to read. Having correct findings is important, but nobody
wants to read more stuff like this:
On the patched build, 10 pg_switch_wal() switches under synchronous
replication write 160 MB on the standby in steady state (wal_recycle =
on: write_bytes = 160.00 MB master vs 160.00 MB patched, wall time
0.329s vs 0.334s over Unix socket), and even with wal_recycle = off,
segments preallocated by PreallocXlogFiles() still get recvFileIsNew =
false and write 16 MB locally, while the primary still writes 16 MB in
CopyXLogRecordToWAL(). Meanwhile, zlib -1 compresses a 16 MB switched
segment to 79 KB (~200x) and also helps all non-switch WAL traffic
without WAL-format sniffing. Is a permanent switch-specific protocol
message ('z') and unconditional client option (SKIP_WAL_PADDING)
(visible in pg_stat_activity.query with no opt-out) the right layer,
rather than general physical replication stream compression reusing
src/common/compression.c?
The question that it seems to be asking there is "is this really the
right design?" which is a fair question, and I wouldn't mind knowing
what some LLM thinks, but I read that paragraph and I still don't. The
worst thing about this paragraph to me is that if you just typed "look
at HEAD and opine on whether the design is correct, and what
alternatives we should consider," I think you would get a far more
comprehensible answer than this. So to my eyes this has managed to
*reduce* the readability of LLM output vs. the baseline, which is
*most definitely* not what we need in life.
> On Dec 14, 2026, at 09:18, Robert Haas <robertmhaas(at)gmail(dot)com> wrote:
> 
> On Sun, Dec 13, 2026 at 8:54 AM Zsolt Parragi <zsolt(dot)parragi(at)percona(dot)com> wrote:
>> Right now, we have many people copy-pasting clearly claude written
>> reviews to the list (and usually with less detailed prompts,
>> autoreviewer quite often finds things when they say something looks
>> good). I don't think we can do worse than that.
>> 
>> Ideally everybody would do this before sending the patch, and the
>> overall quality of initial patches would increase, but we are not
>> there yet.
> 
> +1.
> 
>> I also plan to create some content (either blog posts or
>> videos) explaining people how they could replicate most of it locally,
>> for their own patches, but that still requires having multiple AI
>> subscriptions (or it will result in less detailed results).
> 
> Could be interesting, but I wouldn't want to replicate what you have
> right now. It needs some serious work on making the results palatable
> for humans to read. Having correct findings is important, but nobody
> wants to read more stuff like this:
> 
> On the patched build, 10 pg_switch_wal() switches under synchronous
> replication write 160 MB on the standby in steady state (wal_recycle =
> on: write_bytes = 160.00 MB master vs 160.00 MB patched, wall time
> 0.329s vs 0.334s over Unix socket), and even with wal_recycle = off,
> segments preallocated by PreallocXlogFiles() still get recvFileIsNew =
> false and write 16 MB locally, while the primary still writes 16 MB in
> CopyXLogRecordToWAL(). Meanwhile, zlib -1 compresses a 16 MB switched
> segment to 79 KB (~200x) and also helps all non-switch WAL traffic
> without WAL-format sniffing. Is a permanent switch-specific protocol
> message ('z') and unconditional client option (SKIP_WAL_PADDING)
> (visible in pg_stat_activity.query with no opt-out) the right layer,
> rather than general physical replication stream compression reusing
> src/common/compression.c?
> 
> The question that it seems to be asking there is "is this really the
> right design?" which is a fair question, and I wouldn't mind knowing
> what some LLM thinks, but I read that paragraph and I still don't. The
> worst thing about this paragraph to me is that if you just typed "look
> at HEAD and opine on whether the design is correct, and what
> alternatives we should consider," I think you would get a far more
> comprehensible answer than this. So to my eyes this has managed to
> *reduce* the readability of LLM output vs. the baseline, which is
> *most definitely* not what we need in life.
> 
> -- 
> Robert Haas
> Databricks
> 
My 2 cents.
From my observation, most bugs fall into two categories: 1) straightforward bugs with straightforward fixes; 2) complicated bugs, such as deadlocks, race conditions, and so on.
I think 2) particularly makes the gap between machine speed and human speed bigger. I posted a patch [1] in Jan. 2026 that fixes a deadlock issue caused by attaching partitions. I found the deadlock while digging into another issue and reading previous discussions. A related deadlock was reported several years ago. The patch didn’t get much attention, but later people reported more similar deadlocks in the thread. I looked at a few, and each required quite some effort to understand. As more cases were discovered, I started thinking that there might be a more fundamental problem, and fixing those deadlocks one by one might not be a good approach. Given that those deadlocks have existed for years, seem to rarely happen in production, and can usually be resolved by retrying, I ended up deciding to hold off on the patch.
I think this is an example of how finding more bugs can be much easier than understanding and properly fixing them. For those who actively look for bugs, especially with LLMs, I think they should spend enough time understanding and evaluating the problem before bringing it to the community. If they also propose a fix, they should spend enough time ensuring the quality of the fix. Of course, I don’t expect ordinary users who encounter bugs to do all this.
These days, I have been thinking about a “patch value evaluation tool”. This tool should ask a list of questions, either yes/no questions or multiple-choice questions, to help hackers evaluate whether a bug/patch is worth submitting, how urgent or critical the bug is, how ready the patch is for review, and how much effort reviewers and committers are expected to spend on it. For example, was the bug found by ordinary users or by LLM? Does it require a very unusual combination of conditions to happen? What are the consequences? Can the problem be resolved by a retry? Does the reporter understand the root cause?
Compared to Joel’s proposal, my main point is to encourage reporters and patch authors to do the evaluation themselves before submission. This is still my initial idea, and I don’t have a full list of questions or a way to evaluate the answers yet. This could be an online tool. When someone submits a bug report or patch, they may optionally add a link to the evaluation result. This doesn’t necessarily guarantee the quality of submissions, but hopefully it encourages people to think more carefully before submitting things and helps reviewers and committers choose what to work on first.
IMO, an LLM is also a tool. It’s like Google in its early years. Google helped us find useful information much more quickly, but it also gave us useless or wrong information. We still needed to verify the information before using or sharing it. Now the difference is that LLMs can not only generate content extremely quickly, but also generate content that is beyond the user’s own understanding. We should never post something that we don’t understand ourselves. We should always be fully responsible for the quality of the content we post to the community, whether it is a bug report, a patch, or a review, and regardless of whether we produce it ourselves or with the help of LLMs. I think the amount of content we submit should be limited by our own capacity to understand and verify it, rather than by the speed at which LLMs can generate it. I think the “patch value evaluation tool” is a small step in that direction.
WRT the bug tracker, I strongly agree with that. Actually, our company has received some complaints from users about how difficult it is to figure out whether a bug has been fixed in a certain release. So I think, aside from addressing the current concerns about bugs found by LLMs, a bug tracker as a general tool is a good idea to pursue.
[1] https://www.postgresql.org/message-id/CFACA0EB-7E6F-4FAA-9ACE-1FC2226D7482%40gmail.com
Best regards,
--
Chao Li (Evan)
HighGo Software Co., Ltd.
https://www.highgo.com/
On Mon, 14 Dec 2026, Robert Haas <robertmhaas(at)gmail(dot)com> wrote:
> Could be interesting, but I wouldn't want to replicate what you have
> right now. It needs some serious work on making the results palatable
> for humans to read. Having correct findings is important, but nobody
> wants to read more stuff like this:
That's fair. Part of the problem is that I switched from claude
writing the summaries to agy, part is that some of the summaries could
be also improved with claude, but it was becoming less of an issue
with it.
And I think if you go into the detailed page for that finding, the
rest of the description is quite good, if you ignore the initial
summary:
https://autoreviewer.hackorum.dev/p/postgres/t/t253331/v/6/f/findings/F002.md
I think it clearly asks that: the table at the top adds the entry with
"design question", the finding title also seems good to me for a
design question ("Switch-only wire message commits permanent protocol
surface while leaving steady-state disk writes unchanged; general
stream compression would cover this and more")
And the fix suggestion at the end of the full finding page is also clear:
Discuss on pgsql-hackers with replication committers whether general
physical stream compression (e.g., START_REPLICATION ... (COMPRESSION
...)) is preferred over a switch-only 'z' wire message. If a
switch-specific wire optimization is still wanted, consider offering a
client opt-out and justifying why steady-state recycled standby writes
remain acceptable.
So you do get a good comprehensive answer of why it think it is a
design question, that part that wasn't that successful is the
1-paragraph summary of it.
14.12.2026 11:14, Chao Li пишет:
> 
> 
>> On Dec 14, 2026, at 09:18, Robert Haas <robertmhaas(at)gmail(dot)com> wrote:
>>
>> On Sun, Dec 13, 2026 at 8:54 AM Zsolt Parragi <zsolt(dot)parragi(at)percona(dot)com> wrote:
>>> Right now, we have many people copy-pasting clearly claude written
>>> reviews to the list (and usually with less detailed prompts,
>>> autoreviewer quite often finds things when they say something looks
>>> good). I don't think we can do worse than that.
>>>
>>> Ideally everybody would do this before sending the patch, and the
>>> overall quality of initial patches would increase, but we are not
>>> there yet.
>>
>> +1.
> 
> Compared to Joel’s proposal, my main point is to encourage reporters and patch authors to do the evaluation themselves before submission. This is still my initial idea, and I don’t have a full list of questions or a way to evaluate the answers yet. This could be an online tool. When someone submits a bug report or patch, they may optionally add a link to the evaluation result.
I think of pgsql-drafts list. Imagine workflow:
- when I have patch idea I write to pgsql-drafts first
- patch is checked with autoreview
- several fixing iterations passed (ie new variants sent to pgsql-drafts)
- when I think all serious bugs are fixed and only design issues remains I
write to pgsql-hackers with link to pgsql-drafts thread or directly into
autoreview topic
-- this link is used by autoreview to glue review flow of drafts and
hackers threads
- if human review leads to new fixes, I post to drafts thread first and
repeat fixing cycle, then post good-enough version into hackers thread.
This will solve the problem of many poorly thought-out patch versions in
the pgsql-hackers list.
-- 
regards
Yura Sokolov aka funny-falcon
14.12.2026 11:14, Chao Li пишет:
>
>
>> On Dec 14, 2026, at 09:18, Robert Haas <robertmhaas(at)gmail(dot)com> wrote:
>>
>> On Sun, Dec 13, 2026 at 8:54 AM Zsolt Parragi
<zsolt(dot)parragi(at)percona(dot)com> wrote:
>>> Right now, we have many people copy-pasting clearly claude written
>>> reviews to the list (and usually with less detailed prompts,
>>> autoreviewer quite often finds things when they say something looks
>>> good). I don't think we can do worse than that.
>>>
>>> Ideally everybody would do this before sending the patch, and the
>>> overall quality of initial patches would increase, but we are not
>>> there yet.
>>
>> +1.
>
> Compared to Joel’s proposal, my main point is to encourage reporters and
patch authors to do the evaluation themselves before submission. This is
still my initial idea, and I don’t have a full list of questions or a way
to evaluate the answers yet. This could be an online tool. When someone
submits a bug report or patch, they may optionally add a link to the
evaluation result.
I think of pgsql-drafts list. Imagine workflow:
- when I have patch idea I write to pgsql-drafts first
- patch is checked with autoreview
- several fixing iterations passed (ie new variants sent to pgsql-drafts)
- when I think all serious bugs are fixed and only design issues remains I
write to pgsql-hackers with link to pgsql-drafts thread or directly into
autoreview topic
-- this link is used by autoreview to glue review flow of drafts and
hackers threads
- if human review leads to new fixes, I post to drafts thread first and
repeat fixing cycle, then post good-enough version into hackers thread.
PS. excuse me for duplicate message. First one were "into mailing list only".
-- 
regards
Yura Sokolov aka funny-falcon
On Mon, 14 Dec 2026, Yura Sokolov <y(dot)sokolov(at)postgrespro(dot)ru> wrote:
> - when I think all serious bugs are fixed and only design issues remains I
> write to pgsql-hackers with link to pgsql-drafts thread or directly into
> autoreview topic
This is where I disagree, I think design should come first, bug fixing
after that. The only exception/extension to that if during the bug
fixing phase we discover issues with the design, and have to iterate.
AI review can help with the design by asking questions or pointing out
alternative directions, but that doesn't mean we can skip the human
part.
To me it seems like we ended up in the current situation because of two reasons:
1. committers no longer have the time to properly look at new patch
submissions, especially bigger more complex ones
2. we have many very active relatively new reviewers, but that's
thanks to AI tooling, most review focuses on simple quick reviews with
LLMs instead of proper understanding of the patches. The part where
new reviewers don't go into complex architectural questions is
completely understandable, but earlier the ratio of messages from old
vs new participant were completely different.
> - patch is checked with autoreview
> - several fixing iterations passed (ie new variants sent to pgsql-drafts)
I also don't like this part: I'd like this tool to be a helper for
reviewers, and to authors also, yes, but not as a complete replacement
of a local LLM everyone should be able to use. If it results in the
number of patch submissions doubling on hackers, I'll have to conclude
that the experiment failed, because I don't want to make the current
problems worse, I'd like to improve it. It has other factors of course
too: if the patch submissions increase, but we get less LLM-review
messages written in a clear Claude voice, that might be better. If
more patches gets committed, that's also a clear win. But if we simply
use this to polish patches nobody looks at other than the author and
another LLM-reviewer, then we have to rethink and try a different
approach.
On Mon, Dec 14, 2026 at 5:45 PM Zsolt Parragi <zsolt(dot)parragi(at)percona(dot)com> wrote:
>
> On Mon, 14 Dec 2026, Yura Sokolov <y(dot)sokolov(at)postgrespro(dot)ru> wrote:
> > - when I think all serious bugs are fixed and only design issues remains I
> > write to pgsql-hackers with link to pgsql-drafts thread or directly into
> > autoreview topic
>
> This is where I disagree, I think design should come first, bug fixing
> after that. The only exception/extension to that if during the bug
> fixing phase we discover issues with the design, and have to iterate.
> AI review can help with the design by asking questions or pointing out
> alternative directions, but that doesn't mean we can skip the human
> part.
>
> To me it seems like we ended up in the current situation because of two reasons:
>
> 1. committers no longer have the time to properly look at new patch
> submissions, especially bigger more complex ones
> 2. we have many very active relatively new reviewers, but that's
> thanks to AI tooling, most review focuses on simple quick reviews with
> LLMs instead of proper understanding of the patches. The part where
> new reviewers don't go into complex architectural questions is
> completely understandable, but earlier the ratio of messages from old
> vs new participant were completely different.
I also think skipping design review by committers won't accelerate the
overall dev process much. Ideally, if senior hackers had sufficient
bandwidth, such reviews would filter which patches are worth pursuing
initially. Handing them a more polished patch later in the process may
not save much time for the overall community. This is more relevant
for patches where the direction or key questions aren't crystal clear
at the outset and only become clearer as development progresses. The
bottleneck also seems to exist on the LLMs' side -- they are still not
good at complex dynamic reviews. Theoretically, they could do this
better by experimenting or exploring in a sandbox environment to find
or evaluate the optimal and acceptable solution in a pre-defined long
task. However, they tend to stick to the 'promisingly' wrong direction
for too long or give up on the 'bleakly' right direction too soon even
if token and time constraints are relaxed. This may be due to limited
context or the difficulty of objectively defining and evaluating good
engineering taste and learning that taste without trial and error.
More rarely, do they question, by themselves, whether the patch solves
a real issue at the right time and the right price. Human reviewers
could prompt them with these questions and keep returning to refine
them during exploration. However, the resulting problem is that
steering the direction, making judgments, and evaluating the result
still requires fairly amount of expertise and taste.
-- 
Regards,
Xuneng Zhou
HighGo Software Co., Ltd.
On Mon, Dec 14, 2026 at 3:15 AM Chao Li <li(dot)evan(dot)chao(at)gmail(dot)com> wrote:
> IMO, an LLM is also a tool. It’s like Google in its early years. Google helped us find useful information much more quickly, but it also gave us useless or wrong information. We still needed to verify the information before using or sharing it. Now the difference is that LLMs can not only generate content extremely quickly, but also generate content that is beyond the user’s own understanding. We should never post something that we don’t understand ourselves. We should always be fully responsible for the quality of the content we post to the community, whether it is a bug report, a patch, or a review, and regardless of whether we produce it ourselves or with the help of LLMs. I think the amount of content we submit should be limited by our own capacity to understand and verify it, rather than by the speed at which LLMs can generate it. I think the “patch value evaluation tool” is a small step in that direction.
I definitely agree with the idea that an LLM is just another tool. I
also think the idea of trying to evaluate whether a patch author has
done their homework before posting has some merit. Figuring out how to
make it work in practice may be tricky, though. One of the problems we
have right now is that it's hard to know how to interpret the negative
signal. If you post something and nobody replies, is that because
nobody saw it or because everyone who looked at it thought it was poor
enough not to be worth their time? It can be either, and it's hard to
know. At the same time, I find figuring out what's worth my time these
days to be exceedingly difficult. The crush of problems in need of
solving feels overwhelming.
Hi,
On Mon, Dec 14, 2026 at 02:17:48PM -0500, Robert Haas wrote:
> On Mon, Dec 14, 2026 at 3:15 AM Chao Li <li(dot)evan(dot)chao(at)gmail(dot)com> wrote:
> > IMO, an LLM is also a tool. It’s like Google in its early years. Google helped us find useful information much more quickly, but it also gave us useless or wrong information. We still needed to verify the information before using or sharing it. Now the difference is that LLMs can not only generate content extremely quickly, but also generate content that is beyond the user’s own understanding. We should never post something that we don’t understand ourselves. We should always be fully responsible for the quality of the content we post to the community, whether it is a bug report, a patch, or a review, and regardless of whether we produce it ourselves or with the help of LLMs. I think the amount of content we submit should be limited by our own capacity to understand and verify it, rather than by the speed at which LLMs can generate it. I think the “patch value evaluation tool” is a small step in that direction.
> 
> I definitely agree with the idea that an LLM is just another tool. I
> also think the idea of trying to evaluate whether a patch author has
> done their homework before posting has some merit. Figuring out how to
> make it work in practice may be tricky, though.
Whenever I review a patch, I now start by looking at the findings generated by AI
Annex or AutoReviewer.
That makes me think: what about a dedicated pre submission mailing list (or
github repo, or whatever) watched by those tools? Authors would be expected to
examine the findings before submitting the patch to hackers.
That would keep early revisions and obvious issues off hackers, reducing its
traffic.
The new channel would only provide input to those tools, no discussion would take
place there.
I don't think this would be wasted time, since chances are high that someone would
otherwise report the same findings on hackers, generating more messages and another
revision(s).
Regards,
-- 
Bertrand Drouvot
PostgreSQL Contributors Team
RDS Open Source Databases
Amazon Web Services: https://aws.amazon.com
On 21/12/2026 09:12, Bertrand Drouvot wrote:
>> I definitely agree with the idea that an LLM is just another tool. I
>> also think the idea of trying to evaluate whether a patch author has
>> done their homework before posting has some merit. Figuring out how to
>> make it work in practice may be tricky, though.
> 
> Whenever I review a patch, I now start by looking at the findings generated by AI
> Annex or AutoReviewer.
> 
> That makes me think: what about a dedicated pre submission mailing list (or
> github repo, or whatever) watched by those tools? Authors would be expected to
> examine the findings before submitting the patch to hackers.
Hmm, to write open source, do we need to buy an AI subscription? For me, any
such restriction is a bad idea. At least in planner development, you need a
top-tier subscription to write more or less stable (and meaningful) code with
AI. It is too much for someone who implements cutting-edge research results, or
just for fun, writing code to close a rare bug found in production.
-- 
regards, Andrei Lepikhov,
pgEdge
> On Dec 21, 2026, at 16:12, Bertrand Drouvot <bertranddrouvot(dot)pg(at)gmail(dot)com> wrote:
> 
> Hi,
> 
> On Mon, Dec 14, 2026 at 02:17:48PM -0500, Robert Haas wrote:
>> On Mon, Dec 14, 2026 at 3:15 AM Chao Li <li(dot)evan(dot)chao(at)gmail(dot)com> wrote:
>>> IMO, an LLM is also a tool. It’s like Google in its early years. Google helped us find useful information much more quickly, but it also gave us useless or wrong information. We still needed to verify the information before using or sharing it. Now the difference is that LLMs can not only generate content extremely quickly, but also generate content that is beyond the user’s own understanding. We should never post something that we don’t understand ourselves. We should always be fully responsible for the quality of the content we post to the community, whether it is a bug report, a patch, or a review, and regardless of whether we produce it ourselves or with the help of LLMs. I think the amount of content we submit should be limited by our own capacity to understand and verify it, rather than by the speed at which LLMs can generate it. I think the “patch value evaluation tool” is a small step in that direction.
>> 
>> I definitely agree with the idea that an LLM is just another tool. I
>> also think the idea of trying to evaluate whether a patch author has
>> done their homework before posting has some merit. Figuring out how to
>> make it work in practice may be tricky, though.
> 
> Whenever I review a patch, I now start by looking at the findings generated by AI
> Annex or AutoReviewer.
> 
> That makes me think: what about a dedicated pre submission mailing list (or
> github repo, or whatever) watched by those tools? Authors would be expected to
> examine the findings before submitting the patch to hackers.
> 
> That would keep early revisions and obvious issues off hackers, reducing its
> traffic.
> 
> The new channel would only provide input to those tools, no discussion would take
> place there.
> 
> I don't think this would be wasted time, since chances are high that someone would
> otherwise report the same findings on hackers, generating more messages and another
> revision(s).
> 
> Regards,
> 
> -- 
> Bertrand Drouvot
> PostgreSQL Contributors Team
> RDS Open Source Databases
> Amazon Web Services: https://aws.amazon.com
Feels to me that, going forward, reviewers’ roles might increasingly shift toward confirming AI’s findings. Of course, authors could address all AI findings before posting a patch, in which case reviews might become much more like design discussions.
From a positive perspective, that could make the community more efficient.
From a negative perspective, if the most interesting parts of the work are done by AI, people might gradually lose interest and leave the community. Meanwhile, AI could reduce the opportunities for newcomers to build their reputation through relatively simple patches and reviews. As the remaining work increasingly requires deep expertise, the entry bar might become higher, and fewer newcomers might join the community.
But AI is here already, and it's getting stronger and stronger, so the trend seems unstoppable. I think the question is what direction we want the community to take: whether our primary goal is to leverage AI to make PG better, or whether we also want to preserve a community that values human participation, learning, and personal growth.
On Mon, Dec 21, 2026 at 4:44 PM Andrei Lepikhov <lepihov(at)gmail(dot)com> wrote:
>
> On 21/12/2026 09:12, Bertrand Drouvot wrote:
> >> I definitely agree with the idea that an LLM is just another tool. I
> >> also think the idea of trying to evaluate whether a patch author has
> >> done their homework before posting has some merit. Figuring out how to
> >> make it work in practice may be tricky, though.
> >
> > Whenever I review a patch, I now start by looking at the findings generated by AI
> > Annex or AutoReviewer.
> >
> > That makes me think: what about a dedicated pre submission mailing list (or
> > github repo, or whatever) watched by those tools? Authors would be expected to
> > examine the findings before submitting the patch to hackers.
>
> Hmm, to write open source, do we need to buy an AI subscription? For me, any
> such restriction is a bad idea. At least in planner development, you need a
> top-tier subscription to write more or less stable (and meaningful) code with
> AI. It is too much for someone who implements cutting-edge research results, or
> just for fun, writing code to close a rare bug found in production.
I'm also concerned that this would raise the bar for submitting
patches to the mailing list, especially for beginners, and those who
lack access to a frontier model. Even before AI, the bar to entry was
already very high. While one can say AI has lowered that barrier
greatly to the exent that flooding the mailing list with patches and
bug reports, an AI review could compensate that by requiring more
dedicated efforts. That still seems unfair for contributors without
using AI. Asking them to clean-up everything before a human *might*
look at their work seems unhelpful for growing the community. Even
with AI's help, validating and addressing all the points raised by an
AI review feels awful. I also don't think we should assume that access
to those models via subscription is permanent. API prices for these
frontier models are quite high. Without fierce competition among
providers and their needs to collect free high-quality training data
from conversations, there's no guarantee that the current subscription
will remain available.
--
Regards,
Xuneng Zhou
HighGo Software Co., Ltd.
On Mon, Dec 21, 2026 at 9:12 AM Bertrand Drouvot
<bertranddrouvot(dot)pg(at)gmail(dot)com> wrote:
>
> Hi,
>
> On Mon, Dec 14, 2026 at 02:17:48PM -0500, Robert Haas wrote:
> > On Mon, Dec 14, 2026 at 3:15 AM Chao Li <li(dot)evan(dot)chao(at)gmail(dot)com> wrote:
> > > IMO, an LLM is also a tool. It’s like Google in its early years. Google helped us find useful information much more quickly, but it also gave us useless or wrong information. We still needed to verify the information before using or sharing it. Now the difference is that LLMs can not only generate content extremely quickly, but also generate content that is beyond the user’s own understanding. We should never post something that we don’t understand ourselves. We should always be fully responsible for the quality of the content we post to the community, whether it is a bug report, a patch, or a review, and regardless of whether we produce it ourselves or with the help of LLMs. I think the amount of content we submit should be limited by our own capacity to understand and verify it, rather than by the speed at which LLMs can generate it. I think the “patch value evaluation tool” is a small step in that direction.
> >
> > I definitely agree with the idea that an LLM is just another tool. I
> > also think the idea of trying to evaluate whether a patch author has
> > done their homework before posting has some merit. Figuring out how to
> > make it work in practice may be tricky, though.
>
> Whenever I review a patch, I now start by looking at the findings generated by AI
> Annex or AutoReviewer.
>
> That makes me think: what about a dedicated pre submission mailing list (or
> github repo, or whatever) watched by those tools? Authors would be expected to
> examine the findings before submitting the patch to hackers.
Well, if one is thinking about other new dedicated mailing lists then how about
declaring pgsql-hackers lost cause and:
1. maybe we need dedicated pgsql-hackers-arch / -design (I'm terrible at
naming), but the main purpose of it would be the discussion (by humans
only? mostly no-code, form of advanced steering committee) about design
and certain aspects of upcoming features. Right now the problem I'm having
is that I'm stuck on lack of input/*decisions* on things burried down
in the already existing threads. I cannot act without commmiters, and
commiters are not going to look there, because patch is probably not
prime time ready. I could post to Discord, but that on long term lacks
transparency (mailing list archives are great!). That assumes the -hackers
threads won't get that much attention anyway until they are RfC.
2. ..or maybe start thinking of just splitting the -hackers into some
submodules (like SQL vs -storage/IO) to divide and conquer.
-J.
On Mon, 21 Dec 2026, Andrei Lepikhov <lepihov(at)gmail(dot)com> wrote:
> Hmm, to write open source, do we need to buy an AI subscription? For me, any
> such restriction is a bad idea. At least in planner development, you need a
> top-tier subscription to write more or less stable (and meaningful) code with
> AI. It is too much for someone who implements cutting-edge research results, or
> just for fun, writing code to close a rare bug found in production.
I don't think that was the proposal, and that's not what I am doing
with the autoreviewer: you don't need a subscription for it. You can
of course set it up yourself with your own subscriptions if you want
to, but it's not a requirement. If a patch gets submitted to hackers
(or bugs), my autoreviewer will automatically review it, and since I
don't want to send 30 ai-written emails per days, it publishes it on a
website.
It is easier and less iterative if you also have your own
subscription, but that's not a requirement. (But also, LLMs are
getting better and better and they are a big help for development, so
I am not sure how long will remain practical to ignore them for any
development activity)
On 21/12/2026 12:47, Zsolt Parragi wrote:
> On Mon, 21 Dec 2026, Andrei Lepikhov <lepihov(at)gmail(dot)com> wrote:
>> Hmm, to write open source, do we need to buy an AI subscription? For me, any
>> such restriction is a bad idea. At least in planner development, you need a
>> top-tier subscription to write more or less stable (and meaningful) code with
>> AI. It is too much for someone who implements cutting-edge research results, or
>> just for fun, writing code to close a rare bug found in production.
> 
> I don't think that was the proposal, and that's not what I am doing
> with the autoreviewer: you don't need a subscription for it. You can
> of course set it up yourself with your own subscriptions if you want
> to, but it's not a requirement. If a patch gets submitted to hackers
> (or bugs), my autoreviewer will automatically review it, and since I
> don't want to send 30 ai-written emails per days, it publishes it on a
> website.
PostgreSQL hosts its own git repository on postgresql.org and doesn't use Jira
or any bug-tracking software. Why should the project depend on commercial
companies and their proprietary (maybe pretty nice) models? If you proposed an
open-weight reviewer, I'd agree it makes sense.
My other concern is "not a requirement". Some things tend to become de facto
standards - that's why the commitfest app has so few restrictions. In my
experience, a corporate standard of satisfying an LLM review implicitly forces
people to generate the code.
> 
> It is easier and less iterative if you also have your own
> subscription, but that's not a requirement. (But also, LLMs are
> getting better and better and they are a big help for development, so
> I am not sure how long will remain practical to ignore them for any
> development activity)
Sure, but:
0. Someone can afford a proper subscription, no doubt. But my laptop costs two
to three months of a Claude Max subscription, and I'm not sure it is worth it
just to contribute to an open-source project. Who knows how much it will cost
next month?
1. At the moment, no one has a provably effective method to use LLMs in coding
without making the codebase and people's ability to think worse.
2. Current LLMs have limited context and can't change their own weights. So
there is no chance to load 20+ years of experience, context, and best and worst
practices into them. Yes, there are lots of skills and other docs, but they
don't yet cover the base for engineering intuition.
3. They make mistakes in arbitrary places in the code to save energy and tokens
(cf. point 2). These non-standard mistakes are sometimes worse than human ones.
4. I've had the dubious pleasure of developing a project in a language in which
I can't write even a "hello world" program. Understanding each algorithm inside
it, I see how bad the generated code is. For example, the LLM has never proposed
the next level of abstraction to gather different objects under one roof and
never criticised my decisions on the architectural level.
Hence, an LLM is nice for sketching and writing prototypes. It may find
something that you missed. But that's it. Should we just let it be part of the
personal development process without any limitations and see how it works?
And yes, I have long been thinking about two Postgres versions, a conservative
one and an experimental one, that differ in the number of committers and
restrictions. The main problem has always been how to rebase all the features
committed to the "experimental" version. Maybe AI will make that easier...
On Mon, Dec 21, 2026 at 9:10 PM Andrei Lepikhov <lepihov(at)gmail(dot)com> wrote:
>
> On 21/12/2026 12:47, Zsolt Parragi wrote:
> > On Mon, 21 Dec 2026, Andrei Lepikhov <lepihov(at)gmail(dot)com> wrote:
> >> Hmm, to write open source, do we need to buy an AI subscription? For me, any
> >> such restriction is a bad idea. At least in planner development, you need a
> >> top-tier subscription to write more or less stable (and meaningful) code with
> >> AI. It is too much for someone who implements cutting-edge research results, or
> >> just for fun, writing code to close a rare bug found in production.
> >
> > I don't think that was the proposal, and that's not what I am doing
> > with the autoreviewer: you don't need a subscription for it. You can
> > of course set it up yourself with your own subscriptions if you want
> > to, but it's not a requirement. If a patch gets submitted to hackers
> > (or bugs), my autoreviewer will automatically review it, and since I
> > don't want to send 30 ai-written emails per days, it publishes it on a
> > website.
Really appreciate your work on it!
> PostgreSQL hosts its own git repository on postgresql.org and doesn't use Jira
> or any bug-tracking software. Why should the project depend on commercial
> companies and their proprietary (maybe pretty nice) models? If you proposed an
> open-weight reviewer, I'd agree it makes sense.
I think that changing the model behind is relatively easy if needed,
since the cost of switching between models is always small. But I
don't see a pressing need to do it just because it is proprietary. The
risk I see is relying on the capability of SOTA models via
subscription; its sustainability depends on the budget of paying and
the price of buying. Sashiko also from the Linux world, faces the same
issue -- it's powered by Gemini by default.
> 0. Someone can afford a proper subscription, no doubt. But my laptop costs two
> to three months of a Claude Max subscription, and I'm not sure it is worth it
> just to contribute to an open-source project. Who knows how much it will cost
> next month?
That's a concern. We should not expect every contributor should use
SOTA models all the time. At least, many people like students in less
developed areas cannot afford the monthly subscription even if they
want to.
On Mon, 21 Dec 2026, Andrei Lepikhov <lepihov(at)gmail(dot)com> wrote:
> PostgreSQL hosts its own git repository on postgresql.org and doesn't use Jira
> or any bug-tracking software. Why should the project depend on commercial
> companies and their proprietary (maybe pretty nice) models? If you proposed an
> open-weight reviewer, I'd agree it makes sense.
My proposal (and as far as I know, also Robert's and Jeff's) is to
provide an infrastructure where any contributor can upload and share
their LLM-reviews for others to see (and possibly also LLM-written
proposals), without spamming the list with it (which is already
happening currently). It's up to each person which models they run,
and if they run any or not. So it wouldn't be postgres enforcing a
proprietary LLM.
Open weight models are simply not good enough. My autoreviewer
currently uses opus/neon/astra because those are the most capable
models, running others simply isn't worth it as those rarely find
anything not pointed out by these models (Mythos could be a useful
addition, but I do not have the capacity to run that for all patch
submissions).  And my selection also changes over time. Neon wasn't
there until recently, simply because it wasn't that great. Opus used
to be the most reliable reviewer, now it's the worst of the 3. These
tools have to adapt what's practical at that time.
> or any bug-tracking software
That's, similarly with AI-assistance is also being discussed in
another thread [1].
[1]: https://postgr.es/m/CA%2BTgmoadFyA0pAM-4FzE6tXyj%3Dcp-798ZZSMmTDU92FHgdQkTA%40mail.gmail.com
> In my
> experience, a corporate standard of satisfying an LLM review implicitly forces
> people to generate the code.
I'm not saying that we have to fix all LLM-reports, and I don't think
anybody does. We only have to look at them, be aware of them, and then
decide. Currently they quite often find more mechanical issues than
human reviewrs do.
While I somewhat agree, the situation is quite similar to
engineers/architects and CAD software (which is similarly expensive):
adoption took some time, but today nobody questions if they should
start any real design, outside hobby or university projects on paper.
We also have to look at the rate LLMs are improving: what their
capabilities were 2 year ago, 1 year ago and today.
On Mon, Dec 21, 2026 at 05:47:23AM -0600, Zsolt Parragi wrote:
> I don't think that was the proposal, and that's not what I am doing
> with the autoreviewer: you don't need a subscription for it. You can
> of course set it up yourself with your own subscriptions if you want
> to, but it's not a requirement. If a patch gets submitted to hackers
> (or bugs), my autoreviewer will automatically review it, and since I
> don't want to send 30 ai-written emails per days, it publishes it on a
> website.
Just a note from my side.  I've found your autoreview website rather
useful to refer to.  Not all the pieces finish by being relevant, of
course, but your agents adjust the reviews depending on the posts of
the thread, so there is less filtering to do.  As a whole it's been
useful for me to use as an extra safety belt.
--
Michael
On Mon, Dec 21, 2026 at 08:12:44AM +0000, Bertrand Drouvot wrote:
> That makes me think: what about a dedicated pre submission mailing list (or
> github repo, or whatever) watched by those tools? Authors would be expected to
> examine the findings before submitting the patch to hackers.
I am not sure that a pre-stage review area makes much sense.  At this
stage, I would not be surprised that everybody does some sanity checks
with an agent before posting it to the lists.  And with reviews things
are going to take a few processing loops, at least, so having one
point to look at these reviews for all in public looks like a
sufficient good balance. 
--
Michael
