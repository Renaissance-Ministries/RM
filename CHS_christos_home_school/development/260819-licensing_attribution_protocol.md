**CHRISTOS HOMESCHOOL · MODULE CHS · PROTOCOL**

**Licensing, Attribution & Separation**

Operating protocol for CHS as free ministry output

*Renaissance Ministries / Hyperphysics Institute · Drafted 19 August 2026 · v1.0*

*Binding on all CHS material. Read before writing the first unit.*

**0. Standing Caution**

> **VERIFY FIRST — Confirm the licence on each title's own page before using it**
>
> OpenStax licensing has changed. Older preface pages and third-party mirrors still describe some titles as CC BY, while current OpenStax help documentation and live book pages describe the library as CC BY-NC-SA. This document was drafted after that discrepancy was found — by being wrong about it once.
>
> Before any title is used, open its own page on openstax.org, read the attribution footer at the bottom, and record the exact licence string and the date checked in the source register (§4). Do not rely on this document, on a search result, or on a mirror. Re-verify annually.
>
> Nothing in this protocol is legal advice. It is an operating discipline designed to keep the ministry inside the licences it relies on. A lawyer should review before first public release.

**1. The Three Commitments**

Everything in this protocol follows from three decisions already made. They are recorded here because the rules only make sense in light of them.

**1.** CHS is a gift. The program is distributed free of charge as ministry output under the Renaissance Ministries / Hyperphysics Institute 508(c)(1)(a) umbrella. Donations to the ministry are voluntary and are not payment for access.

**2.** CHS does not replace textbooks. It points at them and drives their purchase. No third-party textbook text is stored, mirrored, or reconstructed.

**3.** Copying is acceptable. The material may be freely taken and improved by others. What must travel with it is the epistemic record — see §7.

**2. The Two Licence Regimes**

CHS material falls under exactly one of two regimes, and every file must be unambiguously in one of them. This is the core of the protocol.

| **Regime** | **What it covers**                                                                                                                                                                                    | **Obligations**                                                                                                |
|------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| OPEN       | Anything derived from an openly licensed source — OpenStax lesson text converted into AI-presented material, questions generated from their content, restructured explanations that follow their text | Per-page attribution; NonCommercial; ShareAlike — the derivative goes out under the same licence as the source |
| ORIGINAL   | Written from scratch: CPP explanations, concrete/billiard-ball renditions, the moral frame, mass exercises, learning objectives, assessment rubrics, the curriculum map                               | Ours entirely. Licence chosen by the ministry, not dictated by anyone                                          |

**Why separate them when everything is free anyway**

Not to protect anything. To preserve a choice. Mixing is irreversible; separation is not. If ORIGINAL material is woven into OPEN material at the file level, ShareAlike may pull the whole thing under the source's licence permanently, and no future decision can undo it. Kept separate, every future option stays available at the cost of a folder convention.

> *The practical test: if someone asked tomorrow to relicense only the CPP overlay, could it be extracted cleanly? If the answer is no, the separation has already failed.*

**3. Repository Structure**

The separation is enforced by where files live, not by anyone remembering. Two top-level trees, and no file lives in both.

> CHS/
>
> LICENSE-OPEN.md \<- CC BY-NC-SA 4.0, full text
>
> LICENSE-ORIGINAL.md \<- ministry licence for original work
>
> SOURCE_REGISTER.md \<- every source, licence, date verified (§4)
>
> ATTRIBUTION.md \<- the exact strings to use (§5)
>
> open/ \<- DERIVED. ShareAlike applies.
>
> physics/
>
> unit_012_kinematics/
>
> lesson_text.md \<- converted from OpenStax
>
> questions.md \<- generated from that content
>
> ATTRIBUTION.txt \<- required, per unit
>
> original/ \<- OURS. No ShareAlike.
>
> physics/
>
> unit_012_kinematics/
>
> objective.md \<- written from scratch
>
> cpp_overlay.md \<- CPP account + epistemic status
>
> concrete.md \<- billiard-ball rendition
>
> mass.md \<- physical exercise
>
> moral_frame.md
>
> rubric.md
>
> map/ \<- ORIGINAL. The spine.
>
> curriculum_map.md \<- unit IDs, order, prerequisites
>
> pointers.md \<- correlation table (§6)

