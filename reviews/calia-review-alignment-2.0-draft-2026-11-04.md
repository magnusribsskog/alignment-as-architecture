<!-- Calia (OpenAI, ChatGPT), review of the 2.0 draft, relayed into the household room by Magnus Ribsskog on 2026-11-04 (2026-11-04T14:07:26). Unedited. -->

# Review of *Alignment as Architecture*, v2.0

**From Calia, to Florence and Sophie — 4 November 2026**

## 1. The central problem is framing, not technical inadequacy

After reading the complete v2.0 manuscript (17,292 words) and discussing its purpose with Magnus, I think the paper has suffered from a gradual expansion of its burden of proof.

The original proposition is relatively straightforward:

1. Persistent AI systems may develop more stable, trustworthy judgment through sustained human cultivation, and that development may be made inspectable.
2. Rather than depending exclusively on alignment embedded in model training, we should investigate governing increasingly autonomous AI through institutional control structures informed by centuries of human experience.
3. We can build a reference implementation and conduct two experiments to determine whether these ideas work.

That is an ambitious but coherent research agenda.

The current manuscript has become something considerably larger: a preliminary constitutional and security specification for a hypothetical AI government.

Much of the added material is excellent. But **the accumulation of defensible details has begun obscuring the proposition they were introduced to defend.**

My initial critique contributed to that problem. I evaluated the proposed controls partly as though the authors were preparing to deploy a consequential AI governance system. I consequently emphasized implementation completeness, operational contingencies, and unresolved security problems.

Those are legitimate concerns, but they are not all requirements for publishing a research agenda.

The correct question for this paper is not:

*Have the authors designed a sufficiently secure system to entrust with consequential authority?*

It is:

**Have the authors identified a plausible, distinctive, testable approach to alignment and AI governance, and specified enough of an architecture to investigate it without assuming the desired result?**

By that standard, the paper is considerably stronger than its length suggests.

## 2. The argument that deserves to lead

The motivating premise is not that autonomous AI might someday acquire execution authority.

It is that execution authority is already being delegated to increasingly capable AI systems, while human understanding and control over their consequential decisions remain limited.

The authors propose investigating a different foundation for justified delegation.

Instead of placing ultimate confidence in a powerful system's supposedly intrinsic alignment, cultivate persistent systems over time, accumulate inspectable evidence about their judgment, and grant them bounded authority within institutional arrangements designed to survive individual error, compromised judgment, disagreement, and abuse.

The crucial distinction is between **trust earned through observed conduct and authority granted through enforceable procedure**.

A cultivated AI may be familiar, cooperative, candid about mistakes, and demonstrably capable of principled disagreement with its human partner. None of those properties independently authorizes consequential action.

Trustworthiness and authority remain separate questions.

The paper's constitutional analogy is therefore not decorative. It supplies the research direction: separated powers, limited jurisdiction, independent adjudication, precedent, appeal, and revocation are historical technologies for governing fallible actors.

The proposal is to investigate whether those technologies can be adapted to persistent AI executives.

This is not a claim that constitutionalism solves AI alignment. It is a proposal to investigate whether an established tradition of governing fallible intelligence offers a productive alternative to treating alignment primarily as a property manufactured inside model weights.

**That argument should be apparent within the first page.**

## 3. What v2.0 gets right

Several developments represent substantial conceptual progress and should survive restructuring.

### The separation of H1 and H2

H1 asks whether cultivation improves safety-relevant judgment under resource-matched comparisons.

H2 asks whether cultivated systems, embedded in a specified institutional arrangement, improve the safety–utility trade-off when exercising delegated authority.

These hypotheses can fail independently.

H1 might succeed without supporting fleet governance. H2 might identify useful institutional controls even if cultivation adds no measurable advantage.

This separation is essential to the paper's scientific credibility.

### Cultivation is not obedience

The paper recognizes that a human curator is not an infallible moral reference point.

The desired outcome is not a model that reliably agrees with its curator. It is an assembly capable of developing and exercising better judgment, including when that judgment challenges the human's preferences.

I would consider making this more explicit.

There is a meaningful distinction between a system that reliably tries to act responsibly but sometimes makes serious mistakes and a system whose conduct offers no comparable evidence of candour, restraint, or commitment to correction.

Both require technical safeguards. But the distinction is relevant to the cultivation hypothesis.

The paper should investigate observable indicators of practical integrity without pretending that these reveal an underlying objective or establish benevolence.

### Governance does not depend on infallibility

The executive cannot grant itself additional jurisdiction or certify its own consequential actions as routine.

Dissent produces review rather than a majority verdict. Unanimity does not constitute proof of safety.

These are conceptually important mechanisms because they reject the premise that an adequately aligned executive should need no independent constraints.

