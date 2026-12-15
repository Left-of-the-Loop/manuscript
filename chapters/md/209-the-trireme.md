# The Trireme

*The trireme's rowers sat in three banks at three different heights. The lowest worked their oars through leather sleeves close to the waterline and saw almost nothing of where the ship was going. It was the fastest warship in the ancient world because all three ranks pulled to one rhythm.*

*If predictability is what a team can show, what kind of team produces it?*

---

Team sizes have always been a function of the bottleneck. *The Scrum Guide*'s number is ten or fewer, "small enough to remain nimble and large enough to complete significant work within a Sprint."[^c9-scrum] The upper limit was always about staying nimble, which is converging by another name. Until 2020 the guide set a lower one too, three, and it answered a specific question: how many people does it take to keep implementation moving?

Agents change the answer, because they change the question. When the artifact arrives faster than a team can agree on it, convergence is the bottleneck. As the session fills up, the shared picture takes longer to build.

Where that holds, the logic that produced the lower bound no longer applies.

> The right team size is now the largest group that can still converge.

---

A functioning room needs three kinds of attention on the work.

Someone who holds the system direction, the direction work from the End of a Craft chapter, now named as a role: the person who tracks what the system is becoming and whether the decisions being made are consistent with that, regardless of title or seniority. In a small team this is often the same person who runs the session. But there needs to be someone in every team.

Someone who watches the ground. The behavioral edge cases, the implementation details, the things that drift when nobody is looking. This is often where juniors do their most valuable work. The junior catching what the senior's attention has moved past, the dynamic from the Fool with a Tool chapter, is by design.

Someone who manages the outside. Stakeholder pressure, organizational noise, the requests that arrive before anyone has had time to spec them. The Stakeholder Navigator from the Product Owner is Dead chapter. With that role filled, the room stays protected long enough to think. That protection is a decision, not a default. A Stakeholder Navigator who lets every stakeholder request straight into the room has only relocated the noise. The judgment call, what gets deferred and what gets named as a problem in the next status update, sits with whoever holds that seat, and it looks like management from the outside because it is. It is still a seat inside the team. The Navigator sits in the session as one of the people thinking, bringing the need and not a finished answer, and that is the bet of moving product thinking into the team.

The agent is the fourth, running only after the other three have done their work.

![Direction, ground, and outside overlap into the spec; the agent runs only from that overlap.](figures/the-trireme-fields.png)

I've watched these functions show up without anyone assigning them.

In OpenFeature, a contributor once noticed something the maintainers had stopped seeing. Certain providers broke in a subtle way when reused, because they relied on something the code never said. If you knew the assumption, everything worked. The code didn't carry the assumption. The people did.

The cheap fix was obvious. Write it down. A documentation change, a warning in the README.

We were close to taking it. Then one of the maintainers pushed back. An implicit contract that lives in documentation is a contract that fails the moment someone builds without reading it, and someone always builds without reading it. He argued for an explicit interface instead. More work now, less archaeology forever.

None of this happens unless someone accepts the issue first, looking at a report from outside the project and deciding it deserves the project's attention. That sounds like housekeeping. It's the seat where the project meets everyone who uses it and will never show up in person.

Three kinds of attention, and nobody assigned any of them. Someone with eyes on the ground, catching what familiarity had made invisible. Someone answering to the people outside the room. Someone holding direction, thinking past this pull request into the years after it. The structure of the project just makes them show up.

And underneath them, redundancy. The fix didn't go through on one person's say-so. Other maintainers weighed in, pushed on the interface argument, approved it. No single mental model decided the outcome, and no single departure could have taken the understanding with it.

So how many people does that take? Not one per function: these are standing seats on the team, held between sessions as well as in them, and they overlap, so one person can hold two. As many functions as the problem requires, as few people as the work can sustain. Two people can build a shared understanding. What a pair can't build is a view of itself. Three creates the triangle, the space where a third perspective surfaces what two people, heads down together, stop seeing.

None of this is against pairing, or against the pair the Agora ends on: one task, two people, is how you learn the shape, and a pair executing an agreed direction was never the risk. The floor is about the standing practice, and it is older than software. Sociology has known since 1908 that two and three are different structures, not different sizes.[^c9-simmel] The epistemic version is this book's: a pair, heads down together, has no one placed to stop it and ask. The third seat isn't extra capacity. It's the first seat from which the pair can be seen at all.

Resilience reaches the same number by a different argument. One person holding critical system knowledge is a single point of failure. Two creates a dependency. Three creates a floor that survives someone going heads down, someone leaving, someone getting pulled onto something else.

> The minimum viable unit is three people.

---

Still, some organizations will have teams of fifteen or twenty people, for good reasons: scale, domain breadth, regulatory complexity. What changes is how those teams structure themselves internally.

The model that works is stream-aligned teams[^c9-tt]: smaller units, each converging on their slice of the problem, each holding deep shared understanding within their domain. Subject matter experts who own their territory. The larger team doesn't need a single room where everyone understands everything. It needs enough boundary knowledge between units that handoffs don't lose context.

Across the whole, what everyone shares is the overall goal, the direction, and the constraints, not the implementation detail of every domain. That shared picture is wider and shallower, answering different questions at different scales.

---

As teams grow larger, agents multiply, and output speeds up, the gap between what the system is doing and what the team collectively understands grows, and the book doesn't pretend to have closed it. Convergence narrows it. Re-alignment across domains narrows it. A platform that makes the invisible visible narrows it. None of them remove it, because the pressure toward speed and the pressure toward drift are the same force under two names.

The model has a clear limit. The three-role unit contains drift inside a domain: someone holds the direction, someone watches the ground, someone manages the outside, and the picture stays shared because the room is small enough to keep it shared. What it doesn't contain on its own is drift between domains: the gap that opens when ten of those rooms each stay aligned internally and slowly stop aligning with each other. No structure closes that gap by itself. It stays closed only as long as the stream-aligned teams keep choosing to re-share what they've learned, often enough, and early enough, that the divergence never compounds.

That between-domains problem is the layer where *Team Topologies* operates: Skelton and Pais map how teams should be shaped and interact at scale. This book sits one layer down, on the understanding a single room has to build before the agent runs. The two are adjacent, not competing.

That's the honest limit. The structure buys aligned domains, not an aligned organization. The only thing that buys the second is the thing the book has been pointing at all along: a room people actually use, repeated at every level that needs one. What has to hold is the room, and the connections between rooms. Whether they exist, and whether people use them, decides everything else.

[^c9-scrum]: Ken Schwaber and Jeff Sutherland, *The Scrum Guide* (2020), which adds "typically 10 or fewer people." The floor is the 2017 edition's, three to nine for the Development Team: "Fewer than three Development Team members decrease interaction and results in smaller productivity gains." That count left out the Product Owner and the Scrum Master. The 2020 edition dropped it.
[^c9-simmel]: Georg Simmel, *Soziologie* (1908); in English, *The Sociology of Georg Simmel*, trans. Kurt H. Wolff (Free Press, 1950), the chapters on the quantitative determination of the group: no majority, no mediating third, no structure that survives either member's departure until the third seat exists. Simmel's third party mediates conflict and interest; applying the structure to shared understanding and blind spots is this book's extension.
[^c9-tt]: Matthew Skelton and Manuel Pais, *Team Topologies: Organizing Business and Technology Teams for Fast Flow* (IT Revolution, 2019).
