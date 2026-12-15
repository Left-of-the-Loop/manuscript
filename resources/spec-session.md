# The Spec Session

*The working template, live. Appendix B of the book is this template frozen at printing; this page is the one that keeps moving.*

Take it, run it, and rebuild it for your team. Then [tell me where it fails](https://github.com/Left-of-the-Loop/manuscript/issues) — I don't have years of experience running these, and neither does anyone else. The ritual is younger than the problem it solves.

## The two files

- **[spec.md](/templates/spec.md)** — what a session produces. One session, one spec, versioned in the repo next to the code.
- **[spec-review-request.md](/templates/spec-review-request.md)** — the async adaptation, for teams that are never in a room together. See [Async](#async) below.

Both are plain markdown with the guidance in HTML comments, so you delete the comments as you fill them in. Your browser will download them rather than display them; that is the point, they are meant to land in your repo.

Both are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), apart from the rest of the book. Copy them, adapt them, use them at work; credit the book and go.

## Already have a room?

Then you may not need this. Event storming, example mapping and the three amigos conversation are older forms of the same room, and each has a longer record than this one. The template exists because a team without an established practice needs a shape to start from. If your refinement, or any of those, already builds a genuinely shared picture, you already have what the template is for.

Keep your room and steal the gate: the moment the team says this is decided, before which the agent doesn't run.

The same goes for a team that already runs RFCs or design-doc reviews and keeps decision records. An RFC with required approvals is a review request on a spec, and what the gate adds to it is small:

- a trigger says which decisions have to go through
- each person's reading goes in before anyone has seen where the others landed
- an objection blocks, whoever raises it
- the spec is judged by whether the people who will build on it could explain the decision without the document, where an RFC is approved when the document is good enough

The argument for all of this is in [the Agora](/chapters/agora), and the older forms are listed under [Sources](/further-reading#sources).

## Does this need the template?

Most work never does. The trigger is a list, read out loud when the work is picked up, so the triage is never one person's call:

- Does this decide an identity or data model?
- A public contract?
- Who owns the data?
- A security boundary?
- Does it rest on a need nobody can state in one sentence?

One yes, and it takes the full template.

Where nothing on the list applies, there are two short routes. Something new, where building is the cheapest way to find out what it should have been, is a probe: build it and look. Work inside a direction the team has already set takes a pair: grab one coworker, agree on intent and non-goals on a single scratchpad, and run the agent.

The list will miss some, and the run that surfaces one is the trigger for a session.

## The run sheet

Everything below is the short form. The reasoning behind each rule, and the arguments against it, are in [Appendix B](/chapters/spec-session).

**Cadence and size.** 60 to 90 minutes, hard stop. Overrun means the ticket wasn't ready or is too big, and both are findings, not failures. Three to seven people, the Stakeholder Navigator among them: below three, someone is prompting with witnesses; above seven, split by domain and accept the coverage tension that comes with splitting. One session, one spec. No batch grooming of a backlog.

This is not a weekly ceremony, and it is not for every ticket. A team runs one when a decision crosses the trigger above — most weeks that is two or three sessions, not two or three a day. Three in a day is a ceiling, not a target, and treating it as one wrecks people: sustained group thinking exhausts faster than solo implementation, and a tired room produces a worse spec. The session is the work now, not the meeting before the work.

**Roles.** The lead and the driver rotate per session. The owner doesn't, because that role belongs to the spec.

| Role | Owns |
| --- | --- |
| Session lead | The room that day, not the product forever. Closes discussions, calls the timebox, decides when a concern gets logged instead of discussed further. |
| Owner | The spec. Named beforehand, the owner brought the decision, answers for the spec after the gate, and takes the later questions. Owning it does not outrank an objection. |
| Driver | Types the spec on the shared screen, and types only what the group says. Their confusion is a feature: a sentence the driver can't write down is a sentence the agent can't run with. |
| Everyone else | Thinks out loud. Intent, edge cases, system constraints. |

If you use AI during the session, you use it together: one model, on the shared screen, driven by the driver. Once the session starts it is not a private second opinion, because the moment people validate against their own tab instead of the room, the session is just parallel prompting with attendance. What someone worked out alone beforehand, with a model or without, is input, and it comes in as their two lines.

The Stakeholder Navigator sits in as one of the team. What stays outside is the finished answer: a Navigator who arrives with the solution already agreed upstream turns the session back into a requirements handoff.

**Before the session.** Each person writes two lines alone and brings them: what the work is for, and what would make it wrong. The session opens with them, so the room hears what one person alone holds before it starts to converge.

**The five phases.**

| Phase | Time | What happens |
| --- | --- | --- |
| Intent | 10 min | Opens with the two lines read aloud. Then the owner states the why in plain language, uninterrupted. The group's only job is to find where they disagree with it. No solution talk yet. |
| The walls | 15–20 min | Constraints, non-goals, blast radius. What must not change, which systems this touches, what the agent must not decide on its own. |
| The gaps | 20–30 min | The core. The group asks the questions the agent won't ask. Every answered question becomes a sentence of behavior; every unanswerable one becomes an open decision with an owner. |
| Read-back | 10 min | The driver reads the spec aloud, top to bottom. Then the lead asks each person, by name, and silence isn't an answer. There are three answers, below. |
| The gate | 5 min | The lead reads the four checks aloud. If the gate fails, the ticket goes back and the agent doesn't run. |

**The gate.**

- Intent stated
- Non-goals listed
- Edge cases answered or explicitly deferred
- No sentence a new team member would misread

A check fails when anyone says it does and the driver can write down why. A deferral counts only if this run doesn't depend on the answer. The gate passes when all four hold and no objection stands.

**The three answers.**

| Answer | Means | What happens |
| --- | --- | --- |
| Consent | Neither of the other two. | It gets recorded. |
| Objection | The spec as written will be wrong. | The driver writes the reason down as a sentence about the spec, and the room changes the spec until the person who raised it says it is answered. |
| Concern | Anything less. | It goes into Open Decisions with an owner. |

Whoever raises a point says which of the two it is, objection or concern. Unease nobody can state yet gets written down as what it is — "the run may depend on something about X that we can't state yet." That is an edge case neither answered nor safely deferred, so the gate fails on it the ordinary way.

**What the spec looks like.** The sections mirror the session, which is the whole trick — the document is a recording of the room, not a document the room was held to produce.

```markdown
# Spec: <what this work is>

## Intent
## Constraints and Non-Goals
## Behavior and Edge Cases
## Open Decisions
## Gate
## Consent
```

Open Decisions is the honest section: it tells the agent and the reviewers where judgment was deferred on purpose rather than omitted by accident.

**Between the gate and the run.** The spec is visible before the agent runs, and the Stakeholder Navigator carries it to whoever the outcome touches. The window is one working day, the default is that the agent runs, and a no from outside is a new session, not a veto scribbled in a comment. Nobody outside the session approves the spec, because approval is a handoff wearing a safety vest.

## Other forms

This is one form, and none of them has a record yet. [Async](#async), below, is a second, for teams that can't share a room. A third keeps the owner and drops the meeting unless it is needed: the owner collects each person's two lines separately, decides, publishes the decision with what was found and why, and calls people together only when the lines conflict. It is the cheapest of the three and the easiest to hollow out: input reaches only the owner, and an objection blocks only if the owner lets it.

The form is open. What it has to keep is not:

- a trigger by decision
- each person's input before anyone converges
- a stop before the agent runs
- a named owner
- an objection that can block

## Async

*The fuller async build, as it evolves. The printed treatment is [Appendix D](/chapters/async-spec-planning).*

For distributed teams the session becomes a review request on the spec. The draft opens, comments come in, and the what, the why and the not-building get challenged asynchronously. It merges when the team has converged, meaning no blocking comment is open and the understanding is shared.

The phases map directly:

| In the room | Async |
| --- | --- |
| Before the session | Each named reviewer's two lines reach the owner before the draft is written |
| Intent, walls | The draft, carrying intent, constraints and non-goals before it opens |
| The gaps | The comment thread. Every named reviewer responds, or the spec doesn't merge |
| Consent round | Each reviewer's recorded answer, with objections as blocking comments and concerns as ordinary ones |
| Read-back | The revision note, written by the owner before merging: what changed under challenge, and why |
| The lead's clock | The merge lead, rotating like the room's lead. Their job is to call convergence at the deadline, not to win the thread |
| The timebox | A deadline. Two working days, not two weeks |
| A failed gate | A blocking comment or a missing answer at the deadline fails the spec |

One mechanic can't be replaced. In the room, an idea reaches the document only by passing through someone else's hands, so no framing arrives unfiltered. Async has no filter: the owner holds the pen, their framing is the document, and everyone else reacts to it. The thread compensates only partly, and that is the honest cost of working apart. The mitigation is minimum viable context applied to the proposal itself — rich enough that a reviewer cannot respond meaningfully without actually thinking about it. That is what the "What I am least sure about" section in [spec-review-request.md](/templates/spec-review-request.md) is for.

A spec drafted by an agent and reviewed by an agent merges without anyone having understood it. The review request is the session; if no human thinks in it, it didn't happen.

## What this doesn't solve

The run will surface things the room didn't. That's another session, not an edit, and it's why sessions have to stay cheap enough to rerun.

There is no estimation ritual anywhere. The sizing question moved: it is no longer how long this will take, it's whether this is small enough to spec in one session. A gated spec is sized to stay current: small enough that the room's picture still holds when the output comes back, whether that takes one run of the agent's loop or several. The timebox tests the sizing, because a session that overruns has found a ticket too big. The when comes from flow, counting pieces of work finished on any route rather than guessing.

A room can nod along the way a model does. The consent round forces everyone to answer, but consent can be performed just like silence can. The rotating lead helps, and it doesn't fix it.

## What changed here

The template evolves faster than the draft does. Changes to this page and to the two files are listed here, newest first.

- **2026-12-15** — new section, *Already have a room?*, at the top. The book has said since the Agora was rewritten that a team with event storming, example mapping, the three amigos, or an RFC practice already has most of this and should keep it and take the gate. This page handed over the template without saying so.
- **2026-12-11** — brought up to Appendix B and D as rewritten on 2026-12-10, which changed more than any update before it. The fast path became a trigger: a list of five questions read out loud, with a probe and a pair as the two short routes. The spec has a named owner who does not rotate. The Stakeholder Navigator sits in the session instead of staying out of it. Everyone brings two written lines before the room converges. The read-back has three answers, consent, objection and concern, and the gate has rules for when a check fails. The window between gate and run is one working day. A third form, owner-led without a meeting, is named alongside the room and async, with the five things any form has to keep. In async the owner holds the pen and a merge lead calls convergence. Both template files follow: `spec.md` gains the owner, the two lines and the three answers, and `spec-review-request.md` splits the merge owner into owner and merge lead.
- **2026-09-01** — cadence corrected to match Appendix B, which lowered it: two or three sessions in a *week*, with three in a day named as a ceiling rather than a target. This page had carried the older, harder claim. Sizing also picks up what a gated spec is sized to, one agent run and one review.
- **2026-08-09** — first live version, matching Appendix B and Appendix D as printed in the 2026-08-09 draft.

---

*From [Left of the Loop](/), a book by Simon Schrottner. The book is CC BY-NC-ND 4.0; this template and the two files it links are CC BY 4.0.*