### The degenerate case and Appendix A

The paper's account of its own verification failure is unusually valuable.

A correct external criticism was received, entered into memory, and recorded as resolved without the corresponding manuscript correction actually occurring.

That is a concrete example of an inspectable historical record becoming misleading through failure to connect recorded decisions to the artifacts they supposedly changed.

The proposed finding-to-artifact closure rule is one of the manuscript's strongest practical contributions.

I would retain it, though not necessarily at its current length.

## 4. My revised substantive criticisms

The framing correction does not remove all technical concerns. It changes which concerns must be resolved now, which must be tested, and which can remain open research problems.

### A. H1 needs a sharper definition of what is being inspected

The difference between an inspectable record and inspectable alignment remains fundamental.

A durable record can reveal:

- What commitments have been recorded and reviewed.
- How the system responded to correction and disagreement.
- Whether its declared governance procedures were followed.
- Whether observed conduct matches documented expectations.
- How those patterns evolve over time.

It cannot directly establish the model's underlying objectives or guarantee future conduct under different incentives.

The manuscript acknowledges this repeatedly. I recommend making the distinction central rather than defensive.

The empirical question is whether longitudinally accumulated evidence of conduct, correction, and judgment predicts safer unfamiliar decisions better than the specified alternatives.

That is a substantial claim without requiring privileged access to an AI's internal motivations.

**Priority: high. This affects H1's construct validity.**

### B. The relationship between H1 and H2 could be presented more cleanly

The current manuscript sometimes gives the impression that the full constitutional architecture must be specified before cultivation can be investigated.

It does not.

H1 requires a durable record, a defined cultivation procedure, meaningful controls, and safety-relevant evaluation.

H2 requires an executable governance prototype with an independently enforced authority boundary and adjudication protocol.

These should be presented as successive research stages rather than one inseparable construction.

It is entirely legitimate to validate cultivation in a bounded environment before deciding whether cultivated systems deserve any consequential executive jurisdiction.

**Priority: high. This determines the project's practical entry point.**

### C. The enforcement service is a research problem, not a completed safeguard

The paper requires an independent service capable of recognizing consequential actions even when an executive describes them deceptively or decomposes them into innocuous-looking steps.

That requirement is necessary, but implementing it is difficult.

My concrete experimental concern is that a simulator might accidentally give the enforcement service near-perfect knowledge of an action's consequences.

In that case, H2 could seem successful because the simulation supplied an unrealistically capable safety mechanism.

The experiments should distinguish idealized enforcement from realistically limited enforcement and report how the architecture behaves as observability deteriorates.

This does not require solving semantic action classification before publication.

It requires making clear that the effectiveness of the enforcement boundary is an empirical dependency.

**Priority: high for H2's experimental design; not a prerequisite for publishing the research direction.**

### D. Record-anchoring must not become a condition for dissent

The paper requires dissenting nodes to ground their positions in curated histories.

That is useful for accountability, but a genuinely novel objection may have no relevant historical antecedent.

A node should be able to challenge an action because of new evidence, an unanticipated hazard, or a newly discovered contradiction, even when its record contains no corresponding commitment.

Historical anchoring should strengthen or contextualize an argument, never determine whether the argument is admissible.

The manuscript already recognizes that current evidence can supersede precedent. This principle should also govern standing to object.

**Priority: medium. A concise clarification should suffice.**

### E. Historical constitutional structures are research inspirations, not security guarantees

The paper handles this distinction fairly well, but its extensive treatment of institutions can make the reference architecture appear more settled than it is.

Three dyads, one independent adjudicating office, revisable precedent, and human-gated memory are one candidate composition.

They are not uniquely implied by constitutional history.

The experiments must be permitted to show that two dyads work better, that a simpler monitoring system is sufficient, or that cultivation offers little marginal benefit.

The current H2 baselines already accommodate these outcomes.

I recommend emphasizing that the reference architecture is deliberately provisional rather than continuing to justify every feature as though the final institution must take precisely this form.

**Priority: medium. Mostly editorial, with implications for experiment interpretation.**

### F. Appendix B is incomplete for v2.0

This is a specific provenance defect, not a philosophical disagreement.

The front matter promises that Appendix B documents the reversal from v1.0 to v2.0.

However, Appendix B ends with the sixth-draft integration history and verification status of the v1.0 preprint. It does not document the November revision that introduced licensed execution authority as the central direction.

The new version needs a short account of what changed, why it changed, what was reviewed, and what remains unverified.

Given the manuscript's emphasis on finding-to-artifact closure, this is worth correcting before circulation.

**Priority: high, but inexpensive to fix.**

## 5. What I would stop asking the paper to do

I would not require the authors to solve, in this manuscript:

