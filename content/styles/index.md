---
date: 2016-06-01T20:10:45+01:00
title: Styles and Trade-offs
weight: 60
---

<style>
figure.floatleft {
	max-width: 30%;
	width: auto\9*0.3; /* ie8 */
	height: auto;
	float: left;
	margin-top: 6px;
}
figure.floatright {
	max-width: 30%;
	width: auto\9*0.3; /* ie8 */
	height: auto;
	float: right;
	margin-top: 6px;	
}
</style>

There are broadly three styles of trunk-based development as a daily developer activity. Depending on the number of 
developers in the team, the release cadence, and the desired rate of commits (assuming story-sizes that support that), 
you have trade-offs for each of the three:

![](/styles/styles-tradeoffs.png)

Agentic coding uses these three, and may yet produce a fourth: see [with coding agents](#with-coding-agents) below.

## Committing Straight to the Trunk

Suitable for active committer counts between 1 and 100, for the same repository

{{< figure src="/styles/styles-tradeoffs-l.png" class="floatleft" title="left hand side of the diagram above" >}}

Traditionally Trunk-Based Development meant committing straight to the shared trunk of the VCS in question. And doing so after 
a bunch of steps that together with the commit we will call integration.  

This is a really high throughput way of working, 
but it relies on developers being extremely sure their commit is not about the break the build. If they do, then a manual 
or automatic revert gets the trunk back to a good state, and you hope nobody did a git-pull or svn-up to bring that bad 
commit into their workstation. Or you've engineered it so that does not happen - you publish a known-passing latest commit 
number or hash, and make a wrapper for git-pull (svn-up, etc) to go get that instead of HEAD.

A related challenge is how long "the build" takes to execute by the CI service, versus how frequently the trunk is updated 
with commits for all the committers that could. This is important because if the build fails (CI), there could be following
commits that would pass if it were not for the preceding failing commit. To pick that a part could be a challenge if the 
commit rate is high enough. Some build-cops lock the trunk at the first sign of a breakage. Best of all is a bot that 
reverts specific commits that failed the build, but again that is hard science.  If your build is 10 seconds (start to 
finish), and there is one commit every five minutes, then you are in a good position. If your build is five minutes and 
your team's commits arrive every ten seconds, then you're in hell, and should try something else.

See [committing straight to the trunk](/committing-straight-to-the-trunk/) for more info.

## Short-Lived Feature Branches

Suitable for active committer counts between 2 and 1000, for the same repository

{{< figure src="/styles/styles-tradeoffs-c.png" class="floatleft" title="center of the diagram above" >}}

Git and Mercurial delivered truly lightweight branching capability. What that meant was that branches could be very quickly 
created and receive commits that are momentarily divergent from trunk or main (in our case) and then be merged back later
when ready. Then finally, and crucially, the branch that facilitated that short-lived divergence could be deleted quickly
leaving only the the commits added to the effective lined of commits culminating in HEAD for trunk or main.  In that
regard it is identically to the patch review way of working for trunk based development.  That was all just a small 
data point for Git/Mercurial usage, until GitHub launches and had pull-requests as a feature from launch. Built in to that 
was a code review tool. This is a very compelling setup for unsolicited code contributions - making SourceForce and the 
Apache Software Foundation appear ancient, by comparison.

Teams can form around the GitHub pull-request workflow, and still do Trunk-Based Development. What you get (if you've 
attached build automation too), is a trunk or main that's never broken (or 1/1000th as likely to). The trade-off is that 
you have to persuade co-workers to review your commit(s) in a time frame that suits you.  There's a risk that you'd end up 
putting more commits in the pull-request than the straight-to-trunk experts would do. But you don't have to. You could 
stream four separate facilitating commits all the way into the trunk, and later the fifth that would complete/activate the 
feature you were trying to implement as specified by the Agile story/card. Not only is there a risk of more-commits 
than you'd do if you could push directly, there's a risk of taking more time too. If your average story size should be 
one day, a slow-review and slow-build reality for the pull-request way, might push you into multi-day stories/cards, and 
from that be doing the opposite of getting to continuous delivery.

See [short-lived feature branches](/short-lived-feature-branches/) for more info.

## Coupled "Patch Review" System

Suitable for active committer counts between 2 and 40,000, for the same repository

"We do Trunk-Based Development" - Googler Rachel Potvin - @Scale keynote, Sept 2015 (14 mins in):

![](/branch-for-release/atscale.png)

{{< figure src="/styles/styles-tradeoffs-r.png" class="floatright" title="right hand side of the diagram above" >}}

Perhaps before others in the early 2000's, Google hit a ceiling on how many developers could commit to a trunk in a monorepo, 
without tripping each other up. That would be build-breakages mostly, but also commits that wouldn't be up to coding standards
even if the build still passed.  Say Google managed to get 1000 developers and QA automators working in with commits straight 
into the trunk, before deciding that something needed to gate that. What resulted was a patch review system that would
ultimately be called Mondrian and be announced to the world in 2006 at a tech talk in Mountain View.  This was a system that
Google had written to augment Perforce (the VCS they used up to 2012), to provide a place where code could be reviewed per-commit, and
also build-automation results could be collated. 

Today, patch review systems include Gerrit, Rietveld and Phabricator. The latter by Facebook, and the first two with Googler 
involvement.  These are not branches of course, they are held outside source-control in a relational schema. Their reason 
for existence is to marshal pending changes, before they arrive in trunk/main and to guarantee they are good to be 
integrated.

## With coding agents

Coding agents have not, so far, created a new way of getting changes into the trunk. They use the three above. What they
have changed is the cost of the work around integration, and that may yet produce a fourth style.

### Agents reconcile divergence

All three styles have the same costly moment: work that went in a different direction from the trunk has to be
reconciled with it. A short-lived feature branch is rebased onto a trunk that moved on, a patch-set in review goes
stale and is reworked, a bug fix is cherry-picked to a release branch whose code has drifted, or a patch written
against one version of the code is applied to another. For decades humans did that with three-way merge tools, and
those tools work on lines of text. They cannot tell what either side meant, so the human had to. That took
seniority, and a particular mental skill: holding the common ancestor, "theirs", "ours" and the provisional
combination in your head at once, and seeing past the interstitial changes that had landed in between, where they
did not matter. It was a duty many developers avoided, and it was fraught with mistakes. Those mistakes are a large
part of why the industry moved to smaller batch sizes: first the intention to integrate daily, then the reality of
integrating many times a day at higher throughput. Tools that understood the code, such as
[PlasticSCM's semantic merge](/game-changers/#plasticscms-semantic-merge-2013), helped only a little.

Coding agents, frontier models or not, work in a trunk-ish way by default: small changes, integrated often. And they
now reconcile divergent work with a speed and accuracy that no team of humans could match, however skilled the team,
however good its three-way merge tool and training. Given a short plain-English prompt, an agent can read the intent
of both sides, rewrite one change in terms of the other's refactoring, carry a fix across a rename or a moved module,
redo a cherry-pick the tooling refused, and split a tangled change into separate refactoring and functional commits.
It can do that across several branches or patch-sets at once, with or without sub-agents of its own. Merges that
humans would have been horrified to attempt a year or two ago are now routine.

That benefits all three styles: the agent rebasing before a push straight to the trunk, refreshing a stale pull
request, or reworking a patch-set. And it is the foundation of agent-batched delivery (below), which would not be
workable without it.

There is a condition: a **super solid repo**. The agent knows it got a merge right only because a fast, comprehensive
build tells it so (see [the importance of a local build](#the-importance-of-a-local-build) below, and
[fast, green builds](/fast-green-builds/)). Good tests means the same shape as always (see
[tiered tests](/fast-green-builds/#tiered-tests)): plenty of pure unit (or spec) tests, then component and service
tests, and a smaller number close to "full stack". Those cover the functional behaviour that business users and
product owners value, and non-functional (or cross-functional) tests such as performance and security sit alongside
them. Without good tests the agent will produce a merge that compiles, looks plausible and is wrong, and it will do it
quickly.

This is not permission for long-lived branches. Merge cost was only one of the reasons for Trunk-Based Development.
Divergent work still hides integration problems from the rest of the team, delays feedback, and piles up review
that someone has to do. What changes is the cost of the short divergence that all three styles allow, and of the
cherry-picks that [branch for release](/branch-for-release/) relies on. Both fall close to zero.

### Agent-batched delivery

A developer gives a coding agent a larger intention: deliver A, B and C. The agent may work through them in series as a
solo agent. Or it may farm facets of the larger thing out to sub-agents (with or without a skill that tells them how),
each working in its own Git worktree, or, much less often these days, in a separate clone/checkout. Either way there is
divergence on several fronts at once, private to the agent and short-lived: minutes or hours, not days. The agent then
reconciles the facets with each other and with a trunk that has moved on meanwhile, runs the build, and delivers A, B
and C as a batch. The worktrees are deleted afterwards, just as short-lived feature branches are.

That batch should still land as a series of small, separately buildable commits, not one squashed lump, so that humans
can review it and a bad commit can be reverted without taking the others with it. Unfinished facets go in behind
[feature flags](/feature-flags/) or [branch by abstraction](/branch-by-abstraction/), as they would for a human. And the
batch should be sized like a story, not a specification: beware [waterfall in miniature](/deciding-factors/#waterfall).

From the trunk it is the rest of the pipeline, and agents take part there too: Continuous Delivery into QA and UAT
environments, [branch for release](/branch-for-release/) for teams whose release cadence needs it, with the agent doing
the cherry-picks, and Continuous Deployment (the firehose) into production for teams that release every green commit.

Is this a fourth style? Not yet. Each of the three styles is a route into the trunk, and the batch has no route of its
own: the agent pushes straight to the trunk, opens a pull request (or a stack of them), or uploads patch-sets for review.
The worktrees and sub-agents are local and private, like a human developer's local branches and stash, which
Trunk-Based Development always allowed. There are more of them and they move faster, but they are the same kind of thing.

### A fourth style would need a new VCS

Each of the three styles arrived with a tooling change. Committing straight to the trunk was what centralized VCS
offered. Short-lived feature branches became a style when Git made branching cheap and GitHub added pull requests.
Patch review became a style when Google built Mondrian alongside Perforce. A fourth style would need the same: a route
into the trunk designed for many agents writing at once.

There are signs that it is being built. Anthropic have written about redesigning source control for an AI-native
company's commit rate{{< ext url="https://www.anthropic.com/engineering/redesigning-source-control" >}}. Jeff Dean's
startup Discovery Loop (43 people, a $1.2B seed round in December 2026) built its own version control system, among
other infrastructure{{< ext url="https://techcrunch.com/2026/12/02/jeff-deans-new-startup-discovery-loop-raises-whopping-1-2b-seed/" >}},
and Dean credits Russ Cox with it{{< ext url="https://x.com/JeffDean/status/2128319771779473409" >}}. Neither has
published a design, so what follows is a prediction.

The clues are in things already described on this site, and most of them move facets of the work from the developer's
machine to the server:

* **Workspaces on the server, shaped by intention.** Instead of local worktrees or full clones, each agent works in a
  workspace the server holds and keeps rebased on the trunk, holding just what its task needs. Google did the subsetting
  for humans first with [gcheckout](/expanding-contracting-monorepos/#gcheckoutsh) (2004/5), which rewrote a Perforce client-spec
  from the BUILD-file graph of what a developer intended, then with CitC on top of Piper (2012). Uber's GitFarm is close to the
  same idea rebuilt in front of Git, as an API for automated systems{{< ext url="https://www.uber.com/blog/gitfarm-as-a-service/" >}}{{< ext url="https://arxiv.org/abs/2604.11977" >}}.
  An agent knows its intention exactly, so it could expand and contract its workspace as the task does.
* **Builds on the server, before the push.** [Leased pre-push capacity](/fast-green-builds/#leased-pre-push-capacity)
  and remote build execution already run a developer's build elsewhere. Made part of the VCS, the build would be part of
  integration rather than something before it.
* **Reconciliation on the server.** Today a [merge queue](/game-changers/#merge-queues-go-mainstream-2023) rejects a
  change that no longer fits and sends it back. A future one would have an agent reconcile the change and re-verify it,
  in the queue, at a rate of a commit every few seconds.
* **The batch as a first-class unit.** A, B and C carried as one object that is reviewed, verified and reverted
  together, while still being made of small commits. Stacked diffs and
  [Jujutsu's change IDs](/game-changers/#jujutsu-and-metas-sapling-2019-and-2022-onwards) are early steps.

When one of those becomes the usual way into the trunk, agent-batched delivery becomes a fourth style, with its own
place on the diagram above.

## The Importance of a Local build

In all variants of Trunk-Based Development teams run the full build locally (compile, unit tests, a range of integration tests) and see that it pass, **before** declaring 'done' and committing/pushing the work to the eyes of teammates and bots (code review / pull-request), or directly into trunk/main. They do not **at all** use build automation as a crutch in order to determine whether their commit(s) were good or bad. Instead they determine that themselves on their dev workstation or containers/VMs that are dedicated to them, and do so **before** pushing something towards code review and bot scrutiny.  As mentioned above keeping this build fast is very important, and not having a fast build is one of the key drivers to other branching models and repo sharding. Indeed it is one of the key drivers to slower release cadences too. See [Fast, Green Builds](/fast-green-builds/).

## Choosing a style

While it is best to keep developer teams small, sometime there are business pressures to grow a dev team in order to do 
more in parallel. Indeed, with monorepo configurations that could be more dev teams sharing one repo, even if they
have their own release cadences, and separate team organization to other teams.

If Google had (say) 1000 committers doing "straight to the trunk" for a single monorepo back in 2002, should you?  No, not 
since alternates are now possible. If Google had the Mondrian of 2006 back in 2002, they would have moved to that way of working sooner. 

What is the cut off point today?  Superskilled XP era developers who are in charge of dev teams and can train developers in the applicable 
way of working, might say the cut-off is now 100 committers. People who've only ever know the pull-request way of working may 
suggest 10 committers is the cut off point. They may even make a case for 2 committers.  You could well be in a world 
where quorums naturally form within teams, leading to new development directions to be effectively set.  In Google, it was 
employee #1 Craig Silverstein who initially held Google to the monorepo and trunk-based development. And he perhaps did 
that despite quorums forming and group wishes to do something else.

Those cut-offs are for teams writing code without AI coding agents. **With agentic coding**, committers are no longer people: an
enterprise developer running several agents may be several committers at once, and the commit rate of a small team can exceed that
of a large one from a few years ago. The question becomes how many concurrent writers (humans and agents) you have, what
[peak commit frequency](/deciding-factors/#peak-commit-frequency) they generate, and whether your review and build capacity can keep
up with that. Headcount alone no longer answers it. Enterprise governance may also require a named human approver per change,
which keeps a pull request (or patch review) in place regardless of team size.

For **Startups and scale-ups,** if AI-native, commits may run at ten times the throughput of the best established enterprise
team, with far fewer people. It can reach the commit rates that used to be a concern only for Google-scale monorepos while still
small enough to fit around one table. Lacking the governance reasons to keep pull requests, it can choose its style on commit rate,
build speed and review capacity alone. That commit rate was one every 30 seconds for Google in their monorepo, but Anthropic hint at 
[one every three seconds into their monorepo](https://www.anthropic.com/engineering/redesigning-source-control). Perhaps their 
would-be monorepo as they are building something they've not yet open sourced. 

A list of trade-offs are:

* Whether your build technology needs to build 'everything' for every commit. Google's Blaze (Bazel in opensource-land) does not.
* Whether your source-control system has a push/pull bottleneck and whether you've reached that with all the committers in one repo
* The median build duration, versus that commit rate.
* How often your build-automation infra falls behind the commits/pull-requests that need to be compiled/tested.
* Whether your developers can avoid using the automated builds as a crutch
* Whether follow-up commits are a workable way of addressing things that need improvements
* Whether the developers are good at separating refactoring commits from functional commits, and indeed "baby commits" generally.
* Whether your team can handle code-review feedback **after** commit/push to trunk/main or not
* How many coding agents each developer runs concurrently, and so how many committers you really have
* Whether code review is human-led, or AI-led with humans second, and so whether review keeps up with the commit rate
* Whether you have a commit queue (or merge queue) serializing pushes to trunk/main
 
 


