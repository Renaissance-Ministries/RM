**CHRISTOS HOMESCHOOL · MODULE CHS**

**The Learning Record System**

Technical concept and build plan

*From the Thomas / Isak working session · 31 July 2026*

*Green side-bars mark ideas added in this document rather than raised in the conversation.*

**1. The Reframe**

**The central realization from the session: this is not an education project. It is a database project.**

What is being built is a system that records, indexes, schedules, and interrogates everything a student has ever learned. The curriculum is the easy part. The hard part — and the part nobody else has built — is the learning record: a durable, queryable, lifetime-scale account of what one person has encountered, what they understood, what they have retained, and where the gaps are.

That reframe changes what has to be designed first. Not lessons. Data structures.

> *It also identifies the moat. Curriculum can be copied in an afternoon. Four years of a student's own learning record cannot be, and no family will walk away from it.*

**2. What the System Actually Does**

Six functions, in the order a student experiences them:

**1.** Point the student at a source — a lecture, a chapter, a module from the existing corpus.

**2.** Capture what they took from it, in note form rather than transcript form.

**3.** Generate questions from those notes — immediate comprehension first.

**4.** Schedule re-testing at expanding intervals so material is revisited just before it would be forgotten.

**5.** Track coverage and depth across the whole territory: what has been touched, how deeply, how long ago.

**6.** Test integration — questions requiring two topics at once — and generalization, where a principle is applied to a case never seen before.

Items 4, 5 and 6 are what conventional schooling does badly or not at all. A student takes a test in October and the material is gone by March, and nothing in the system notices or cares.

**3. The Data Model**

Isak — this is the concrete version of the above. Nine entities carry the whole system.

| **Entity**   | **What it holds**                                                                         | **Notes**                                      |
|--------------|-------------------------------------------------------------------------------------------|------------------------------------------------|
| Student      | Identity, grade band, guardian link, enrollment                                           | One record per learner, lifetime               |
| Source       | A lecture, chapter, module or article: provider, URL, licence status, access requirement  | Never stores the source content itself         |
| Unit         | A curriculum node: objective, grade band, prerequisites, estimated hours                  | The curriculum map is the ordered set of these |
| Encounter    | Student × Source: when, how long, completed or abandoned                                  | The raw activity log                           |
| Note         | The student's compressed account of an Encounter, plus AI critique                        | Student-owned work product — see §6            |
| Item         | A question generated from a Note or Unit: recall, application, integration or transfer    | The atomic unit of testing                     |
| Review       | Item × Student × date: grade, response, latency                                           | Every attempt, kept forever                    |
| MemoryState  | Per Item per Student: difficulty, stability, retrievability                               | Driven by the scheduler — see §4               |
| Topic / Edge | The knowledge graph: topic nodes, prerequisite and integration edges, per-student mastery | Produces the breadth-and-depth map — see §5    |

Everything else in the product is a view over these nine tables. The dashboard is a query. The report card is a query. The "what should I do today" screen is a query. Get these right and the rest is presentation.

**4. The Retention Engine**

The session proposed refresh testing at daily, three-day, weekly and monthly intervals. That instinct is correct and it has a name — the Leitner box system, published in 1972. It works. But it has been superseded twice over, and the modern version is free.

**Use FSRS rather than hand-rolled intervals**

FSRS — the Free Spaced Repetition Scheduler — is an open-source algorithm that models each item as three values: difficulty, stability and retrievability, updated after every review. Rather than fixed boxes, it predicts the moment recall probability drops to a chosen target and schedules the review there.

- It became Anki's default scheduler in version 23.10, November 2023.

- Benchmarks across hundreds of millions of real reviews show roughly 20–30% fewer reviews for the same retention compared with the 1987 SM-2 algorithm.

- Implementations already exist in JavaScript, Python, Rust, Go, Swift and Dart — so it is a library import, not a build.

- The desired-retention parameter (default 90%) is the tuning lever: higher retention means more reviews, lower means fewer.

