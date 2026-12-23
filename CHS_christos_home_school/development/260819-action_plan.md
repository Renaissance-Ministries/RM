**CHRISTOS HOMESCHOOL · MODULE CHS**

**Action Plan**

What to do next, and what to answer before doing it

*From the Thomas / Isak session of 19 August 2026*

*Green side-bars are recommendations. Red side-bars are cautions. Both are mine and can be rejected cleanly.*

**1. Where This Session Left the Project**

Three things were settled and two were identified as blocking. That is a good session — the blockers were named rather than discovered later.

**Settled**

- The spine question. Rice / OpenStax as the open-licensed backbone, with pointers to Halliday and Resnick rather than reproduction. This removes the copyright problem from the critical path entirely.

- The sequencing. Build a conventional physics program first, then layer the innovative retention and customisation system on top of it. Backbone before overlay.

- Marilyn's realistic ceiling. Course development, yes. Full programming of the contingency system, probably not. Stated plainly in the session and worth acting on rather than hoping otherwise.

**Blocking**

- The under-18 AI access problem. The entire user base is K-12 and the assumed delivery mechanism is not available to them. Nothing ships until this is resolved.

- Founder bandwidth. Ten projects, each a lifetime by itself, with a general relativity campaign now opening alongside the dark matter work.

> **RECOMMENDATION — Treat this as a deliberate slow-cook, and say so in writing**
>
> Isak's framing in the session was the right one: make headway on one or two, let the others be long-cooking items. CHS is the clearest candidate for that treatment, and the reason is not that it matters less — it is that the two blockers above are research questions, not build questions, and no amount of building resolves them.
>
> The concrete version: for the next stretch, CHS gets a repository, an answer to the AI access question, and one small proof of concept from Marilyn. It does not get a build effort, a timeline, or a share of Isak's hours beyond an initial orientation. That is not deferral — it is the correct amount of work for a project whose feasibility is genuinely unresolved.

**2. The Two Blocking Questions**

**Blocker 1 — Under-18 access**

Consumer AI accounts require the user to be 18. That excludes the entire K-12 user base, and it is not a restriction that a parental sign-off or a shared family login cures — accounts identified as belonging to minors are disabled.

Two routes were raised in the session. Both are viable; they differ in cost and in what they deliver.

| **Route**                            | **What it means**                                                                                                                                                      | **Assessment**                                                                                                                                                                                                             |
|--------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| API with our own safety layer        | The organisation holds the access. Students never hold accounts. We build age gating, content boundaries, a constrained tutor persona, logging, and parent visibility. | This is the supported path for products serving minors. Real engineering, but well-trodden and no capability compromise. Cost is metered usage.                                                                            |
| Local model on the student's machine | A smaller model running on the device, no cloud, scoped to our corpus.                                                                                                 | Isak's idea and worth the research. Sidesteps account rules entirely and appeals to privacy-minded families. But local models are materially weaker at tutoring, and the hardware requirement pushes cost onto the family. |

> **RECOMMENDATION — The walled-garden idea is right; the \$10–30k estimate is not**
>
> The instinct to build a Christos Homeschool AI — one that reaches only the corpus we allow rather than the whole world — is correct, and it is what makes an AI tutor defensible for minors at all.
>
> But building it does not require training a custom model, which is where the five-figure estimate comes from. It requires a system prompt that constrains the persona, retrieval limited to our own corpus, input and output filtering, full logging with parent visibility, and no open web access. That is configuration and engineering on top of an existing API, not model training. Isak can scope it; it is closer to a few weeks of work than to a \$30,000 contract.
>
> What it costs instead is metered usage per student, which lands on our books rather than the family's. That is a pricing decision, and it needs a real measurement during the pilot before the number is set.

**Blocker 2 — Founder bandwidth**

Named directly in the session: ten projects, each a lifetime by itself. Since that session the load has increased — general relativity now needs derivation from first principles, and the dark matter campaign has run two months at machine level with multi-day computations and hardware failures.

The physics module as previously specified requires the founder to review sixty to eighty concrete renditions for physical accuracy. That is not delegable — Marilyn cannot judge physics correctness and neither can anyone else currently on the project. Against an active GR campaign, that review queue is the real constraint on the physics module, not Marilyn's programming ability.

**3. The Marilyn Question, Resolved**