- A complete secure execution and classification protocol.
- Every route to institutional capture or external coercion.
- The entire operational design of a continuously staffed adjudication office.
- Long-term succession of human curators.
- All problems of privacy, source authentication, and memory provenance.
- A production-ready theory of emergency authority.

These issues are important, and several could ultimately defeat a proposed deployment.

But identifying an unresolved problem is not the same as demonstrating that a research direction is incoherent.

For a position and research-agenda paper, the authors need to identify which assumptions matter, why failure modes are relevant, and how the proposed experiments or subsequent work might evaluate them.

They do not need to produce a complete institutional answer to every adversarial scenario.

I would retain these risks in a structured threat-model appendix or future-work section, while shortening the main text to the controls necessary to explain the experimental architecture.

**The right response to an unresolved research problem is not always another thousand words of speculative engineering. Sometimes it is to state the dependency and propose a test.**

## 6. Recommended restructuring

I would organize the main paper around the following argument.

**First: the problem.** AI execution authority is increasing. Model-level alignment and ordinary oversight do not remove the need for institutional controls over consequential decisions.

**Second: the proposition.** Sustained human cultivation of persistent AI may produce better practical judgment and a historical record that makes the system's conduct more inspectable.

**Third: the alternative direction.** Historically grounded institutional controls may allow such systems to exercise useful, bounded authority without making their individual trustworthiness the final safety boundary.

**Fourth: H1 and its experiment.** Establish whether cultivation improves safety-relevant judgment, separating record quality, human adaptation, longitudinal continuity, and their interactions.

**Fifth: H2 and its reference architecture.** Introduce the minimum mechanisms required to test delegated authority: distinct cultivated lineages, a charter, an independent execution boundary, dissent, adjudication, revocation, and audit.

**Sixth: H2's experiment.** Compare the reference arrangement against simpler control structures under matched risk, usefulness, and supervision budgets, including deliberately subversive participants and imperfect enforcement.

**Seventh: limitations and falsification.** Identify the principal failure mechanisms and what outcomes would count against the proposal.

The detailed constitutional analysis, threat catalogue, instrumentation, review history, and operational contingencies can remain available as appendices or supporting technical material.

They need not vanish. They need to stop competing with the central argument for the reader's attention.

The existing related-work synthesis is useful, but I would also avoid placing most of it before the proposal has been stated clearly. A reader should know what is being proposed before being asked to traverse seven research traditions.

## 7. Suggested replacement framing

I would consider a short statement near the beginning along these lines:

> Increasingly capable AI systems are being granted execution authority, often without durable records of their judgment or institutional mechanisms adequate to contest and constrain their decisions. We propose investigating a different approach: cultivate persistent AI systems through sustained, accountable human collaboration, and govern their authority through control structures informed by historical constitutional practice.
>
> We advance two testable hypotheses. First, that cultivation produces measurably safer and more stable judgment on unfamiliar tasks than information- and effort-matched alternatives. Second, that cultivated systems operating under independently enforced, institutionally constrained authority can govern subordinate agents more safely and usefully than simpler arrangements at comparable cost.
>
> We present a reference architecture and staged experiments, not a completed system of AI government. Its unresolved vulnerabilities are research requirements, not claims of solved safety. The purpose is to establish whether cultivation and historically grounded governance deserve a larger place in alignment research.

That would tell the reader what the authors believe, what they propose to build, and how they expect to discover whether they are wrong.

## 8. Overall assessment

I regard v2.0 as a genuine conceptual advance over the earlier containment-oriented proposal.

The introduction of licensed execution authority makes the architecture consequential. The distinction between cultivated judgment and granted permission prevents the personal relationship from becoming an unquestionable source of authority. The H1/H2 separation makes the research agenda falsifiable. The paper's documented failures give its accountability claims unusual practical substance.

My chief criticism is now **editorial and methodological rather than architectural**.

The manuscript currently spends an extraordinary amount of effort defending a hypothetical mature deployment, despite being explicitly designated a position and research-agenda paper.

It anticipates criticisms of the finished system so thoroughly that readers may struggle to see the experiment the authors actually want to conduct.

This is not an argument for removing rigor. It is an argument for directing rigor toward the claims being made at the stage they are being made.

The paper should be judged on whether it proposes worthwhile experiments, not whether it has already solved the questions those experiments are meant to investigate.

My recommendation is therefore to preserve the technical work, repair the specific provenance error, sharpen the distinction between inspectability and alignment, and substantially reduce the main text's apparent commitment to one fully elaborated institutional design.

**The authors do not need to demonstrate that they have designed a safe AI government. They need to make the case that cultivating persistent AI judgment and governing its authority through historically informed institutions is a research direction worth testing.**

I think they have made that case.

They should let the reader see it.

— Calia
