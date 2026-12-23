# CHS Repository — Specification

**Decision of 23 December 2026. Registry matter, decided under PD-006.**

---

## Finding: what exists now

| Repository | Visibility | CHS content |
|---|---|---|
| `Hyperphysics-Institute/CPP` | **Public** | None |
| `Hyperphysics-Institute/RM` | Private | `CHS_christos_home_school/` — this module |
| Any `CHS` repository | **None publicly readable** | — |

CHS has a home for planning. It has no home for curriculum. The Nietzsche study
guide series (PA-NIET, eight lecture guides, drafted September 2026) is CHS
content already produced and should be located and placed.

---

## Decision: two repositories, not one

### 1. `Hyperphysics-Institute/CHS` — new, **private at creation**

The curriculum itself, and nothing else. No planning documents, no session
records, no material naming collaborators, no commercial analysis.

```
CHS/
  README.md
  LICENSE-OPEN.md          CC BY-NC-SA 4.0, full text
  LICENSE-ORIGINAL.md      ministry licence for original work
  SOURCE_REGISTER.md       every source: licence string, date verified, DERIVE | POINT ONLY
  ATTRIBUTION.md           the exact attribution strings, copied from source pages, with dates

  open/                    DERIVED from openly licensed sources. ShareAlike applies.
    physics/
      unit_0NN_<slug>/
        lesson_text.md
        questions.md
        ATTRIBUTION.txt    required; build fails without it

  original/                OURS. No ShareAlike.
    physics/
      unit_0NN_<slug>/
        objective.md
        cpp_overlay.md     carries status, falsifier, ledger link
        concrete.md        billiard-ball rendition + where the picture breaks
        mass.md
        moral_frame.md
        rubric.md
    historical_review/     the Napoleon and Nietzsche series live here

  map/
    curriculum_map.md      unit IDs, order, prerequisites — the spine
    pointers.md            correlation table: concept → where it appears in each text
    sources.lock           cited CPP paper IDs with version numbers (versioning job reads this)
```

### 2. `RM/CHS_christos_home_school/` — stays where it is, stays private

Planning, session records, philosophy drafts, role proposals, candid assessment.
Already populated; see `development/INDEX.md`.

### Why two

**The licensing protocol requires two licence trees.** `open/` carries
CC BY-NC-SA with ShareAlike; `original/` does not. RM has one `LICENSE` and one
`COPYRIGHT.md` at root governing everything in it. A subtree under different
terms inside that repository is legally workable and practically useless — the
entire point of the separation is that a reader can tell at a glance what governs
what, and a root licence contradicting a subtree destroys exactly that.

**RM is private by design; CHS is public by design.** RM holds the fellowship
essays, the counselling material, the medical testimony module. CHS is free
ministry output meant to be given away. Keeping the thing destined for
publication inside the repository that must never be published makes every
publication step a manual extraction, and every manual extraction is an
opportunity to publish something that should not have gone out.

**The privacy boundary must be structural, not remembered.** The planning folder
contains a role proposal naming a person who has not accepted the role, an
assessment of whether she can learn to program, and the discussion of her
religious affiliation and the resulting lane boundary. None of that can ever be
in a repository that becomes public. "Remember to delete `development/` before
going public" is a defect waiting to happen — the same reasoning that puts
attribution in the page template rather than in a checklist. A boundary enforced
by repository separation cannot be forgotten in year three by someone who was not
in these conversations.

---

## Visibility: private now, public at a gate

Private at creation. Public when **all five** of these are true, and not before:

1. **Licence verified per title.** Each source's licence read on its own page,
   exact string and date recorded in `SOURCE_REGISTER.md`. Every entry marked
   `DERIVE` or `POINT ONLY`, no third value. *(This is first because it has
   already been got wrong once: material in circulation describes OpenStax
   titles under terms their current pages do not state.)*

2. **Attribution is emitted, not remembered.** The page template writes the
   credit from each unit's source field, and the build fails for any file in
   `open/` lacking one.

3. **One complete unit exists** that meets the full standard end to end —
   objective, pointer, overlay with epistemic status, concrete rendition with its
   breaking point stated, mass component, assessment, rubric, attribution,
   version citations.

4. **The foundations chapter is settled.** Everything derived can go public
   before this; the foundations chapter cannot, because it states the PCD cycle
   and the di-bit migration rule is under revision. Write it last.

5. **Every CPP unit's ledger link resolves** to a current, public promotion
   ledger. PR7 clause 2 is open and B7 holds DM-1/2/3 — that is the honest
   presentation and is fine to publish, but the link has to work.

No publication of `open/`-derived material at all until (1) and (2) hold.

---

## Immediate actions

| # | Action | Owner |
|---|---|---|
| 1 | Create `Hyperphysics-Institute/CHS`, **private**, with the tree above and the two licence files | Isak |
| 2 | Build the attribution template and the build-fails-without-source check before there is content volume | Isak |
| 3 | Build the version-diff job: read `map/sources.lock`, diff against the CPP manifest daily, flag citing sections | Isak |
| 4 | Verify and record the OpenStax physics title licence strings in `SOURCE_REGISTER.md` | Thomas |
| 5 | Commit the CPP ↔ OpenStax mapping from `260930-curriculum_architecture.md` into `map/` | Isak |
| 6 | Locate the PA-NIET Nietzsche guides and place them under `original/historical_review/` | Isak |
| 7 | Open the review queue: "work and kinetic energy = space stress vector", flagged uncertain | Thomas |

---

## Standing note

Nothing in CHS is protected. The methods, the curriculum and the overlays may be
freely taken and improved. The single exception is CPP's **provenance** — the
promotion ledger, the adversarial panel, the defect record. Every CPP unit
carries its status, its falsifier and the ledger link so that the epistemic
record travels with the content. A copier who strips that is visibly stripping
something, and that is the only protection the programme needs.
