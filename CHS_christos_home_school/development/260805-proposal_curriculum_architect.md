**CHRISTOS HOMESCHOOL · MODULE CHS**

**Curriculum Architect**

A proposal for Marilyn Brown

*Prepared by Thomas Lee Abshier, ND · 5 August 2026*

**The Invitation**

Marilyn — this is a description of a real job with real authority, written plainly so you can evaluate it rather than agree to something vague and discover the shape of it later.

The short version: Christos Homeschool needs someone to decide what a student encounters, in what order, toward what objective, and how they prove they have learned it. That is the hardest unsolved problem in the project and the one thing nobody else here can do. It is your work if you want it.

You would not be writing curriculum content. You would not be becoming an expert in the subject you are building. And you would be learning a new tool — Claude Code — which is the part that will feel most unfamiliar and is more learnable than it sounds. All three of those are explained below.

**1. What Christos Homeschool Is**

A web-delivered homeschool program with a Christian moral center, built on a specific bet: that the lectures, textbooks, and courses a student needs already exist and are mostly excellent, and that what does not exist is the layer above them.

That layer is the product. It decides what a student studies and in what order. It makes them recall it rather than merely watch it. It brings the material back weeks and months later so it is retained instead of forgotten. It asks what the material means morally, and holds that question to a fixed standard. And it tracks, across years, what a student has actually covered and how deeply.

**We are not making content. We are organizing, sequencing, testing, and framing content other people have already made well.**

> *This matters for your role more than anything else in this document. It means the job is architecture, not authorship — and it means the work is finite rather than endless.*

**2. The Role**

**Curriculum Architect**

Given a textbook and a set of available lectures, you decide the structure of the learning: what becomes a unit, what order the units go in, what a student must already know before starting each one, what physical work accompanies it, and what counts as having mastered it.

This is the specification the whole system is built from. The software implements it. Until it exists, there is nothing to build, which is why this is the first and most important work on the project.

**What the role is not**

- Not writing a biology course. You will select an existing textbook as the spine and map it. Original writing is limited to bridges — a connective paragraph, a corrective note where a source is weak, a framing question. If a unit is being rewritten from scratch, something has gone wrong.

- Not becoming a subject-matter expert in everything the program covers. Your biology background is a genuine advantage because you can tell when a source is wrong, but the role does not require that depth in every subject.

- Not teaching students. There are no live classes in this design.

- Not setting the moral or theological content. That layer is Thomas's, in full, including how Scripture is applied to any given case and how contested questions in the sciences are handled.

**Decision rights**

Stated explicitly so there is no ambiguity later.

| **Decision**                                     | **Who decides** | **Who is consulted** |
|--------------------------------------------------|-----------------|----------------------|
| Which textbook is the spine                      | Marilyn         | Thomas               |
| Unit boundaries, order, prerequisites            | Marilyn         | —                    |
| Grade-band placement and pacing                  | Marilyn         | —                    |
| Physical / hands-on component of each unit       | Marilyn         | —                    |
| Assessment design and rubrics                    | Marilyn         | Thomas               |
| How much a student does per day                  | Marilyn         | Thomas               |
| Moral and theological framing of any unit        | Thomas          | Marilyn              |
| Positions on contested questions in the sciences | Thomas          | Marilyn              |
| Pricing, entity, contracts, enrollment           | Thomas          | —                    |
| Technical architecture of the software           | Claude / Isak   | Marilyn              |

Where the table says Marilyn decides, that means genuinely — including the right to overrule Thomas on pedagogy. He is not an educator and has said so repeatedly. If you judge that a unit will not work with twelve-year-olds, that judgment governs.

**3. Mass — The Part That Is Yours to Invent**

The strongest thing you bring is the conviction that students must handle things, build things, and do things rather than only read about them. That instinct is filling the largest hole in the design.

