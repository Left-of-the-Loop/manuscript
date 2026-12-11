# Introduction {-}

This book looks like a book about AI: agents, specs, workflows, the changing shape of software development. All of that is in here, and none of it is what the book is about. It is about what a team is for when implementation is no longer the hard part.

What that means started with a university friend and 18 PlayStation Move controllers.

The two of us were building a KubeCon demo for a talk called "18 Bluetooth Controllers Walk Into a Bar," given in Amsterdam in 2026. We talked about observability and runtime configuration for JoustMania, an open source party game where players jostle motion controllers until someone falls over. It looks like a toy and works as a test rig: later, at KubeCon in Salt Lake City, I carried it around the floor and ran the same game against five different observability backends. Complex execution: multiple Bluetooth adapters, battery-powered devices, sensors firing at 100 Hz. When a player complains their controller "felt different," how do you find out what happened at 2 a.m. at a convention? We wanted to figure out what was actually happening while it was still happening.

An interesting problem, and two people who knew the domain and cared about the project.

Because we had different schedules, we just started hacking on our own. We both made progress. We moved fast.

And we never planned it together.

The knowledge gap opened quietly and decisions got made that the other person didn't know about. Assumptions turned out not to be shared and work that should have built on itself didn't fit. Not because either of us was wrong, but because we never built the shared picture before we started building the thing.

The fix wasn't better tools, a different framework, or a smarter approach to Bluetooth telemetry. What we'd skipped was the conversation.

This book is an argument about that conversation: that it is the work rather than the overhead before the work, and that the cheaper building gets, the more skipping it costs.

Our gap cost a week of parallel work, and it was several weeks before we saw it. The same gap now opens in the time it takes an agent to answer.

AI gave every engineer a tool that makes starting to hack immediately feel productive. The agent is ready. The prompt is right there. Why stop to talk? The output comes streaming back, it looks right, the ticket will close. And somewhere in the space between all that individual motion, the understanding stops being shared.

Engineers who go heads-down with AI tools stop talking to each other. The output keeps coming, confidence stays high, and the errors accumulate quietly, until a teammate catches them, until production does, or until nobody does.

AI has this problem for a structural reason. A model generates with the same confidence whether the output is right or wrong. The checks that catch it, the tests, the linters, the code review, sit around the model, not inside it. Strip them away and nothing changes in the generation. No peer review. No colleague who reads it and says "that's not how it works."

AI hallucination and team misalignment aren't the same mechanism, but they rhyme: both produce confident output that nobody is checking against shared intent.

The industry's response to AI has been, mostly, to go faster.

Add the tool. Ship more. Reduce the headcount that feels redundant when the agent can implement. Optimize the individual. Measure the output. Skip the room.

That's a familiar move. The industry has cut the deliberate conversation before, rationally, because it was priced in the scarcest thing a team had, the hours of the people who could build, and learned, sometimes painfully, that the conversation was the work. Extreme Programming (XP) understood what was at stake in the nineties.[^i-xp] Pair programming, collective ownership, the planning game: an entire practice built on the conviction that software development is fundamentally a social activity. The understanding those practices built together mattered as much as the code they produced.

The industry moved on. Faster frameworks. Individual metrics. Optimized handoffs. The team became a coordination cost to minimize. Now, under the pressure of AI, we are rediscovering what XP already knew.

> AI erodes the incidental friction that used to produce shared understanding as a byproduct of the work. That makes shared understanding the scarce resource, and constructive friction the mechanism that protects and tests it.

Output got cheap faster than our ability to absorb it, and the implementer who used to get stuck and walk over to ask was replaced by one that writes the doubt down as an assumption and keeps building. That is why this is happening now, at scale. My bet is that the teams that keep the constructive kind, for the decisions that are hard to reverse or wrong in ways no output will show, will abandon less of what they build and reverse fewer of their decisions than the teams that optimize it away.

What gets cheap changes, but the direction the constraint travels does not.[^i-brooks] Agents are simply the largest instance of that move.

The argument unfolds in three parts, and each chapter asks one question, building on the answer before it.

The shift:

*The Curse of Sisyphus.* If implementation is the cheap part, where does the hard part go?

*The End of a Craft?* If the agent does the building, what's left that only a person can do?

*A Fool with a Tool is Still a Fool.* If judgment is the craft that's left, what does it catch that the tool can't?

*The Product Owner is Dead. Long Live Product Thinking.* If the team can catch the wrong shape, who catches the wrong ask?

The practice:

*The Agora.* If no one person owns the understanding, what does it take for a team to build it together?

*The Ever-Agreeing Genie.* If a team builds understanding together, what keeps it honest?

*The Alexandria Problem.* If the understanding holds today, how does it survive the people who leave?

Seeing it:

*The Oracle.* If you can't see understanding, how do you know it's there?

*The Trireme.* If predictability is what a team can show, what kind of team produces it?

