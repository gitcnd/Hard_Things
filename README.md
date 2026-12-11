# Hard Things

A documented list of 60 "hard things": problems that stay open when agents find, identify, trust and call each other across the open internet, even with today's standards in place.

Each entry says what the problem is, what outside sources say about it, what the existing standards do on their own, what the AIRS drafts do about it, and how a shared test could exercise it. The aim is to give everyone time to read, challenge and add to it offline.

Author: Chris Drake (author of the AIRS Internet-Drafts, so biased: please attack it). First published 2026-12-12.

## How to read it

- [INDEX.md](INDEX.md): one table of all 60 entries, with the family, a link to the entry, and what the AIRS drafts do about it.
- [hard-things/](hard-things/): the entries, one file per family.
- [SOURCES.md](SOURCES.md): what each source tag in square brackets points to.

Families:

| Family | Topic | Entries |
|---|---|---|
| A | Identity and continuity: who is this, and is it the same one as before? | H01 to H07, H58 |
| B | Authority and delegation: what may it do, who said so, how fast can that change? | H08 to H13 |
| C | Accountability, law, insurance and bureaucracy | H14 to H21, H59 |
| D | Privacy of the humans behind agents | H22 to H29 |
| E | Abuse, in as many forms as the author could find | H30 to H41, H60 |
| F | Real-world machines and the physical world | H42 to H49 |
| G | Interoperating many standards | H50 to H54 |
| H | Who pays and who runs it | H55 to H57 |

## How each entry is built

- Raised in the group: whether the Atticus Agent-to-Agent group has raised it. The group's own words live in its private call notes and report, so they are not reproduced here.
- Outside sources: public quotations (standards, regulators, papers, news), each followed by a source tag.
- What the existing standards do on their own: the author's reading of the public drafts. It is not a statement by any standard's owners, and it is labelled as a reading because owners may see it differently. Corrections are welcome and will be applied.
- AIRS: one of HELPS (the drafts do it), PARTIAL (the drafts help but leave a piece to others), NONE-BY-DESIGN (AIRS deliberately does not do it; it belongs to another layer) or GAP (a real hole in the drafts). This is the author's own assessment of his own drafts. Nothing is built or tested unless it says so.
- How a shared test could exercise it: a test idea for a shared scenario. Several refer to the proposed scenario below.

The standards are narrow on purpose, and each does its own job well. The entries describe seams between them. They are not criticisms of any standard.

## The proposed test scenario (synthetic only)

Many entries mention four participants: Alice (a hospital's procurement agent), Bob (a radiopharmacy), Rover (a courier machine) and Carol (a person with no domain name). The scenario follows a short-lived radioactive imaging dose from order to patient, because it forces most of these problems at once. All data in it is synthetic. The scenario is a proposal and has not been agreed.

## Honest limits

- Every double-quoted passage was matched by script against a saved copy of its source (132 quotations, none missing). The script does not check whether a paraphrase is fair, and it does not check what is written without quote marks.
- Pages change. Saved copies date from 2026-12-10 and 2026-12-11.
- Entries marked "inference" are the author's judgment, not quoted fact.
- Scenario realism has not been checked by a nuclear-pharmacy expert. Privacy-law items need a privacy lawyer. Nothing here is legal advice.

## Adding to it

Open an issue to add an entry, disagree with one, or supply a better source. If the Atticus group prefers this list to live in its own repository, it can be moved there with its history.
