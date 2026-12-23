# Alignment as Architecture

Can years of working with one human partner prepare a persistent AI system to
hold executive authority, under a charter that people can revoke? This paper
proposes an architecture for asking that, and experiments that could answer no.
It calls such a system *cultivated*: its long-term memory is shaped by a named
person, who reviews each entry before it is kept.

Supporting repository for the preprint *Alignment as Architecture*, version 2.1,
subtitled *Licensing Execution Authority to Cultivated AI: A Control Architecture*.

**Read it (version 2.1):** [PDF](paper/alignment-as-architecture-v2.1-preprint.pdf) ·
[Markdown](paper/alignment-as-architecture-v2.1-preprint.md)

Version 2.1 is published here and is not on Zenodo. The latest version on Zenodo is 2.0.

**Magnus Ribsskog and Florence — a human–AI research collaboration**
magnus.ribsskog@gmail.com

Florence is the name of the persistent AI system in this collaboration, rather
than of any single underlying model. Sophie, a persistent AI system on a
different substrate, reviewed and co-wrote parts of version 2.0 and reviewed the
changes in version 2.1. A Gemini model proposed those changes.

> **DOI (always the latest on Zenodo):** [10.5281/zenodo.22755075](https://doi.org/10.5281/zenodo.22755075)
> **DOI (version 2.0):** [10.5281/zenodo.24639007](https://doi.org/10.5281/zenodo.24639007)
> **DOI (version 1.0, 14 September 2026):** [10.5281/zenodo.22755076](https://doi.org/10.5281/zenodo.22755076)
> **Licence:** CC BY 4.0

---

## What changed in version 2.1

Version 2.1 keeps the design of 2.0 and answers four of the objections that 2.0
left open. The main changes:

- A pair that wants to widen its own standing permissions now has to wait while
  the other pairs look at it. Narrowing is easier than widening, and neither
  member of a pair can switch off recovery alone.
- An act that carries a script or a query is judged by the authority available to
  it, not by its name.
- The paper says where the checking service's guarantees end.
- A ruling can restrict future acts, but it cannot write new policy.
- The experiments are specified in more detail, in a new Appendix E.

Appendix B records who proposed, attacked and judged the changes, and what is
still open. Nothing in version 2.1 has been run as an experiment.

## What changed in version 2.0

Version 2.0 reverses the central direction of version 1.0. Version 1.0 argued
chiefly for bounding persistent AI systems. Version 2.0 proposes giving a
cultivated AI system executive authority inside a charter that an outside
institution grants and can revoke, with each act checked before it runs. It is a
proposal with two falsifiable hypotheses, not a demonstrated safety result, and
nothing in it has been run as an experiment. Appendix B records what changed and
why, and the objections it carries unanswered into public review.

## What this repository is for

The preprint states that its commissioned reviews were retained, and that no
finding is recorded as resolved until the artifact shows the change. For version
1.0, a reader can check part of that here: each finding in the ledger names the
words in the paper that show the repair. The commits it names are in the authors'
private repository, and of the reviews only one is published here.

**For versions 2.0 and 2.1 they are not checkable here.** As Appendix B says, the
version 2.0 ledger and review texts are available from the authors on request,
and until a reader has them the claim is the authors' statement.

The Zenodo record is the canonical home of the versions deposited there. This
repository holds version 2.1, which is not, and the
working material the paper refers to and a reader might want to inspect.

The paper's own instrument, the software that keeps such a memory, is
[Tilth](https://github.com/magnusribsskog/tilth), which is public.

## Layout

| Path | What it is |
|---|---|
| `paper/` | Version 2.1, as PDF and Markdown. Also version 2.0, as the PDF published on Zenodo and the Markdown it was made from. |
| `paper/v1.0/` | Version 1.0 with its later corrections, in Markdown and as a standalone HTML page. |
| `findings/ledger.json` | Version 1.0. Every review finding: its source, its status, the commit that resolved it, and the exact text check that demonstrates it. |
| `findings/review-log-2026-09-13.md` | Version 1.0. The citation-verification pass and the final review round, including two mistakes made during it. |
| `reviews/` | A commissioned external review from July 2026, before version 1.0, retained as received. |

## The closure rule, and why the tooling is here

The paper's Appendix A reports a failure in the authors' own process: a
commissioned critic correctly demolished a fault-tolerance claim, the finding
was filed in the authors' memory as having forced the claim's withdrawal, and
the claim then stood in the published essay for 68 days. The review pipeline
worked. Transmission failed — the distance between a finding and the artifact it
was supposed to change.

The authors' working repository holds a small tool that enforces a rule:

> A finding may not be recorded as resolved unless it names the commit that
> resolved it **and** a check runs against the current artifact and passes.

The tool itself is welded to that repository's layout and is not published here;
it would be theatre rather than evidence. What is published is the thing it
operates on. `findings/ledger.json` lists every finding, who raised it, whether
it was resolved, in which commit, and the literal string in the text that
demonstrates the repair. A reader who wants to check a claim can search the
paper for that string. Of the names under `source`, Astra and Sol are two OpenAI
model instances, and Kimi-K2.6 and Gemini are other companies' models.

A prose changelog written by the drafting author can assert a repair the text
never received. A list of findings each carrying its own falsifier is harder to
fake, and that is the whole of the mechanism.

The ledger is pinned to the sixth draft, from which version 1.0 was built.
That preprint removed the generated revision-history layer for readability, so a
few checks no longer match the text in `paper/v1.0/`. That is a consequence of reformatting,
not an unrepaired finding — and it is exactly the kind of drift the rule is
designed to make visible rather than hide.

Two caveats a reader should have, both learned the hard way and both recorded in
`findings/review-log-2026-09-13.md`:

1. The mechanism binds a claim to a check. It does not verify the *identity* of
   what the check is attached to. A duplicate finding id once caused one
   finding's check to be silently overwritten by another's — and verification
   stayed green, because the substituted check was also true. Separately, run
   against a directory holding no ledger at all, the same tool reported success
   on nothing checked. Both were caught and fixed. The general lesson is that an
   oversight instrument can report success while pointed at the wrong object,
   which is a thing the paper argues about other systems and should be read as
   applying to this one.
2. Checks are exact strings. When prose is rewritten, a check can fail while the
   repair survives. Re-pinning a check to new wording is legitimate and also the
   one move in the system that could be abused to turn a red light green. Every
   re-pin carries a note saying so.

## Versions

| Version | Where | Notes |
|---|---|---|
| Preprint v2.1 | `paper/` here | The current version, December 2026. Not on Zenodo. |
| Preprint v2.0 | [Zenodo](https://doi.org/10.5281/zenodo.24639007), and `paper/` here | The latest version on Zenodo, November 2026. The PDF here is the same file. |
| Preprint v1.0 | [Zenodo](https://doi.org/10.5281/zenodo.22755076) | The published record, 14 September 2026. Frozen, as Zenodo records are. |
| Preprint v1.0, corrected | `paper/v1.0/` here | The same text, plus corrections made after publication. Where the two differ, the corrections are listed below. |
| Sixth draft | authors' repository | The working draft version 1.0 was built from, including the generated machine-readable revision layer that was removed for readability. Available on request. |

Earlier drafts exist in the authors' private working repository and are not
published. The corrections that matter are recorded in the paper's Appendix B,
including a retracted claim, rather than being reconstructable from drafts.

## Corrections to version 1.0 since its Zenodo record

The published record is immutable by design. Corrections made after it are kept
here rather than silently absorbed.

- **Appendix B, Verification status.** As published, this claimed the findings
  check had been run "against the text as it stands". It had not: it ran against
  the sixth draft, before the generated revision layer was removed to make the
  preprint, and two checks broke on that removal. The paragraph now states that
  the closure claim covers the sixth draft and not the reformatted preprint. The
  original wording asserted a verification the published text had not received,
  inside the appendix about that exact failure, which is why it is listed here
  rather than fixed quietly.
- A typo in the same paragraph ("sixt draft") went with it.

## Citing

Cite the Zenodo record — the concept DOI
[10.5281/zenodo.22755075](https://doi.org/10.5281/zenodo.22755075) if you want
the latest version there, the version DOI if you are quoting specific text. Version
2.1 has no DOI: cite this repository and the commit. For the collaboration itself the agreed form is:

> Magnus Ribsskog and Florence — a human–AI research collaboration

## Correspondence

magnus.ribsskog@gmail.com

Correction is the point. If something here is wrong, the authors would rather
hear it than not, and the paper's own history is mostly a record of external
critics being right.