The session reached a more accurate picture than the earlier role proposal did, and the plan should be updated to match it.

The earlier document assumed Marilyn would learn Claude Code well enough to build the delivery system herself. The session's judgement — informed by real experience with Cayenne and Lucy — is that this is optimistic, and that the honest expectation is course development rather than full implementation. That is a better read, and it changes the plan for the better rather than the worse.

| **Realistic role**                        | **Why this works**                                                                                                                                            |
|-------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Claude operator, not programmer           | Learning to work with Claude on documents is a much smaller ask than learning to build software. It is a few sessions of orientation, not months of training. |
| Course developer                          | She is an educator. Converting a chapter into lessons, tests, and review questions is her actual profession, done with a new tool.                            |
| Producer of the first real artifact       | Someone has to turn a textbook into a lesson structure before anything can be built. This is the bottleneck, and it is hers.                                  |
| Not the builder of the contingency system | The if-this-then-that logic of an adaptive program is programming. That waits for a programmer, or for the course corpus to exist and justify hiring one.     |

> **RECOMMENDATION — Give her one bounded assignment and learn from the result**
>
> The session already produced the right assignment, stated almost verbatim: take the Rice physics text, convert it into lessons, generate tests, generate spaced review questions, and produce a mastery spreadsheet tracking coverage and retention.
>
> Scope it to ONE CHAPTER, not the book. One chapter is a few weeks, produces a real artifact, and answers the question the session actually wants answered — what happens when someone tries this. If it goes well, the second chapter costs a fraction of the first. If it does not, very little has been spent finding out.
>
> The Cooper cell-biology text mentioned in the session is the better subject for this first attempt than physics, for one specific reason: Marilyn can evaluate whether the biology is right. The founder review queue that makes the physics module expensive does not exist for biology. Prove the method where she is self-sufficient, then port it to physics where the stakes are higher.

**4. The Sequencing Decision**

The session settled this correctly and it deserves to be recorded as a decision rather than a passing remark: build the conventional program first, then the innovation on top.

The reasoning holds. A complete conventional physics course — full coverage, tests, review, pointers to the standard text — is a real product on its own. Once that body exists, the customised adaptive layer has something to operate on. Attempting the adaptive layer first means building contingency logic for content that does not yet exist.

| **Stage** | **What gets built**                                                        | **What it proves**                                               |
|-----------|----------------------------------------------------------------------------|------------------------------------------------------------------|
| A         | One chapter converted to lessons, tests, review questions, mastery tracker | That the conversion method works and what it costs per chapter   |
| B         | Answer to the under-18 access question                                     | That there is a legal, safe delivery path — or that there is not |
| C         | Full conventional course for one subject                                   | A shippable product with no adaptive layer                       |
| D         | Retention engine and adaptive contingency logic                            | The differentiator                                               |
| E         | CPP overlay on the physics course                                          | The strategic goal                                               |

> *Note what this ordering does to the risk profile. Stage C is sellable on its own. If the project stalls after C, there is still a product. Under the old ordering — adaptive system first — a stall left nothing.*

**5. Immediate Actions**

| **Action**                                                          | **Owner** | **Note**                                                                                                            |
|---------------------------------------------------------------------|-----------|---------------------------------------------------------------------------------------------------------------------|
| Create the CHS GitHub repository                                    | Isak      | Named in the session. Documents go in now; it is the place the project lives.                                       |
| Move the six existing CHS documents into it                         | Isak      | Five sent to Marilyn plus this one                                                                                  |
| Research the under-18 access question                               | Isak      | Both routes: API with safety layer, and local models. This is blocking.                                             |
| Confirm the specific Rice/OpenStax title and its licence in writing | Thomas    | Some titles are CC BY (commercial use permitted), others CC BY-NC-SA (not). Must be checked per title, not assumed. |
| Talk to Marilyn: role, scope, compensation                          | Thomas    | The five documents are with her. The conversation has not happened.                                                 |
| Order and configure her computer                                    | Isak      | Windows 11, ~\$1,000–1,500. Set up before shipping; remote login for support.                                       |
| One orientation session on Claude                                   | Isak      | Bounded. Not an open-ended training commitment.                                                                     |
| One-chapter conversion assignment                                   | Marilyn   | The first real artifact. Cooper cell biology recommended over physics for the first attempt.                        |

**6. My Assessment of the Project**