> *Do not write a scheduler. It is a solved problem with a well-benchmarked open-source answer, and the effort saved belongs in the parts nobody has solved — note capture, integration questions, and the coverage map.*
>
> **ADDED — The review budget is a real constraint, not a detail**
>
> A student accumulating items across every subject for four years will drown if every item is scheduled forever. Cap daily review time — fifteen or twenty minutes — and let the scheduler prioritise within that budget. Allow items to retire once stability passes a long threshold. Let the parent lower desired retention for material that is enrichment rather than foundation. Without a budget, the retention engine becomes the thing that makes students quit.

**5. Coverage and Depth — The Map of the Territory**

The session described wanting to know, for any field: how much of it has been covered, and how deeply. That is a knowledge graph, and it is buildable.

- Topics are nodes. Prerequisite relationships are directed edges.

- Coverage is which nodes have been touched. Depth is the mastery level at each node — derived from review history, not from whether a lesson was marked complete.

- Integration is measured by items spanning two nodes; generalization by items applying a node's principle to an unseen case.

- The visual output is the map: a field rendered as a graph, coloured by depth, with untouched regions visible at a glance.

> **ADDED — Do not author the topic skeleton from scratch**
>
> Building the node set for K-12 across all subjects is a multi-year task on its own. Start from an existing published scope-and-sequence or standards framework as the skeleton — it is already a topic graph with prerequisite ordering — and overlay our own sequencing and worldview material on top of it. This is exactly the judgement Marilyn is credentialed to make, and it converts years of work into weeks.
>
> **ADDED — Integration and transfer items are the hard part — budget for it**
>
> Recall questions generate reliably. Questions requiring two topics at once, or applying a principle to a genuinely novel case, are much harder to generate well and much easier to generate badly. Plan on these being human-authored or human-reviewed at first, with automation attempted only once a corpus of good examples exists. This is where the programme either becomes deep or becomes a quiz app.

**6. The Copyright-Safe Design**

The session identified the right architecture and the right reason for it. Recording third-party lectures verbatim creates a copyright problem. Notes do not — a student's own notes on a lecture are their own work product, and taking notes is what students have always done.

**The rules that keep it safe**

- Never store the source. No transcripts, no near-verbatim capture, no timestamped reconstructions. If the notes could substitute for watching the lecture, they have gone too far.

- Notes stay compressed and paraphrased, and live in the individual student's private record. They are not shared between students and not published.

- Require verified access. The student must hold a valid subscription to the provider — the IP owner is paid for the viewing, exactly as for any other viewer.

- Facts are not copyrightable; a question set that reconstructs a lecture's full structure is a different matter. Keep items testing understanding, not reproducing sequence.

> **ADDED — Invert who writes the notes — the single best change available**
>
> The session assumed the AI takes the notes. Have the student write them instead, and let the AI critique, question and supplement. This solves three problems at once. COPYRIGHT: the notes become unambiguously the student's own creative work rather than a machine-generated derivative held inside a commercial product. RETENTION: the generation effect is among the most reliable findings in learning science — people remember what they produce far better than what they read. ERROR PROPAGATION: an AI-authored note that misreads a lecture becomes a false item drilled for months and installed permanently, whereas a student note that misreads it is caught by the AI on the spot and corrected while it still matters. For younger grades the AI can scaffold — supply a partial frame the student completes — but the student's hand should be on the notes from the earliest age possible.

**7. Isak's Objection, and Why It Should Become a Design Requirement**

The objection raised in the session: retention from AI use is worse than from books. Skimming for the answer, working all day and remembering little of it the next morning, versus remembering where on the page a passage sat.

This should not be argued away. It describes something real, and the mechanism is identifiable: AI makes it very easy to consume without producing. Reading a generated explanation feels like learning and largely is not. The tactile and spatial memory of a physical page is a genuine encoding advantage, and the effortlessness of asking is precisely what removes the effort that causes learning.

**The design answer is not less AI. It is refusing to let the student progress by consumption.**

| **Principle**         | **What it means in the product**                                                                                                                                                 |
|-----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Retrieval practice    | No unit closes until the student has written what they remember from memory, source closed. Free recall first, multiple choice second — never the reverse.                       |
| The generation effect | The student writes the notes and the summary. The AI responds to their work rather than producing work for them.                                                                 |
| Desirable difficulty  | The scheduler deliberately waits until recall is effortful. Easy review is wasted review.                                                                                        |
| No answer on demand   | The tutor asks before it tells. A student stuck on a problem gets a question, not a solution — the Socratic constraint, enforced in the system prompt and visible to the parent. |