Everything else in this program arrives through a screen, and every competitor is also a screen. A program that puts physical work in a student's hands is the one thing none of them can copy — and it is the direct answer to the concern that AI-delivered learning produces skimming and poor retention.

There is no source to draw this from. Nobody publishes "here is the physical work that makes the cell real to a twelve-year-old." That is genuine original contribution, the surface is small enough to be tractable, and it is yours.

**What it might look like**

- Biology — dissection, microscopy, a built cell model, a garden plot, growth measured over weeks in a notebook.

- History — a map and counters on a table where supply lines and corps are physical pieces that must actually be moved. A wall timeline that grows across a year.

- Physics — ball-and-stick construction, built mechanisms, forces made visible as actual forces.

Every unit gets a mass component or an explicit note saying why it does not. That is a standard, and holding it is part of the role.

**4. The Method — How One Unit Gets Built**

**1.** Select the source: the textbook chapter, and any lecture or reading that supports it.

**2.** Define the unit: objective, grade band, prerequisites, estimated hours.

**3.** Design the mass component — the physical work that makes it real.

**4.** Structure the encounter, using a three-pass form: the student is told what the unit is about, works through the material, then is challenged point by point on what they retained. Where they come up empty, the relevant passage is fed back and they are asked again.

**5.** Write the assessment: what questions, what a passing answer looks like, what rubric.

**6.** Mark the slot where the moral layer attaches. Thomas fills it.

**7.** Register the unit in the curriculum map with a stable identifier that never changes even if files move.

**8.** Build it into the system.

> *Steps 1 through 7 are document work — the specification. Step 8 is where Claude Code comes in. The specification is the hard part and comes first.*

**5. The Pilot**

One subject, one grade band, one semester. Roughly fifteen to sixteen units. Biology, because it is yours and because it is the most mass-rich subject there is.

This is deliberately small. It is small enough to finish, small enough to test on real students, and small enough that if something in the design is wrong we find out in months rather than years. Everything else waits until this works.

**Choosing the spine**

- Pick a textbook that is stable — not one revised annually, since every unit will point at its structure.

- Pick one you can stand behind on the science, since you are the one who can judge that.

- Pick one at a grade band you know well.

Talk to Thomas about the spine before mapping begins. Some questions in the life sciences are ones where the program takes a position, and it is better to know that going in than to reach the chapter and discover it.

**6. Learning Claude Code**

This is the unfamiliar part, so here is an honest account of it.

Claude Code is a tool that writes software from instructions given in plain English. You describe what you want built; it writes the code, explains it, and fixes it when it breaks. It is genuinely usable by people who have never programmed — and it is not magic. It is excellent at producing code from a clear specification and no substitute for knowing what you want.

Which is why the sequence below puts the specification first. You will spend the early weeks doing work you are already expert at, and by the time you open the tool you will know exactly what you are building.

**Phase A — Specification, no code**

You work in documents, with Claude, mapping the semester. Objectives, order, prerequisites, mass components, recall structure, rubrics. This is your native competence and it is the actual bottleneck of the project.

*Ends with: a written curriculum map for the full semester.*

**Phase B — Setup, one concentrated session with Isak**

Installation, the basics of the terminal, version control, the repository, and one page rendering on screen. This is the highest-friction moment in the whole arc and the point where people usually give up, so it is worth doing with a person beside you rather than alone.

*Ends with: a working environment and something visible on screen that you built.*

**Phase C — Vertical slices, with Claude directing**

One small piece at a time, each finished before the next begins: the unit view, then the recall box, then the review queue, then the parent view. Claude gives you the direction and the steps; you execute; Isak is available for the genuinely stuck moments.

*Ends with: a working pilot you built.*

**Phase D — Solo, with as-needed support**

You run the build. Isak becomes an occasional call rather than a scheduled commitment.

**Five disciplines to hold from day one**

- Save your work constantly, so nothing is ever unrecoverable.

- Change one thing at a time, and confirm it works before moving on.

