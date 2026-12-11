# Further reading and sources

*Two lists on one page. [Reading on](#reading-on) is where to go next: the running version of [Appendix E](/chapters/further-reading), which is this list frozen at printing. [Sources](#sources) is what the book stands on: everything its footnotes cite, in one place.*

Missing something that belongs here, or found a source that doesn't say what the book says it does? [Say so in the issue tracker](https://github.com/Left-of-the-Loop/manuscript/issues).

## Reading on

The landscape moves faster than a book can, so treat this as a snapshot rather than a survey.

### Tools

- **GitHub Spec-Kit** — [github.com/github/spec-kit](https://github.com/github/spec-kit)
- **BMAD-Method** — [github.com/bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD)
- **AI Hero**, Matt Pocock — [aihero.dev](https://aihero.dev)
- **AI Unified Process (AIUP)**, Simon Martinelli — [unifiedprocess.ai](https://unifiedprocess.ai). A whole process rather than a tool: the spec is the source of truth, and code, tests and documentation are regenerated around it. It carries a brownfield workflow for legacy systems, and open [Claude Code plugins](https://github.com/AI-Unified-Process/marketplace).

### Concept

- **"Spec-Driven Development: From Code to Contract in the Age of AI Coding Assistants"** (2026) — [arxiv.org/abs/2602.00180](https://arxiv.org/abs/2602.00180)

### Lineage

- **Barry Boehm, "A Spiral Model of Software Development and Enhancement"** (*Computer* 21, no. 5, 1988) is the older form of the [Spec Session's trigger](/template): spend deliberation where the risk is.
- **Thoughtworks Technology Radar, Volume 34** (April 2026) listed "codebase cognitive debt" under Caution, "the growing gap between a system's implementation and a team's shared understanding of how and why it works."

### Risks

- **Thoughtworks Technology Radar, Volume 33** (2025) flags that the workflows "remain elaborate and opinionated" and that some tools "generate lengthy spec files that are hard to review."

### Closest external framing

- **Kief Morris, "Humans and Agents in Software Engineering Loops"**, in "Exploring Gen AI" at [martinfowler.com](https://martinfowler.com), on humans *on* the loop, building and maintaining the harness. Morris solves where humans sit in the process; this book solves what they need to do before it starts.

### Organizational layer

- **Martin Eriksson, *The Decision Stack: How Strategic Clarity Unlocks Organizational Momentum*** (2026, [thedecisionstack.com](https://www.thedecisionstack.com)), tracing the chain from vision and strategy down to the calls a team makes without escalating, and arguing that companies fail on shared context rather than on execution. That is this book's claim one floor up: Eriksson is about how a company gives direction; this book is about how the people in a room do.

## Sources

Everything the book cites, grouped by what it carries in the argument rather than by chapter, with the chapter that leans on it named at the end of each entry. The footnotes in the book say more about each; this is the list to explore from.

### The older argument

The claim that understanding lives in people, and erodes when the work that built it is taken away, is older than AI.

- **Peter Naur, "Programming as Theory Building"** (1985; reprinted in *Computing: A Human Activity*, ACM Press/Addison-Wesley, 1992). A program is the theory its builders hold, the theory cannot be fully captured in documentation, and a program whose builders have dispersed is effectively dead. *Introduction, The Alexandria Problem.*
- **Fred Brooks, "No Silver Bullet: Essence and Accident in Software Engineering"** (1986; reprinted in *The Mythical Man-Month*, anniversary edition, Addison-Wesley, 1995). The accidental complexity of software keeps falling; the essential complexity of specifying and designing the conceptual construct does not. *Introduction.*
- **E. L. Trist and K. W. Bamforth, "Some Social and Psychological Consequences of the Longwall Method of Coal-Getting"**, *Human Relations* 4, no. 1 (1951). *Introduction.*
- **Lisanne Bainbridge, "Ironies of Automation"**, *Automatica* 19, no. 6 (1983). *Introduction.*
- **Margaret-Anne Storey, "From Technical Debt to Cognitive and Intent Debt: Rethinking Software Health in the Age of AI"** (preprint, 2026) — [arxiv.org/abs/2603.22106](https://arxiv.org/abs/2603.22106). The name for it: cognitive debt, "the erosion of shared understanding across a team." *Introduction.*
- **Martin Glinz and Samuel Fricker, "On Shared Understanding in Software Engineering: An Essay"**, *Computer Science — Research and Development* 30, nos. 3–4 (2015): 363–376. *Introduction.*
- **Jeff Patton, *User Story Mapping*** (O'Reilly, 2014). "Shared documents aren't shared understanding." *Introduction.*
- **Chris Argyris and Donald Schön, *Theory in Practice: Increasing Professional Effectiveness*** (Jossey-Bass, 1974), and Argyris, "Double Loop Learning in Organizations" (*Harvard Business Review*, September–October 1977). Single-loop learning corrects errors against goals it takes as given; double-loop learning questions the goals. *Introduction, The Curse of Sisyphus.*
- **Eliyahu M. Goldratt and Jeff Cox, *The Goal*** (North River Press, 1984). The Theory of Constraints. *The Curse of Sisyphus.*
- **Richard Sennett, *The Craftsman*** (Yale University Press, 2008). *The End of a Craft?*

### The practices it inherits

The room is built from rituals that already existed.

- **Kent Beck, *Extreme Programming Explained: Embrace Change*** (Addison-Wesley, 1999). *Introduction, A Fool with a Tool, The Agora, The Forest and the Desert.*
- **Eric Evans, *Domain-Driven Design: Tackling Complexity in the Heart of Software*** (Addison-Wesley, 2003). *Introduction.*
- **Joint Application Design**, out of IBM in the late 1970s. *Introduction.*
- **Event storming** (Alberto Brandolini, 2013), **example mapping** (Matt Wynne, 2015) and **the three amigos** (George Dinwiddie, 2009). Each puts different roles in front of the same work before anyone builds it. *The Agora.*
- **Susan Leigh Star and James Griesemer, "Institutional Ecology, 'Translations' and Boundary Objects"**, *Social Studies of Science* (1989). The boundary object: an artifact "plastic enough to adapt to local needs ... yet robust enough to maintain a common identity across sites." *The Agora.*
- **Michael Tomasello, *Why We Cooperate*** (MIT Press, 2009), and Gräfenhain, Behne, Carpenter and Tomasello, "Young Children's Understanding of Joint Commitments", *Developmental Psychology* 45 (2009). Shared intentionality, and the norms joint commitments carry. *The Agora.*
- **Amy Edmondson, "Psychological Safety and Learning Behavior in Work Teams"**, *Administrative Science Quarterly* (1999). *The Agora.*
- **Sociocracy**: consent rather than consensus, formalized by Gerard Endenburg in the Sociocratic Circle-Organisation Method in the early 1970s and carried into Sociocracy 3.0 — [sociocracy30.org](https://sociocracy30.org). *The Agora.*
- **The XY problem**, coined by Mark Jason Dominus in a 2001 comp.lang.perl.misc post — [xyproblem.info](https://xyproblem.info). *The Alexandria Problem.*
- **Ken Schwaber and Jeff Sutherland, *The Scrum Guide*** (2017 and 2020 editions). The 2020 guide says "typically 10 or fewer people"; the floor of three is the 2017 edition's. *The Trireme.*
- **Georg Simmel, *Soziologie*** (1908); in English, *The Sociology of Georg Simmel*, trans. Kurt H. Wolff (Free Press, 1950). What the third seat changes about a group. *The Trireme.*
- **Matthew Skelton and Manuel Pais, *Team Topologies: Organizing Business and Technology Teams for Fast Flow*** (IT Revolution, 2019). *The Trireme.*
- **Bertrand Meyer, *Object-Oriented Software Construction*** (1988). The open/closed principle, popularized as part of SOLID by Robert C. Martin. *The Astrolabe.*
- **Beth Andres-Beck and Kent Beck, "Forest & Desert"**, *Tidy First?* — [tidyfirst.substack.com/p/forest-and-desert](https://tidyfirst.substack.com/p/forest-and-desert), and Martin Fowler, "Forest And Desert" — [martinfowler.com/bliki/ForestAndDesert.html](https://martinfowler.com/bliki/ForestAndDesert.html). The metaphor is theirs. *The Forest and the Desert.*
- **Sackman, Erikson and Grant** (1968), the study of individual programmer productivity variance that "10x engineer" traces to, popularized via Steve McConnell's *Code Complete*. *The Forest and the Desert.*

### The measurements

What has been counted, and how far each count reaches.

- **DORA, *Impact of Generative AI in Software Development*** (2024) — [dora.dev/research/ai/gen-ai-report](https://dora.dev/research/ai/gen-ai-report). A 1.5% reduction in delivery throughput and a 7.2% reduction in delivery stability for every 25% increase in AI adoption: estimated associations, not causal claims. *The Oracle, The Phoenix.*
- **DORA, *State of AI-assisted Software Development*** (September 2025) — [dora.dev](https://dora.dev). The throughput relationship reversed, while the negative relationship with delivery stability continued. *The Oracle, The Phoenix.*
- **METR, *Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity*** (July 2025; arXiv:2507.09089) — [metr.org](https://metr.org). Sixteen experienced developers were 19% slower with AI on repositories they knew well, yet believed it had made them roughly 20% faster. What the book takes from it is the gap between felt and measured speed. *The Oracle.*
- **Judy Hanwen Shen and Alex Tamkin, "How AI Impacts Skill Formation"** (Anthropic, January 2026; arXiv:2601.20245, figures from the corrected v3 of November 2026). Developers learning a new library with AI assistance scored 4.15 points lower on a 27-point comprehension quiz, and how they used the tool decided the outcome. *The Alexandria Problem.*
- **Goodhart's law**, after the economist Charles Goodhart (1975); the familiar phrasing is Marilyn Strathern's (1997): "When a measure becomes a target, it ceases to be a good measure." *The Oracle.*

### The current conversation

The people working out the same problem now, from the agent's side of the gate.

- **Addy Osmani, "Loop Engineering"** (7 June 2026) — [addyosmani.com/blog/loop-engineering/](https://addyosmani.com/blog/loop-engineering/). *The Curse of Sisyphus.*
- **OpenAI, "Harness Engineering: Leveraging Codex in an Agent-First World"** — [openai.com/index/harness-engineering/](https://openai.com/index/harness-engineering/). *The Curse of Sisyphus.*
- **Birgitta Böckeler, "Harness Engineering for Coding Agent Users"**, "Exploring Gen AI" — [martinfowler.com/articles/exploring-gen-ai/harness-engineering.html](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html). *The Product Owner is Dead.*
- **Birgitta Böckeler, "Understanding Spec-Driven Development: Kiro, Spec-Kit, and Tessl"**, "Exploring Gen AI" — [martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html). *The Agora.*
- **Raja SP, "AI-Driven Development Life Cycle: Reimagining Software Engineering"**, AWS DevOps & Developer Productivity Blog (2025) — [aws.amazon.com/blogs/devops/ai-driven-development-life-cycle](https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle). *The Agora.*
- **Simon Martinelli, *Spec-Driven Development: From Specs to Code with AI Agents*** (Apress, 2026). A book about the artifact, which stops at the same line: the workshop produces "a shared mental model that cannot be produced by tools alone." *The Agora.*
- **Chad Fowler, "The Deletion Test"**, *The Phoenix Architecture* — [aicoding.leaflet.pub](https://aicoding.leaflet.pub). Imagine deleting the implementation, then ask whether the knowledge survives. *The Agora.*
- **Kent Beck, "Genie Wants to Leap"**, *Tidy First?* — [tidyfirst.substack.com/p/genie-wants-to-leap](https://tidyfirst.substack.com/p/genie-wants-to-leap). He named the metaphor first. *The Ever-Agreeing Genie.*
- **Alibaba's Qwen team, "The Verification Horizon: No Silver Bullet for Coding Agent Rewards"** (2026) — [arxiv.org/abs/2606.26300](https://arxiv.org/abs/2606.26300). Every verifier is only a proxy for human intent, never the intent itself. *The Ever-Agreeing Genie.*
- **Prithvi Rajasekaran, "Harness Design for Long-Running Application Development"** (24 March 2026) — [anthropic.com/engineering](https://anthropic.com/engineering). Agents grading their own work reliably skew positive. *The Ever-Agreeing Genie.*
- **Charity Majors, "AI demands more engineering discipline. Not less"** (June 2026) — [charity.wtf/p/ai-demands-more-engineering-discipline](https://charity.wtf/p/ai-demands-more-engineering-discipline). *The Astrolabe.*
- **The 4D Framework for AI Fluency**, Rick Dakan and Joseph Feller with Anthropic — [aifluencyframework.org](https://aifluencyframework.org). Delegation, Description, Discernment, Diligence: the individual competencies for working with AI. *The End of a Craft?*
- **AGENTS.md**, an open format for agent instruction files — [agents.md](https://agents.md). *The End of a Craft?, The Astrolabe.*

## What changed here

Newest first.

- **2026-12-11** — the page becomes two lists. *Sources* is new: everything the book's footnotes cite, grouped by what it carries in the argument. The reading list moves under *Reading on* unchanged.
- **2026-12-11** — new *Lineage* section, following Appendix E: Boehm's spiral model as the older form of the Spec Session's trigger, and the Thoughtworks Radar's "codebase cognitive debt" entry. The claim that AI Hero's `/grill-with-docs` skill makes the Spec Session executable is withdrawn, as the appendix withdrew it.
- **2026-09-28** — Eriksson's *Decision Stack* added as a new *Organizational layer* section, following Appendix E. The page was behind the printed appendix on this one, which is the wrong direction for it to drift.
- **2026-08-09** — first live version, matching Appendix E as printed in the 2026-08-09 draft, plus Simon Martinelli's AI Unified Process under Tools. That one is the first entry the printed appendix doesn't carry, which is the whole reason this page exists.

---

*From [Left of the Loop](/), a book by Simon Schrottner.*
