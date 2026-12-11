# Appendix B: The Spec Session, a working template {-}

*A starting shape, frozen at printing. Take it, run it, and rebuild it for your team.*

I don't have years of experience running these. Nobody does, because the ritual is younger than the problem it solves. What follows is a construction from the rituals we know, and what it inherits from is sprint planning. Planning did two jobs: work out how much fits, and work out what the work actually is. The first was sized to how much a team could build. Once an agent does the producing, what fits is what the team can agree on and absorb, and that is counted one piece of work at a time, not estimated. The second is the whole session, run with mob programming's mechanics. Run it, break it, tell me where it fails.

## Cadence and size

60 to 90 minutes, hard stop. Overrun means the ticket wasn't ready or is too big, and both are findings, not failures.

This is not a weekly ceremony, and it is not for every ticket. A team runs one when a decision crosses the trigger below. Most weeks that is two or three sessions, not two or three a day; three in a day is a ceiling, and it wrecks people when treated as a target. The session is the work now, not the meeting before the work. Mob programming already taught this lesson: sustained group thinking exhausts faster than solo implementation, and a tired room produces a worse spec.

Three to seven people, the Stakeholder Navigator among them. Below three, someone is prompting with witnesses. That rule is about the standing session, not the first try: trying this once as a pair is deliberately below this floor, and it's how you find out whether your team wants the real thing. Above seven, the session splits by domain, and the team accepts the coverage tension that comes with splitting.

One session, one spec. No batch refinement of a backlog.

## The fast path

Most work never needs the template. The trigger is a list, read out loud when the work is picked up, so the triage is never one person's call. Does this decide an identity or data model, a public contract, who owns the data, or a security boundary, or rest on a need nobody can state in one sentence? One yes, and it takes the full template.

The list stands in for three questions that are easy in hindsight and hard on the day: is the loop short, is the cost of being wrong bounded, will the wrongness show in the output. Where nothing on the list applies, there are two short routes. Something new, where building is the cheapest way to find out what it should have been, is a probe: build it and look. Work inside a direction the team has already set takes a pair: grab one coworker, agree on intent and non-goals on a single scratchpad, and run the agent.

The list will miss some, and the run that surfaces one is the trigger for a session.

## What this replaces

If you run this form, the session is not added to the ceremony stack; it retires most of it. Planning is settled above. Refinement goes with it, because the two questions left are which route the work takes and whether it fits in one session, and the triage and the timebox answer those. Audit the daily: much of what a standup catches is fragments of understanding traded in status form, which the session now handles for the decisions that need it. Keep it if it still earns its fifteen minutes. Then count ceremony hours before and after. For a team running full Scrum, the seven percent in Appendix A is often a net cut. If the calendar grows when you adopt this, you didn't adopt it; you added a meeting.

## Roles

*The session lead* owns the room that day, not the product forever. They close discussions, call the timebox, and decide when a concern gets logged instead of discussed further.

*The owner* doesn't rotate per session, because the role belongs to the spec. Named beforehand, the owner brought the decision, answers for the spec after the gate, and takes the later questions. Owning it does not outrank an objection.

*The driver* types the spec on the shared screen and types only what the group says. The driver's confusion is a feature, because a sentence the driver can't write down is a sentence the agent can't run with. This is strong-style pairing's law applied to planning: for an idea to reach the document it must pass through someone else's hands. The credit belongs to the mob lineage of Woody Zuill and Llewellyn Falco.

If you use AI during speccing, you use it together. One model, on the shared screen, driven by the driver. It can challenge the spec, surface prior art, play the agent reading the draft. What it can't be, once the session starts, is a private second opinion, because the moment people validate against their own tab instead of the room, the session is just parallel prompting with attendance. This AI is not the agent that runs after the gate, it's a tool the group wields while the spec is still soft. What someone worked out alone beforehand, with a model or without, is input, and it comes in as their two lines.

This rule exists because of what a single private prompt did to a mob session. The Alexandria Problem carries the scene.

*Everyone else* thinks out loud. Intent, edge cases, system constraints.

The Stakeholder Navigator sits in as one of the team. What stays outside is the finished answer: a Navigator who arrives with the solution already agreed upstream turns the session back into a requirements handoff.

## Structure

*Before the session.* Each person writes two lines alone and brings them: what the work is for, and what would make it wrong. The session opens with them, so the room hears what one person alone holds before it starts to converge.