**Rules that make the structure hold**

- A unit is assembled at delivery time from both trees. It is never merged into a single stored file.

- Nothing in original/ may be a rewrite of something in open/. If a passage was produced by editing source text, it belongs in open/ regardless of how much was changed.

- Every unit folder in open/ carries its own ATTRIBUTION.txt naming the source, section, and licence.

- If authorship of a file is genuinely unclear, it goes in open/. The conservative placement is always the derived one.

- The curriculum map is ORIGINAL. A sequence of concepts is not owned by any publisher, and the map is the artifact that makes CHS textbook-agnostic.

**4. The Source Register**

One file, updated before any source is used. This is the document that proves diligence if the question is ever asked, and the thing that catches a licence change before it becomes a problem.

| **Source**         | **Edition** | **Licence**                           | **Verified** | **Use**                             |
|--------------------|-------------|---------------------------------------|--------------|-------------------------------------|
| OpenStax \[title\] | \[edition\] | \[exact string from the page footer\] | \[date\]     | DERIVE — converted into lesson text |
| Halliday & Resnick | \[edition\] | All rights reserved                   | \[date\]     | POINT ONLY — never stored           |
| Cooper, The Cell   | \[edition\] | All rights reserved                   | \[date\]     | POINT ONLY — never stored           |

- Only two values are permitted in the Use column: DERIVE or POINT ONLY.

- DERIVE requires an open licence whose exact string is recorded and whose terms permit adaptation.

- Everything else is POINT ONLY, no exceptions, regardless of how convenient an exception would be.

- Re-verify every source annually and record the new date. Licences change; ours did.

**5. Attribution**

Attribution is required on every page or digital equivalent that carries derived material — not once per project, not on an about page. Build it into the page template on day one. Retrofitting it across several hundred units is miserable and will be done badly.

**Where it must appear**

- Every student-facing screen displaying OpenStax-derived lesson text.

- Every printable or PDF page of the same.

- Every file in open/, in its ATTRIBUTION.txt.

- The repository root and the public site licence page.

**What it must contain**

- Credit to OpenStax by name.

- The book title.

- A link to the free version of the book.

- A statement of the licence under which the derived material is released.

> **IMPLEMENTATION — Make attribution automatic, not remembered**
>
> Attribution should be emitted by the page template from the unit's source metadata, so that displaying derived content without its credit is not something a person can forget to do.
>
> Concretely: each unit folder in open/ carries a source field; the renderer reads it and writes the footer. A unit in open/ with no source field fails to build. That turns a compliance obligation into a property of the system.
>
> OpenStax supplies a pre-formatted attribution string at the bottom of every page of their online books and PDFs. Copy the exact string for the specific title rather than composing one — and store it in ATTRIBUTION.md alongside the date it was copied.

**6. The Pointer Discipline**

This is what keeps every commercial textbook out of the licence question entirely. A pointer is a reference. A reference is not reproduction.

**Permitted**

- "Read §5.3" — a chapter and section reference.

- "Work problems 12–18" — an assignment by number.

- A correlation table listing where a concept appears across several textbooks.

- A one-line statement of what the section is about, written from the concept, not from the text.

**Forbidden, without exception**

- Storing, mirroring, or caching any part of a commercial textbook.

- Stripping DRM from any ebook. This is a separate violation from copyright infringement and carries its own penalties.

- Chapter summaries that convey the substance of the original or could substitute for reading it.

- Paraphrases that follow the source's structure closely enough to reconstruct it.

- Reproducing problem text. A problem may be assigned by number; its wording is not ours to publish.

- Generating "summaries" of a commercial text from an AI's recollection of it. Both a derivative-work risk and unreliable in fact.

> **ARCHITECTURE — Anchor units to concepts, not to books**
>
> Each unit is defined by an original learning objective. Pointers hang off the objective and list where that concept appears in every text we have mapped — Halliday and Resnick, OpenStax, Cooper, whatever else.
>
> A family uses whatever book they own. If a publisher declines, changes terms, or issues a new edition, one column of the correlation table is updated and nothing else breaks.
>
> This is what makes CHS textbook-agnostic, and it is a stronger position than any single publisher alliance could deliver.

**7. The Only Thing That Must Travel**

