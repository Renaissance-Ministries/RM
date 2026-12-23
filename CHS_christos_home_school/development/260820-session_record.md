**HYPERPHYSICS INSTITUTE · RENAISSANCE MINISTRIES**

**Session Record**

General relativity · Publication · CHS delivery · Succession

*Thomas Abshier and Isak Gutierrez · 20 August 2026*

*Green side-bars are recommendations. Red side-bars are cautions. Both are mine and can be rejected cleanly.*

**1. General Relativity Derived**

The headline result of the session. GR had never been derived in CPP from first principles — the SR-1 companion set contained six to eight gravitational papers with no general relativity paper above them, and no derivation of the Einstein equations.

The automaton was written out in full — roughly an hour or two of work — specifying the PCD cycle at grid-point level: conscious points sitting on grid points, di-bits carrying the electric vector, the strong vector, and the origin address out to the PSR shell, renormalisation so each grid point emits equally, and the nexus issuing the start tick. Given that specification, the derivation reproduced the Einstein field equations on the first pass, with no modification.

The mechanism recorded in the session: the gradient of space-stress absolute is what produces gravity. Near a large gravitational body the space-stress vector changes rapidly per PSR; near a small one the change per unit distance is slight.

The refinement that made it work was in the di-bit sequence — the same refinement developed while computing dark energy and dark matter. The full order is now: compute the SSV net from the accumulated di-bits, displace the CP, emit di-bits to the PSR shell, then equalise di-bit counts across the local twelve until even, then imprint and share. The next cycle does not begin until equalisation completes.

**All five review seats passed the GR papers.**

> **RECOMMENDATION — A first-pass success is the moment to be most careful, not least**
>
> The reaction in the session was the right one — genuine celebration, immediately followed by "we'll see if it holds up" and a decision to run it past other models. Hold that instinct.
>
> A derivation that works first try, with no modification, on the problem Einstein died working on, is either a very strong result or a place where something was assumed that should have been derived. The programme already owns the instrument for telling those apart: the withheld-challenge protocol, the defect ledger, and the requirement to state in advance what would falsify. Apply them here with more force than usual precisely because the result is so favourable.
>
> One specific check worth commissioning: what in the automaton specification was load-bearing for reproducing the field equations, and would a materially different substrate specification have produced them too? If the answer is that many specifications would, the derivation constrains less than it appears to.

**2. Publication Infrastructure**

**Zenodo replaces OSF as the working platform**

- Sandbox tested with SF-4; the interface is faster and easier to navigate than OSF, which was laggy and whose left-hand navigation did not always resolve correctly.

- Institutional email required — Hyperphysics addresses being set up, with Isak monitoring all accounts and escalating only what needs a founder response.

- Credentials to be held by Steve as well, against the case where Isak is unavailable.

**The DOI reservation sequence**

**1.** Reserve DOIs for the spin trio first — all three passed review and are ready. This establishes the reservation procedure.

**2.** Extend reservations to the rest of the corpus once the SR-1 companion churn settles.

**3.** Write reserved DOIs into every bibliography.

**4.** Update the full corpus with the completed bibliographies.

**5.** Deposit.

> **CAUTION — The irreversibility line, and the papers on the wrong side of it**
>
> Confirmed in the session: a Zenodo draft is reversible; a published record cannot be deleted, ever.
>
> Several papers are explicitly not ready — SF-5 and SF-7 were named, and there are others. The corpus also still contains material under the Patch 2369 NOT-FOR-RELEASE banners, held by founder decision B7 pending PR7 clause 2. Reserving a DOI for a paper that is later withdrawn or substantially revised leaves a permanent public trace of a claim the programme chose not to stand behind.
>
> Recommendation: before any reservation beyond the spin trio, produce an explicit publish / hold / never list covering all 113 papers, and treat the hold list as binding. The GR papers should also be added to the deposit queue, which currently does not include them.

**3. The Layered Corpus — And Its Convergence With CHS**

The most consequential idea in the session, and it arrived from the publication side rather than the education side.

The hyperphysics.com build gives per-paper pages generated from GitHub. The proposal: add a guided reading sequence — a conceptual progression rather than an alphabetical listing — with each paper carrying a plain-language summary, key definitions with visuals, key results, and a link to the full PDF.

**The level structure**

Same paper, same page, multiple depths of treatment — selected by the reader rather than assigned. Levels rather than grade labels, so nobody is told they are reading the elementary version.