*The Astrolabe.* If one team can sustain it, how does it scale to many without thinning?

*The Forest and the Desert.* If the right structure holds understanding, what keeps it alive over time?

*The Phoenix.* If all of this is possible, what do you choose?

This is a practitioner's book. It doesn't claim to be the first to notice that teams matter or that shared understanding is valuable. Those ideas have lineage: Peter Naur's theory-building view,[^i-naur] XP, domain-driven design,[^i-ddd] collective code ownership, and an academic literature of their own.[^i-shared] The mechanism is older than software teams, and the problem already has a name.[^i-older] The practice has more ancestors than I can list, Joint Application Design among the oldest, and each is a process for producing the room. What they mostly leave unsaid is the room itself, and that is the part this book is about.

What the book adds is narrow. The person who built the thing used to be the one who noticed the plan was thin, and the agent split those two apart. XP lost a cost calculation and not an argument, and the cost has changed. Much of the rest is older thinking put to work on agents: building again and again surfaces wrong answers and never a wrong question, which is Argyris and Schön's distinction,[^i-argyris] and a document that records a team's convergence is not the convergence, which is Naur's, carried from a program to a team.

The spec: what to build and why, held in common. Not a document; the document is its record.[^i-spec] This book is the argument for that layer: the human and social conditions that make any spec-first approach work. It proposes a practice for building them, and the practice is the example, not the claim. What the book argues for is the room itself, a place where people say what they don't yet understand before the agent runs, under whatever name a team already has for it.

> The conversation that feels slower than prompting alone is doing something the prompt cannot do.

---

I wrote this book from the engineer's side of the room, as that is where I have stood most of the time. But there are more roles shaping it: the lead who protects the time to think, the product person who brings the real need rather than a finished answer, the manager who decides whether a team is measured for output or trusted for judgment.

There is an absence that runs the length of the book. The failures in it happened, and I was there for all of them. The practice I propose has no comparable record, because nobody has been running it long enough to have one, and the session in Appendix C is one I reconstructed rather than one I sat in. The diagnosis is evidence. The prescription is a bet, and I would rather you took it knowing that. So is the step between them: that work got cheap and people stopped asking each other is what I saw, and that a team pays for it in what it ships is what I believe.

If you feel like something is wrong but can't point to it, if the speed feels good and the output looks right but something is missing, this book was written for you.

We started hacking, and we never built the picture together.

This is the conversation we should have had first.

[^i-xp]: Kent Beck, *Extreme Programming Explained: Embrace Change* (Addison-Wesley, 1999).
[^i-brooks]: Fred Brooks made the general case in "No Silver Bullet: Essence and Accident in Software Engineering" (1986; reprinted in *The Mythical Man-Month*, anniversary edition, Addison-Wesley, 1995). The accidental complexity of software — the part tooling can remove — keeps falling, while the essential complexity of specifying and designing the conceptual construct does not. This book is an argument about what happens to the essential part when a very large amount of the accidental part disappears at once.
[^i-naur]: Peter Naur, "Programming as Theory Building" (1985; reprinted in *Computing: A Human Activity*, ACM Press/Addison-Wesley, 1992). Naur argued that a program is the theory its builders hold, that the theory cannot be fully captured in documentation, and that a program whose builders have dispersed is effectively dead.
[^i-ddd]: Eric Evans, *Domain-Driven Design: Tackling Complexity in the Heart of Software* (Addison-Wesley, 2003).
[^i-shared]: Martin Glinz and Samuel Fricker, "On Shared Understanding in Software Engineering: An Essay," *Computer Science — Research and Development* 30, nos. 3–4 (2015): 363–376. Jeff Patton put it in one line for agile teams: "Shared documents aren't shared understanding" (*User Story Mapping*, O'Reilly, 2014).
[^i-older]: The mechanism: E. L. Trist and K. W. Bamforth, "Some Social and Psychological Consequences of the Longwall Method of Coal-Getting," *Human Relations* 4, no. 1 (1951), and Lisanne Bainbridge, "Ironies of Automation," *Automatica* 19, no. 6 (1983). The practice: Joint Application Design, out of IBM in the late 1970s; the Agora cites the others. The name: Margaret-Anne Storey, "From Technical Debt to Cognitive and Intent Debt: Rethinking Software Health in the Age of AI" (preprint, 2026, [arxiv.org/abs/2603.22106](https://arxiv.org/abs/2603.22106)).
[^i-argyris]: Chris Argyris and Donald Schön, *Theory in Practice: Increasing Professional Effectiveness* (Jossey-Bass, 1974): single-loop learning corrects errors against goals it takes as given, and double-loop learning questions the goals. The Curse of Sisyphus takes it up.
[^i-spec]: Throughout this book, *spec* means this shared understanding. Where the formal sense is meant — a contract, like the OpenFeature specification — the full word is used.