- When something breaks, ask Claude to explain the code before asking it to fix it.

- Keep the tools boring. Refuse anything exotic; simple things stay fixable.

- Never accept code you cannot have explained back to you in plain language. This is what separates owning a system from possessing a pile of code that works until it does not.

**7. Working Together**

| **Who**        | **Role**                                                                                           | **How you interact**                                                                                                                 |
|----------------|----------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| Thomas         | Founder. Moral and theological layer, worldview, business decisions.                               | Regular working sessions on the program's direction and on the moral layer of each unit.                                             |
| Claude         | Your working partner. Drafts to your specification, directs the implementation, explains anything. | Daily. This is where most of the work happens — both the mapping and the build.                                                      |
| Isak Gutierrez | Technical director. Setup, unblocking, and the hard technical moments.                             | Intensive during Phase B, then as needed. He is also carrying three other projects, so his time is scheduled rather than open-ended. |

**8. Resources Provided**

- A Windows computer capable of running the tools — Windows 11, 16 GB of memory or more, roughly \$1,000 to \$1,500 including a second monitor. Ordered and shipped to you.

- A Claude subscription.

- The textbook and any course subscriptions the pilot requires.

- Access to the project repository and to the existing body of written material.

- Isak's time during setup, and by arrangement afterward.

**9. Timeline**

| **Phase** | **Duration** | **Work**                                            | **Deliverable**     |
|-----------|--------------|-----------------------------------------------------|---------------------|
| A         | 3–4 weeks    | Textbook selected, semester mapped, rubrics drafted | The curriculum map  |
| B         | 1–2 days     | Environment set up with Isak                        | A working setup     |
| C         | 8–12 weeks   | Build the pilot in vertical slices                  | A working pilot     |
| D         | Ongoing      | Solo operation, expansion beyond the pilot          | Additional subjects |

These assume part-time work. They are estimates, and Phase C in particular depends on how the learning goes. The honest expectation is that Phase A will run close to schedule because it is work you already know how to do, and Phase C may run long because it is not.

**10. Expectations**

**What is expected of you**

- That you own the specification. If the curriculum map is wrong, that is yours to fix, and if you think a design decision elsewhere is pedagogically unsound you are expected to say so.

- That you learn the tool. Not to become a programmer, but far enough to build and maintain what you have specified.

- That you hold the scope line. When a source is weak, write a bridge — not a chapter.

- That you ask early when stuck. A week lost to something Isak could have solved in ten minutes helps nobody.

**What you can expect**

- Real authority in your domain, including over Thomas on pedagogy.

- A finite, defined first project rather than an open-ended commitment.

- Written terms before you begin — scope, compensation, and what happens if either party wants to stop.

- Honest answers about what is not yet figured out, of which there is a great deal.

**11. To Settle Before Starting**

| **Item**                                              | **Note**                                                                                       |
|-------------------------------------------------------|------------------------------------------------------------------------------------------------|
| Compensation and hours                                | To be agreed and put in writing. Not left informal.                                            |
| Textbook and grade band                               | Yours to choose, discussed with Thomas first.                                                  |
| Positions on contested questions in the life sciences | Thomas's call; settle before mapping rather than mid-chapter.                                  |
| Whether Phase A confirms the fit                      | A natural checkpoint. If the work is not right for either party, that is the moment to say so. |
| Computer specification and delivery address           | Isak orders once the address is supplied.                                                      |

**12. A Closing Note**

You are being asked into this because the project genuinely needs what you have, not as a credential attached to someone else's work. The specification is the bottleneck, mass is the missing piece, and both are yours.

It is also a real risk on both sides. The program does not exist yet, the tools are new, and several important questions remain open. Phase A exists partly as a checkpoint — at the end of it there will be a real artifact and a much better sense of whether this is work you want. If the answer is no, that is a fine outcome and no harm done.

Questions are welcome, including skeptical ones. This will be a better program if it is built by someone who pushes back.