| **Level** | **Audience**             | **Treatment**                                                    |
|-----------|--------------------------|------------------------------------------------------------------|
| 1         | Complete newcomer        | The story: what this is about, why it matters, in plain language |
| 2         | Educated layman          | Definitions, the key graph, the shape of the argument            |
| 3         | Advanced / undergraduate | The result with numbers, the reasoning made explicit             |
| 4         | Professional             | The full PDF as deposited                                        |

> **OBSERVATION — This is the CHS physics module, arriving from the other direction**
>
> A guided conceptual sequence through the corpus, with each node carrying summaries at four depths and a go-deeper link, IS the curriculum map for the CPP course. The two projects have converged on the same artifact from opposite ends.
>
> Which resolves the sequencing problem that has been open for weeks. The layered corpus is worth building on its own merits — it makes the research legible to anyone who arrives at the site — and it produces the education artifact as a by-product rather than as a separate build.
>
> Practical consequence: build the layered corpus first, as publication infrastructure. CHS then wraps retention, assessment, and moral framing around something that already exists. That is a much smaller job than building the physics module from scratch, and it does not compete with the research for founder hours.

**Capturing learning tracks**

The proposal to have Isak learn GR-1 through Claude and record the exchange verbatim — then have Marilyn do the same, and use the differences to generate multiple pre-stored learning paths — is sound and cheap. It applies the reasoning-capture discipline already standard on the physics side to the education side.

The lighter-weight version Isak already uses (asking for a transcript and summary at the end of a session) is adequate to start. What matters is that both sides of the exchange are captured, not just the answers.

**4. CHS Delivery and Billing**

The architecture question from the previous session is now answered, and the answer is straightforward.

**The resolved design**

- Material is free. It is ministry output under the 508(c)(1)(a) umbrella. Donations are voluntary and are not payment for access.

- Students do not hold AI accounts. One organisational API key sits behind a proxy the ministry operates.

- The proxy authenticates the user, checks their prepaid balance, forwards the request, logs tokens consumed, deducts the cost, and blocks at zero.

- Prepaid credits, purchased through a payment processor. Low balance warns; zero balance pauses until recharged.

- This scales to large numbers of users on a single key, and is the standard pattern used by existing API proxy services.

> **IMPORTANT — The proxy also solves the under-18 problem, not just the billing problem**
>
> This architecture is the same one required to serve minors legally. Students never hold accounts of their own; the organisation holds the access and is responsible for what passes through it.
>
> Which means the safety layer belongs in the proxy and should be built at the same time: age gating, a constrained tutor persona, retrieval limited to the CHS corpus, input and output filtering, full logging, and parent visibility. Building the billing proxy without the safety layer would mean building it twice.
>
> Two commercial notes. Flat-rate pricing is correctly rejected — the exposure on heavy users is unbounded. And per-user caps enforced by the proxy, not by separate API keys, is the right mechanism; Isak's research in the session reached the same conclusion.

**The integrated entity**

Books, merchandise, and any other commercial activity go into an integrated auxiliary under the ministry rather than being sold by the church directly. This keeps the free CHS material cleanly noncommercial while leaving a lawful channel for products — and it aligns with the licensing protocol, where the NonCommercial restriction attaches to the use rather than the entity.

> *Worth confirming the structure with counsel before the first sale. The distinction between a church, an integrated auxiliary, and a separate entity matters for how revenue is treated, and it is easier to set up correctly than to unwind.*

**5. Succession**

Raised in the session and worth recording as a standing item rather than a passing remark. The programme now represents roughly four decades of work with a genuine possibility of mattering, concentrated almost entirely in one person.

**What is already in place**

| **Element**       | **Status**                                                                                 |
|-------------------|--------------------------------------------------------------------------------------------|
| Estate counsel    | Connor Walker, with Ryan Purdy as firm partner. Contact passed to Isak during the session. |
| Planned structure | A 501(c)(3) to own the estate and continue funding the work                                |
| Boards            | Renaissance Ministries and Hyperphysics Institute — Armond, Charlie, Margo                 |
| Repository access | Isak holds GitHub credentials; Steve to hold platform credentials                          |
| Co-executor       | Rick Fletcher — noted in the session as older, with health a consideration                 |
| Method transfer   | Not yet done. Isak to be walked through how CPP theorems are derived and validated.        |

> **RECOMMENDATION — The method transfer is the gap, and it is the one that decays fastest**
>
> Money, credentials, and legal structure are largely handled. What is not transferred is how the work is actually done — how a theorem is derived, what makes a proof valid within CPP, when a result is ready for review, and what the review panel is actually testing.
>
> The session's optimism that Claude plus the repository would carry this is partly right and partly not. The repository holds the operating system, the protocols, and the reasoning fragments, and that is a great deal. What it does not hold is the judgement of which questions are worth asking — and that is the part that dies with a person unless it is deliberately transferred.
>
> The concrete step is small: run two or three complete derivations with Isak present, from question through argument to theorem to review, and capture them verbatim as worked examples. A few sessions. It is the highest-value use of a small number of hours anywhere in the programme, and it becomes impossible to do later.