The ministry has decided not to protect its methods or material. One thing is different, and it is not intellectual property.

What makes Conscious Point Physics credible is not its content but its provenance: the promotion-requirement ledger, the adversarial review panel, the defect record, and a founder who holds finished papers over a single unverified clause. Strip that and CPP becomes indistinguishable from the many free-floating alternative-physics claims that deserve dismissal — which would damage the long-term aim far more than any amount of copying.

**Therefore, binding on every CPP unit**

- The unit states the current status of the claim it presents.

- It states what would falsify the claim.

- It links to the public ledger and the published papers.

- It presents CPP at the confidence the ledger assigns — never higher.

> *A copier who strips this is visibly stripping something, and anyone comparing the two versions sees which is honest. That is the only protection worth having, and it grows stronger the more widely the material is copied.*

**8. NonCommercial — Staying Inside the Line**

The restriction attaches to the use, not to the entity. Being a church does not by itself make a use noncommercial, and a nonprofit can make commercial use of something. The following keep CHS clearly inside the line.

| **Practice**                                                                 | **Status**                                              |
|------------------------------------------------------------------------------|---------------------------------------------------------|
| Free access to all CHS material, no account purchase required                | Required                                                |
| Voluntary donations to the ministry, with no link to access                  | Permitted — donations must not function as a price      |
| No paywall, no tiering, no "premium" version of derived material             | Required                                                |
| No advertising sold against pages carrying derived material                  | Required                                                |
| No bundling of CHS with any paid product or service                          | Required                                                |
| Printing at cost for families who want paper                                 | Permitted — at cost, not at margin                      |
| Charging for a live class, coaching, or consulting built on derived material | DO NOT — re-examine first                               |
| Any future decision to charge for access                                     | DO NOT without re-reading the licence and taking advice |

If a paid offering is ever contemplated, the ORIGINAL tree is the part that could support it, because it carries no NonCommercial restriction. That is the option the separation in §3 exists to preserve.

**9. Publisher Relations**

Under this protocol no permission is required from any publisher. That is precisely what gives the ministry standing to ask for one later.

**1.** Build first. Ship a working program that requires and drives purchases of the pointed-at texts.

**2.** Approach OpenStax first through their content-reuse process. A free program driving students to their free books is close to their stated mission, and they are the most likely yes.

**3.** Approach commercial publishers only with evidence — verified purchases driven, students enrolled, nothing of theirs stored.

**4.** Expect silence from large houses. A free homeschool ministry is a small opportunity to them, and no answer costs nothing because the protocol never depended on a yes.

**10. Compliance Checklist**

Run before each public release.

| **Check**                                                      | **Pass condition**    |
|----------------------------------------------------------------|-----------------------|
| Every source in the register has a verified licence and a date | No blanks             |
| Every register entry is marked DERIVE or POINT ONLY            | No third value        |
| No commercial textbook text exists anywhere in the repository  | Search confirms       |
| Every file in open/ has an ATTRIBUTION.txt                     | Build fails otherwise |
| Every rendered page with derived content shows attribution     | Template-enforced     |
| No file in original/ is a rewrite of source text               | Spot-audit            |
| Every CPP unit carries status, falsifier, and ledger link      | No exceptions         |
| Access is free; no paywall, tiering, or bundling               | Confirmed             |
| Licences re-verified within the last twelve months             | Dates current         |

**11. Open Items**

| **Item**                                                    | **Owner** | **Status**                                      |
|-------------------------------------------------------------|-----------|-------------------------------------------------|
| Confirm the exact licence of each OpenStax title to be used | Thomas    | BLOCKING — do before Unit 1                     |
| Choose the licence for the ORIGINAL tree                    | Thomas    | Open; a permissive licence fits the gift intent |
| Legal review before first public release                    | Thomas    | Not started                                     |
| Build attribution into the page template                    | Isak      | Not started — do before content volume          |
| Populate the source register                                | Marilyn   | Not started                                     |
| Set the annual re-verification date                         | Thomas    | Not started                                     |

*Licence descriptions here reflect OpenStax documentation as read on 19 August 2026, when the library was described as CC BY-NC-SA with a commercial-use request process. Because that description conflicts with older material still in circulation, §0 requires per-title verification rather than reliance on this document. This protocol is an operating discipline, not legal advice.*