*Intent, 10 minutes.* Opens with the two lines read aloud. Then the owner states the why in plain language, uninterrupted. The group's only job is to find where they disagree with it. No solution talk yet. The friction is scheduled here, not hoped for.

*The walls, 15 to 20 minutes.* Constraints, non-goals, blast radius. What must not change, which systems this touches, what the agent must not decide on its own. This is where system thinking transfers, because it's where the invisible constraints get named out loud.

*The gaps, 20 to 30 minutes.* The core, and where the behavior gets written. The group asks the questions the agent won't ask. Edge cases, failure modes, what happens when. Every answered question becomes a sentence of behavior in the spec. Every unanswerable one becomes an explicit open decision with an owner. By the end of this phase the what exists, built question by question instead of drafted upfront.

*Read-back, 10 minutes.* The driver reads the spec aloud, top to bottom. Then the lead asks each person, by name, and silence isn't an answer. There are three answers. *Consent* gets recorded. An *objection* says the spec as written will be wrong: the driver writes the reason down as a sentence about the spec, and the room changes the spec until the person who raised it says it is answered. A *concern* is anything less, and whoever raises a point says which of the two it is. It goes into Open Decisions with an owner, and consent gets recorded. Unease nobody can state yet gets written down as what it is, "the run may depend on something about X that we can't state yet." That is an edge case neither answered nor safely deferred, so the gate fails on it the ordinary way.

*The gate, 5 minutes.* The lead reads the four checks aloud. Intent stated. Non-goals listed. Edge cases answered or explicitly deferred. No sentence a new team member would misread. A check fails when anyone says it does and the driver can write down why. A deferral counts only if this run doesn't depend on the answer. The gate passes when all four hold and no objection stands. If it fails, the ticket goes back and the agent doesn't run.

## Output

One spec document, versioned, in the repo next to the code. The sections mirror the session: Intent with its why, Constraints and Non-Goals, Behavior and Edge Cases, Open Decisions. The Agora's half page on the split pull request is one that passes. Open Decisions is the honest section, because it tells the agent and the reviewers where judgment was deferred on purpose rather than omitted by accident.

## Between the gate and the run

The spec is visible before the agent runs, and the Stakeholder Navigator carries it to whoever the outcome touches. This is the review, moved. Stakeholders used to inspect the increment after the build, because the build was the expensive part, and now the spec is the increment worth inspecting. A no from outside costs a conversation now, and after the run it costs the run, the review of the run, and a little trust. So the window is one working day, the default is the agent runs, and a no from outside is a new session, not a veto scribbled in a comment. Nobody outside the session approves the spec, because approval is a handoff wearing a safety vest.

## Other forms

This is one form, and none of them has a record yet. Appendix D is a second, for teams that can't share a room. A third keeps the owner and drops the meeting unless it is needed: the owner collects each person's two lines separately, decides, publishes the decision with what was found and why, and calls people together only when the lines conflict. It is the cheapest of the three and the easiest to hollow out: input reaches only the owner, and an objection blocks only if the owner lets it. The form is open. What it has to keep is not: a trigger by decision, each person's input before anyone converges, a stop before the agent runs, a named owner, and an objection that can block.

## What the template doesn't solve

The run will surface things the room didn't. That's another session, not an edit, and it's why sessions have to stay cheap enough to rerun.

There is no estimation ritual anywhere, no points, no poker. The sizing question moved, it's no longer how long this will take, it's whether this is small enough to spec in one session. A gated spec is sized to stay current: small enough that the room's picture still holds when the output comes back, whether that takes one run of the agent's loop or several. That sizing is the estimate, and the timebox tests it: a session that overruns has found a ticket too big. Commitment moved with it. The team no longer commits to estimated capacity, it commits to what it has decided, at the gate or on the fast path. The when comes from flow, how many pieces of work the team finishes on any route, counted instead of guessed. The count is how the forecast gets made. What gets measured is whether it held. And the count only means something because the pieces stay small and roughly comparable, which is what the session cap and the trigger are for. The #NoEstimates crowd got here first, Woody Zuill again, with Vasco Duarte writing the book: make the items small and similar, and the counting does the forecasting.

A room can nod along the way a model does. The consent round forces everyone to answer, but consent can be performed just like silence can. The rotating lead helps, and it doesn't fix it.

*This appendix is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), apart from the rest of the book. Copy it, adapt it, use it at work; credit the book and go.*