> **ADDED — The paper hybrid — take Isak's point literally**
>
> Require a physical notebook. Free-recall exercises are handwritten, the student photographs the page, and the system reads and grades it against the record. This preserves the tactile and spatial encoding Isak described, keeps the screen out of the highest-value learning moment, and still produces a digital record the engine can schedule against. It also gives the family something real on a shelf at the end of the year, which matters more to homeschool parents than any dashboard.
>
> **ADDED — The textbook still belongs in the system**
>
> The session's own conclusion was that a textbook teaches by structure and AI teaches by response — a textbook is the story of a subject, AI is a conversation about that story. Design for both explicitly: each unit points at a stable written source the student reads on paper or in a fixed document, and the AI operates on top of it. Do not let the AI become the primary text.

**8. The AI Account Architecture — A Necessary Correction**

The session proposed that each student buy their own Claude subscription, so heavy users bear their own cost and the programme stays out of adjudicating usage. The goal is right. The mechanism is not available.

**Consumer AI accounts are not open to K-12 students**

- Anthropic requires all Claude users to be at least 18 years old to create and use an account.

- Under-18 users are not permitted even with parental consent, and accounts confirmed to belong to minors are disabled.

- App store age verification in some US states now blocks under-18 sign-in on mobile.

So a plan in which each student holds their own consumer account cannot work for the K-12 population, and building on one would leave student accounts at risk of suspension mid-year.

**The path that does work**

Anthropic publishes guidance for organizations whose products serve minors: the organization builds on the API and implements its own safeguards — age verification, content moderation and filtering, monitoring and reporting, and guidance for minors on safe use. That is the correct architecture here.

| **Element**        | **How it works**                                                                                                                                                                                                  |
|--------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Account holder     | Christos Homeschool holds the API access. Students never hold their own AI accounts.                                                                                                                              |
| Safety layer       | Ours to build: age gating, content boundaries, a constrained tutor persona, logging and parent visibility. A requirement, not an enhancement.                                                                     |
| Cost fairness      | Meter usage per student. Include a generous monthly allowance in tuition; bill overage at cost. This achieves the session's actual goal — heavy users pay more — without requiring an account minors cannot have. |
| Parental oversight | The parent is the responsible adult and can see conversation logs. Consumer accounts would have made this impossible.                                                                                             |

> *This reverses the cost assumption in the orientation document. AI cost returns to the programme's books, which makes metering and the usage allowance a pricing decision rather than a technical detail. Measure real per-student consumption during the pilot before setting the allowance.*

**9. The Interface**

Isak's question — what does the student actually see. The answer is five screens. Public-school AI platforms converge on dashboards, single sign-on, locked-down chat and teacher analytics because institutional compliance requires it. We are not bound by most of that, and copying it would discard the advantage.

**1.** Today — the queue. One new unit, the reviews now due, the recall exercise outstanding. Nothing else competes for attention.

**2.** Unit — the objective, the pointer to the source, and a launch link. The student leaves to read or watch, then returns.

**3.** Recall — the blank box, or the notebook upload. Written before anything else is offered.

**4.** Review — the scheduled items, one at a time, graded and fed back to the scheduler.

**5.** Parent view — the coverage map, retention over time, hours logged, and flags where something is slipping.

**What we should not copy**

- Locked-down chat. Constrained, open-ended dialogue with a tutor is the entire product. The constraint should be Socratic method and parent visibility, not a blocked text box.

- Teacher dashboards. There is no teacher. The parent is the mentor, and the view should be built for a parent who has four other things happening.

- Gamified mascots and progress confetti. The families we are addressing left conventional schooling partly to escape exactly that.

> **ADDED — Two screens are worth more than the other three**
>
> The recall screen and the parent coverage map are the product. Everything else is plumbing a dozen platforms already do adequately. If the build runs short on time, those two are where the remaining effort goes.

**10. Provider Agreements**

The session's proposal — approach providers, tell them plainly what we are doing, and offer to recommend them — is the right posture and worth doing early. Concretely, the ask is:

**a.** Permission for students to keep their own notes on the provider's content within our system, and for questions to be generated from those notes.

**b.** Confirmation that we may link and deep-link to their catalog.

**c.** Our commitment that every student holds a valid paid subscription — verified access, so the provider is paid for every viewing.

**d.** Our commitment never to store, redistribute or reconstruct their video, audio or transcripts.

What they receive: attribution, qualified referral traffic, and a demonstrated use case in the homeschool market. If a provider later builds the same thing themselves, that is a good outcome for students and costs us nothing we were going to earn anyway.

> **ADDED — Sequence the build so agreements are not on the critical path**
>
> Build and prove the retention engine on content we already own — the nineteen Renaissance Ministries modules — before any third-party pointer exists. That removes copyright from the critical path entirely for the first version, proves the engine on material we control, and means a slow or negative answer from a provider delays a feature rather than the project.

**11. Build Sequence**

| **Stage** | **What gets built**                                                                                                       | **Proves**                                             |
|-----------|---------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| A         | The nine-table data model, on owned content only. Manual unit entry, student-written notes, AI critique, FSRS scheduling. | That the core loop works and that students retain more |
| B         | Free-recall grading and the notebook photo path. Parent coverage view.                                                    | That production-gated progress is tolerable day to day |
| C         | Topic graph and the breadth-and-depth map over one subject.                                                               | That coverage can be visualised usefully               |
| D         | Third-party source pointers, once agreements exist. Verified-access checks.                                               | That the pointer model scales beyond our own corpus    |
| E         | Integration and transfer item generation. Lifetime-ledger export.                                                         | The deep end — and the long-term differentiator        |

> **ADDED — Instrument the engine from day one**
>
> Every review produces a data point about human memory on real material. Logged properly across a cohort and a year, that is a retention dataset almost nobody outside the flashcard companies holds — and it is exactly the evidence needed to claim honestly that this method works. Decide the outcome measures before the pilot starts rather than after, and write them down. The programme already runs pre-registered outcome classes elsewhere; the same discipline applies here, for the same reason.

**12. Open Questions**

| **Question**                                                                  | **Owner** | **Status**                          |
|-------------------------------------------------------------------------------|-----------|-------------------------------------|
| Student-written vs AI-written notes, and at what grade the transition happens | Marilyn   | Open; §6 recommends student-written |
| Which existing scope-and-sequence to adopt as the topic skeleton              | Marilyn   | Open                                |
| Daily review-time budget by grade band                                        | Marilyn   | Open                                |
| Metered AI allowance included in tuition, and overage rate                    | Thomas    | Open; needs pilot measurement       |
| Who builds it, on what stack, on what timeline                                | Isak      | Exploring                           |
| Provider agreements — who writes and sends them                               | Thomas    | Not started                         |
| Age verification and COPPA handling for under-13 students                     | Isak      | Not started; legal requirement      |
| Whether the lifetime ledger is exportable and student-owned                   | Thomas    | Open; recommended yes               |

**13. Risks**

| **Risk**                             | **Why it bites**                                                                | **Answer**                                                           |
|--------------------------------------|---------------------------------------------------------------------------------|----------------------------------------------------------------------|
| Review burnout                       | Items accumulate forever; the daily queue grows without bound                   | Time-boxed budget, item retirement, tunable retention target         |
| AI-authored error, drilled           | A wrong note becomes a wrong item reviewed for months and installed permanently | Student authors, AI critiques; spot-check items against sources      |
| Consumption masquerading as learning | The student reads AI output, feels taught, retains nothing                      | Progress gated on production, not on pages viewed                    |
| Scope explosion                      | Nine tables invites building a full learning management system                  | Stage A on owned content only; resist every feature outside the loop |
| Third-party dependency               | Providers change terms, price or catalog                                        | Owned content first; agreements early; no single source load-bearing |

*Sources: FSRS and SM-2 comparisons and the Anki 23.10 default change are from the Open Spaced Repetition project documentation and published benchmark summaries, gathered 31 July 2026. Claude age requirements and the guidance for organizations serving minors are from Anthropic's support documentation and published policy, same date. Terms of service for the third-party lecture catalogs have still not been read; §10 is a planning position, not a legal opinion.*