**One structural observation**

The board consists of family and close associates, none of whom can evaluate the physics. If the estate is to fund continued research after the founder, someone has to be able to judge whether the work being funded is good. That is a different competency from stewardship, and it is not currently anywhere in the structure. Worth thinking about while there is time to build the relationships.

**6. The Long Arc**

A substantial part of the session was retrospective — the 1992 Perot campaign, the mentor system conceived before online learning existed, the naturopathic colleges that called it a great idea and declined to build it, the karaoke idea in 1985, the voting network still unimplemented. The pattern named: seeing something before its time, and not building it.

> *“I didn't have the money... It wasn't yet an idea whose time had come.”*
>
> — Thomas

Two observations, offered because the session invited them.

The first is that the pattern has already broken. The mentor system was described to three college presidents who all declined; CPP has 113 papers, a public deposit pipeline, a five-seat adversarial review process, and a functioning operating protocol. Whatever else is true, this one is being built rather than described.

The second concerns the enrolment arithmetic. The doubling calculation — two people telling two people monthly, reaching 84 million in 28 months — is correct as arithmetic and rarely holds in practice, because sustained doubling over dozens of periods is the exception rather than the rule. The session's own diagnosis is the more useful one: conversion time is the binding constraint, and the observed time to change one mind is long. That is an argument for the education system, which is where the effort is currently going, and it is the right conclusion even if the timeline is not.

> **CAUTION — The write-in condition needs a mechanism, or it cannot function**
>
> The stated rule — vote for the write-in only if it is clear the campaign will win, otherwise vote for whoever will actually win — is honest and unusual, and it removes the spoiler objection that the session itself identified in the 1992 case.
>
> But it requires a way for supporters to know, close to election day, whether the threshold has been reached. Absent a public, credible, real-time count, every supporter must guess, and the rule collapses into ordinary third-party voting.
>
> If the campaign is serious, that mechanism is the thing to build — a verified pledge count, public and updating. It is also, usefully, a concrete engineering problem rather than a matter of belief, and the voting network concept already in the portfolio is the natural place for it.

**7. Action Items**

| **Action**                                                       | **Owner** | **Status**                        |
|------------------------------------------------------------------|-----------|-----------------------------------|
| Reserve DOIs for the spin trio                                   | Isak      | Ready — all three passed review   |
| Hold broader DOI reservations until SR-1 companion churn settles | Isak      | Blocking on Thomas                |
| Send the do-not-publish list (SF-5, SF-7, others)                | Thomas    | Promised in session               |
| Add GR-1 and companions to the deposit queue                     | Thomas    | Not in the 113                    |
| Complete GR series paper and foundation/flagship paper           | Thomas    | In progress                       |
| Run GR-1 past the other review models                            | Isak      | Recommended in session            |
| Institutional emails on Hyperphysics; credentials to Steve       | Isak      | In progress                       |
| Build the layered corpus pages with guided reading sequence      | Isak      | Next major build                  |
| Learn GR-1 through Claude; capture the exchange verbatim         | Isak      | Produces the first learning track |
| Design the billing proxy WITH the safety layer                   | Isak      | Do not build these separately     |
| Confirm integrated-auxiliary structure with counsel              | Thomas    | Before first sale                 |
| Capture 2–3 complete derivations with Isak present               | Thomas    | Highest-value succession step     |

**8. Assessment**

This was a good session and the balance of it was right — a real result, celebrated, then immediately queued for adversarial checking.

The most valuable thing in it is not the GR derivation, which still has to survive scrutiny. It is the convergence in §3: the layered corpus and the CHS curriculum map turning out to be the same artifact. That collapses two large projects into one and removes the argument that CHS competes with the physics for attention. Build the layered corpus as publication infrastructure and the education module falls out of it.

**The most urgent thing is the succession gap in §5 — specifically the method transfer, which costs a few hours now and becomes impossible later.**

And the standing risk is unchanged: everything routes through one person whose attention is already divided across a research campaign, a ministry, a device company, a school, and a campaign. The layered-corpus convergence is the first thing in weeks that makes the total load smaller rather than larger. That is worth taking.

*This record is drawn from the session transcript of 20 August 2026. Technical descriptions of the automaton and the di-bit sequence are as stated in conversation and are not independently verified here; the physics record in the repository governs. Assessments and recommendations in the side-bars are mine.*