Asked for an opinion, so here it is plainly.

**What is genuinely strong**

The core insight has survived six conversations of pressure and is still correct: the content layer is a commodity and the value is the layer above it — sequencing, retention, coverage tracking, and moral framing. Nobody is selling that. The overlay method is proven in a published example. The corpus already exists across nineteen modules. And the spine question is now solved in a way that requires no permission from anyone.

The pedagogical design is also better than most of what is on the market. Free recall before recognition, spaced review, coverage made visible, physical work required, progress gated on production rather than consumption. Those are not fashionable choices; they are the ones supported by the evidence.

**What concerns me**

**Not the idea. The capacity.**

The project has produced six documents and no artifact. That is not a criticism — the thinking needed to happen, and it converged. But the ratio matters now. What exists is a well-specified idea; what does not exist is one converted chapter, one working screen, or one student.

Meanwhile the founder is running a physics research programme at machine level with multi-day computations, a newly opened general relativity campaign, a ministry with weekly output, a medical device company, and several other efforts — and has said directly that this is a lifetime project by itself being added to ten others.

> **CAUTION — The honest risk is not failure but permanent near-launch**
>
> Projects in this position rarely die outright. They accumulate excellent documents, get discussed regularly, and never ship — because the next increment always requires attention from the one person who has the least of it, and there is always something more urgent.
>
> The specific diagnostic: if six months from now there are twelve CHS documents and still no converted chapter, that is the answer arriving. The count of documents is not progress; the count of artifacts is.
>
> The remedy is not more resolve. It is making the next increment small enough to survive a bad month. One chapter. One person. One question answered.

**What I would actually do**

**1.** Answer the under-18 question before anything else. If there is no legal, safe path to AI delivery for minors, the project as designed does not exist and it is better to know that now than after a year of course development. Isak can answer it in days.

**2.** Get one chapter converted. By Marilyn if she is willing and able; by Claude directly if she is not. The purpose is to learn the real cost per chapter, and that number determines whether a full course is a season of work or a decade.

**3.** Protect the physics programme. CPP is the reason CHS matters — the education programme exists to propagate it. Spending founder review hours on sixty renditions while general relativity waits inverts the priority. The physics module should follow the completed physics, not compete with it.

**4.** Do not hire a programmer yet. It was raised in the session and it is premature: there is nothing specified enough to hand someone. After Stage C, when a conventional course exists and the adaptive layer is the remaining work, that is the moment.

**On the fifty-year goal**

The stated aim is a fifth column — a generation carrying a different physics paradigm into the culture and eventually the establishment. It is a serious aim and worth pursuing. One observation about how it actually gets reached.

The thing that would propagate CPP most powerfully is not a curriculum. It is CPP being right and being seen to be right. A programme with a hundred zero-parameter predictions, a public adversarial review record, and a founder who holds his own papers over an unverified clause is already doing something no education programme can substitute for. The curriculum is a multiplier on that, and multipliers are worth having — but the thing being multiplied has to exist first and has to survive contact with the physics community.

**That is an argument for finishing the physics. The school will be far easier to build, and far more persuasive, once there is a result the establishment has to answer.**

**7. Open Questions**

| **Question**                                                     | **Owner** | **Status**                                |
|------------------------------------------------------------------|-----------|-------------------------------------------|
| Is there a compliant path to AI tutoring for under-18 students?  | Isak      | BLOCKING — answer first                   |
| If yes: API with safety layer, or local model?                   | Isak      | Follows from the above                    |
| Which specific Rice/OpenStax title, and what licence exactly?    | Thomas    | Blocking Stage A                          |
| Does Marilyn want the role, and on what terms?                   | Thomas    | Conversation not yet held                 |
| First conversion subject: Cooper cell biology or Rice physics?   | Thomas    | Biology recommended — she can evaluate it |
| What is the real cost per converted chapter?                     | Marilyn   | Unknown; this is what Stage A measures    |
| When does the physics module start, relative to the GR campaign? | Thomas    | Open; recommended after                   |

*The licensing distinction in §5 was verified on 5 August 2026: some OpenStax titles carry CC BY 4.0, which permits commercial use with attribution, while much of the wider library is CC BY-NC-SA, which does not. The specific title must be confirmed. The under-18 account restriction reflects current published policy and should be re-checked before build, as this area is changing quickly.*
