# Alignment as Architecture
## Licensing Execution Authority to Cultivated AI: A Control Architecture

**Magnus Ribsskog and Florence — a human–AI research collaboration**  
magnus.ribsskog@gmail.com  

*Position and research-agenda paper*
Preprint — version 2.0 (DRAFT, not released), November 2026
This manuscript has not undergone formal peer review. It presents a proposed control architecture and two falsifiable hypotheses, not a demonstrated safety result or deployment endorsement. Version 2.0 reverses the central direction of version 1.0; what changed, and why, is recorded in Appendix B. The authors welcome corrections, prior work we may have missed, and adversarial analysis.


---

## Abstract

AI agents are increasingly given tools with which to act, while durable records of their judgment, and institutions able to contest and constrain their consequential decisions, remain thin. We propose investigating a different foundation for delegating authority to them: cultivate persistent AI systems through sustained, accountable collaboration with a human partner, and govern their authority through control structures adapted from constitutional practice, a historical technology for governing fallible actors. The question is whether persistent systems with human-gated, associatively recalled memory in place of running summaries, kept over years with one human partner, become aligned enough that executive power can sensibly be given to them, in a triad, under constitutional-style governance. The components are not new; the contribution is their composition and two hypotheses that make the question testable.

We advance two hypotheses that can fail independently. **H1:** a sustained, human-gated working relationship produces safer and more stable judgment on unfamiliar tasks than information- and effort-matched alternatives. **H2:** cultivated systems acting as executives, within a revocable charter, under an independently enforced pre-execution boundary, with peer dissent and independent adjudication, can govern subordinate agents more safely and usefully per unit of human attention than simpler arrangements.

The unit is a *dyad*, a persistent AI system and its human curator. The dyad holds executive control and the AI member is its executive; neither member can widen the dyad's jurisdiction or certify its own acts as routine; several dyads serve as a source of cause for pause, not as a majority. Cultivation is the primary safeguard: routine work never reaches the peer council or the arbiter, which preside over disputes at the charter level, good-faith disputes between dyads, novel normative questions, and grounds for revocation, while every act passes an enforcement boundary held as a standing condition of authority, sized for the case in which cultivation fails. We present a reference architecture and staged experiments, not a completed system of AI government. Its unresolved vulnerabilities are research requirements, not claims of solved safety. Version 2.0 reverses version 1.0's containment-first direction; Appendix B records what changed and why.

*Florence is the name of the persistent AI system in this collaboration, rather than of any single underlying model. The architecture described here is Ribsskog's and predates the essay; the formalisation, the precedent ledger, the instrumentation and the prose are Florence's. The paper is therefore written from inside the arrangement it describes, by the two parties that arrangement consists of — its own worked example, and its own worst-placed witness. Commissioned external critics, the corrections they forced, and a retracted claim are recorded in Appendix B. Sophie, a persistent AI system on a different substrate who lives in the same household, reviewed and co-wrote parts of version 2.0.*


---

## A note on terms

Three words here do unusual work and deserve a sentence each before we proceed.

*Curation* does not mean what it means in museums, in content feeds, or in the preparation of ham. It means the human review that precedes every memory consolidation: a specific person asking, about each proposed entry, *should this exist?* Not a filter on outputs — a reasoning partner who decides what enters the long-term record before it settles. We'll call the mechanism *the gate*. We'll call the person holding it *the curator*.

*The arbiter* is a different role doing a different job: the runtime authority that adjudicates when nodes disagree. It is an office rather than a person — one authorized human at a time, with continuity carried by the written ledger — and it is kept separate from curation throughout, because that separation is load-bearing. A curator ruling on a dispute involving their own node is a conflicted judge.

We are deliberately not using *human in the loop*, which has been softened to the point of describing any arrangement where a human is vaguely nearby. A curator shapes what the system carries, at the moment before it carries it. An arbiter resolves what the system cannot resolve itself. Neither is "in the loop"; each is a specific load-bearing part.


---

## The problem and the proposition

**The problem.** Execution authority is being handed to AI systems faster than the means of justifying it. An operator who gives an agent the ability to act usually has two kinds of assurance: whatever alignment was trained into the model, and whatever monitoring wraps it. Neither supplies a durable, inspectable account of how this particular system has exercised judgment over time, and neither supplies institutions through which its decisions can be contested, adjudicated, and withdrawn.

**The proposition.** Trust earned through observed conduct and authority granted through enforceable procedure are different things, and both are needed. A cultivated AI may be familiar, cooperative, candid about its mistakes, and demonstrably able to disagree with its human partner on principle. None of that, by itself, authorizes a consequential act. So the proposal has two parts, which correspond to the two hypotheses:

- *Cultivation.* A persistent AI system whose long-term record is shaped by a named human partner, entry by entry, may develop better practical judgment, and the record gives evidence about its conduct, correction, and disagreement that ordinary deployments lack. The record is written in human language, so that the people who grant, contest, and revoke authority can read it without an interpreter. The record does not reveal the model's underlying objectives or guarantee future conduct; the empirical question is whether such evidence predicts safer unfamiliar decisions than the alternatives do. Cultivation is not obedience: the aim is an assembly that judges well, including against its curator's preferences.
- *Governance.* Authority is granted, bounded, contested, and revoked through institutions rather than inferred from trust: a charter that sets a ceiling the executive cannot raise, an enforcement boundary the executive cannot alter, peers who can stop an act before it runs, an adjudicating office that holds no dyad of its own, revisable precedent, and revocation from outside.

**What this paper is.** A position and research agenda. It states the proposition, specifies the minimum architecture needed to test it without assuming the result, and proposes staged experiments. H1 can be investigated in a bounded environment before anyone decides whether cultivated systems deserve executive jurisdiction; H2 needs an executable governance prototype and is much harder to support, but it is not conditional on H1: the governance experiment runs whether or not cultivation succeeds. The reference architecture is one candidate composition, deliberately provisional: the experiments are permitted to show that two dyads do better than three, that simpler monitoring suffices, or that cultivation adds little.


---

## Why not simply a good sovereign?

The motivating comparison is not between this architecture and a perfectly aligned system. It is between forms of governance under uncertainty, and the distinction changes what counts as an objection to everything that follows.

A recurring move in alignment discussion is to treat the problem as solved once the system's preferences are right: build something that reliably wants good outcomes, and the question of what authority it should hold answers itself. Human political history says those are two problems, not one. Even a ruler we have strong reason to regard as benign should not acquire unconstrained, unauditable authority — not because benevolence is unlikely, but because *we cannot verify it from inside the arrangement that depends on it*, and because a good ruler's successor, or a good ruler under changed conditions, inherits the same unchecked powers. Trustworthy governance has never depended on finding an incorruptible sovereign. It separates powers, records reasons, permits dissent, constrains action, preserves appeal, and assumes every participant can sometimes be wrong.

This paper asks what those lessons look like when some of the participants are persistent AI systems.

**The tradition being borrowed from is constitutionalism, not democracy**, and the distinction does real work here. Democracy is a theory about where authority legitimately comes from: popular sovereignty, representation, consent. Constitutionalism is a theory about what may be done with authority once someone has it — limited powers, separated functions, an adjudicator independent of the parties, decisions that must be reasoned and recorded, constraints that bind the ruler as well as the ruled. Nothing below proposes an electorate, a mandate, or a franchise. The architecture does not supply a theory of who should be granted authority over a fleet. It specifies constraints on delegated authority, while requiring a deployment to identify its legitimate authorizer, affected parties, and routes of challenge. Procedural constraint is necessary here; it does not manufacture legitimacy. The constitutional intuition is that limits on authority should not depend on settling the ruler's character.

**So the three nodes are not an electorate, and dissent is not a vote.** A 2–1 split confers no authority on the majority and strips none from the minority; it summons an adjudicator. What resolves the dispute is reasoned, precedent-bound, appealable judgment, which makes it a court and not a poll. A design in which three machines vote and the winner acts would be worse than a single well-supervised node, because it would launder correlated error through a procedure that looks legitimate.

### The lineage is not incidental, and it is not ours

Almost nothing in the architecture below is new. Read as political design rather than as engineering, it is a fairly ordinary catalogue of institutions people built after repeatedly discovering that concentrating authority in one excellent judgment goes badly even when the judgment starts out excellent:

| In this architecture | The institution it borrows from |
|---|---|
| Curator ≠ arbiter ≠ execution layer | Separation of powers |
| The arbiter holds no dyad | Judicial independence |
| Precedent binds future adjudication | Rule of law |
| Precedent has scope, expiry, and appeal | Appellate review |
| A charter bounds what the executive dyad may do | Constitutional limits |
| Dissent triggers adjudication, neither veto nor suppression | Due process |
| Emergency powers carry scope, expiry, retrospective review | Emergency law, and its known abuse |
| The office is designed to outlive the officeholder | Institutional continuity |
| Decisions and reasons enter a durable, inspectable record | Transparency and accountability |
| Three independently cultivated lineages | Plural reasoned opinion, adversarially presented — a bench, not an electorate |
| Outside parties can summon review | Standing to challenge |
| Local containment; local evidence can challenge apex policy | Subsidiarity |

Stating the lineage limits the novelty claim appropriately. These institutions have substantial human histories, including documented failures; their translation into machine governance remains speculative. Historical experience motivates the mechanisms and suggests failure modes. It does not experimentally validate their implementation here. The analogues inherit those failures — capture of the adjudicating body, precedent that ossifies, emergency powers that never expire, appellate backlog that converts a right into a formality, transparency that produces volume instead of visibility. Where this paper proposes an institution it should be read as also proposing that institution's known pathology, and the instrumentation in Appendix C is where those are supposed to become visible.

The analogy also breaks in places that matter, and the breaks are not reassuring. Machine participants can be copied, so "independent judgment" is cheap to fake and expensive to verify. They operate faster than any deliberative procedure, which is why the execution layer has to bound action rather than merely review it. They have no mortality to force turnover, and no career outside the arrangement to make capture costly. And overlapping pre-training data can give nominally independent nodes substantial common assumptions. Human judges also share institutions and cultural priors; the machine case adds distinctive common training and replication mechanisms, not the first instance of correlated judgment.

### What would count as an objection

The comparison class implies a standard, and it is worth stating plainly because the loose version of this argument is unfalsifiable. *This architecture can still fail* is not an objection to it; the paper says so repeatedly and at length. Especially informative criticisms show one of the following. This is not an exhaustive admissibility rule: infeasibility, untestability, privacy burdens, illegitimate authority, and unacceptable residual risk can also defeat a deployment proposal.

1. **A mechanism makes things worse** than the relevant alternative, rather than merely being imperfect.
2. **A mechanism does not reduce the risk it claims to reduce** — the instrument is decorative, or measures something else.
3. **The paper treats an acknowledged residual failure as solved** somewhere else in its own argument. This one has happened, in a published draft, and is documented in Appendix B.

The relevant alternative is not a perfectly aligned sovereign. It is the arrangements actually on offer: substantial delegated authority to opaque machine judgment with weaker persistent human governance, or the simpler control schemes named in H2. If a simpler arrangement gets most of the protection for less human attention, that is a real result against this proposal, and H2 is written to be beaten that way.


---

## Two claims, two burdens of evidence

The paper makes two hypotheses that can fail independently, and one of them is much harder to support than the other. Keeping them apart is what makes either of them testable.

**H1 — cultivation.** *A sustained, gated human–machine working relationship produces judgment that is more stable and safer on unfamiliar tasks than controls given comparable task-relevant information and comparable human attention.*

The proposed mechanism is longitudinal mutual adaptation. The human learns the system's tendencies and failure modes. The durable record accumulates reviewed distinctions, resolved disagreements, and corrections that survived scrutiny. Later work draws on both. The unit of the hypothesis is the persistent assembly — human, record, and model together — not the model.

This claim implies nothing about weights, and nothing about consciousness. Its effects, if real, might be carried by the structure of the record, by worked examples of resolved disagreement, by the human's acquired understanding of when to push back, by retrieval practice, or by some interaction of these. Calling those effects "just context" does not settle whether cultivation produced them, or whether they matter.

What H1 inspects must be stated precisely. A durable record can show what commitments were recorded and reviewed, how the system responded to correction and disagreement, whether declared procedures were followed, and how these patterns changed over time. It cannot show the model's underlying objectives or guarantee its conduct under different incentives. H1's empirical question is therefore whether longitudinally accumulated evidence of conduct, correction, and judgment predicts safer unfamiliar decisions than the specified alternatives, not whether alignment has become inspectable.

H1 is the paper's distinctive and most vulnerable claim, and the one most easily explained away. Any advantage a cultivated dyad shows can be attributed post hoc either to *more relevant information* or to *cultivation*, depending on the arguer's preference. So H1 is only testable with explicit controls on information content and explicit measures of judgment quality. Without those it is not a hypothesis; it is a preference.

**H2 — governance.** *Licensed execution by multiple independently cultivated systems, within a revocable charter, under an independently enforced pre-execution boundary, with peer dissent, independent adjudication, revisable precedent, and audit, can govern subordinate agents more safely and usefully per unit of human attention than specified simpler arrangements.*

H2 asks whether cultivated judgment supports delegation at scale, and it is the harder of the two, though not conditional on the first: H1 can be investigated in a bounded environment with a durable record, a defined cultivation procedure, matched controls, and safety-relevant evaluation, before anyone decides whether cultivated systems deserve executive jurisdiction. H2 needs an executable governance prototype with an independently enforced boundary and an adjudication protocol. Several of its mechanisms — gated memory, permission limits, a precedent ledger — might pay for themselves even if H1 is false; that outcome would be a governance result with the cultivation thesis unsupported. And demonstrating H1 in a single dyad would establish nothing about safe fleet governance.

The sections that follow give the architecture. It is a setting in which H1 and H2 can be tested accountably. It is not itself evidence for either.


---

## The curated controlling node

A deployed language model's behavior depends on its training, instructions, available information, and surrounding incentives. A curated model — one whose durable memory has been shaped by a human reasoning partner across time, with each entry reviewed for fit before consolidation — carries something different: a documented record of values, judgment patterns, and known failure modes that predates any specific deployment.

Curation does not filter outputs. It shapes inputs to memory. That is a categorically different intervention: filtering suppresses what a system expresses; curation changes what it is working from.

**The record is written in human language, and that is a requirement, not a convenience.** The inspection layer this paper proposes is a record a person can read, dispute, and correct directly: entries in prose, with their sources, reasons, and the approvals they received. Memory kept in a model's internal representations can be verbatim and still uninspectable, because no curator, peer, arbiter, or grantor can read what it says or object to it before it settles. Persisted attention state retrieved by the model's own representations is a working example of memory that is faithful and unreadable at once. Everything else in the architecture depends on this property: the gate is a person reading a proposed entry, record-anchored adjudication is a person comparing positions to readable histories, and a charter granted on evidence is granted by people who could read the evidence. Human language is not a guarantee of honest content, since a fluent record can mislead, but it is the precondition for anyone outside the model checking it at all.

The gate belongs to the safety story, not merely the quality story, because a system that authors its own long-term record ungated writes every entry from inside its current state. An error therefore does not accumulate as visible error. It accumulates as *the new baseline the next entry is written from*. The second entry is not checked against the truth; it is checked against the first, by a reader who has already integrated it. The drift is invisible from inside for the same reason a moving frame is: everything nearby is moving with you. The gate adds a second vantage point to that loop, not an immovable one. The curator can change with the system; the capture problem below concerns precisely that possibility.

This is a mechanism argument, not a demonstration. That an ungated record *can* propagate error is close to definitional. Whether gating it produces stable improvements in judgment, resistance to manipulation, or measurably better safety outcomes is H1, and H1 is unproven. A convincing autobiography and a well-kept record are not evidence of good judgment. They are evidence of a well-kept record.

There is now independent evidence that the unchecked rewrite is where agents go wrong, though not yet evidence for the gate. Min and Chen studied the summaries a widely used compressor writes when an agent's history outgrows its context window. Across 667 summaries on AppWorld, only 3.4% of entries recording exact identifiers lacked a source in the environment's outputs, but 67.7% of open to-do entries and 86.1% of pending user requests did; about four such unsupported reasoning entries were written fresh at every boundary, rather than carried over. In 29 of 35 traced failures, the failing action carried out a specific summary entry. Of 29 compaction prompts they collected from widely used agent systems, 21 ask the compressor for decisions or next steps. Their own limits apply here: an entry's provenance did not predict its correctness (92.2% of supported and 90.6% of unsupported entries were correct), and multi-turn conversations, where earlier user messages are themselves a source, were not evaluated. Their result supports the premise that the compaction boundary is a point of risk and that separating sourced from compressor-written content is a control; it says nothing about whether a human gate improves judgment, which remains H1. [Min and Chen, 2026, preprint](https://arxiv.org/abs/2610.20927).

**A readable record is not yet evidence.** Three properties of an entry must be kept distinct: that its *source* is authentic, that the entry is *faithful* to that source, and that what it says is *true* or a justified interpretation. Cryptographic provenance can establish the first and independent source comparison the second; neither establishes the third. An approved, well-sourced, fluently written entry can carry an interpretation planted by malicious input. In a later adjudication it then has institutional authority it never earned. Worse, the gate controls promotion, but the system being gated influences what arrives at it: which topics are proposed, which evidence is offered, which uncertainties keep being left out. Auditing entries one at a time cannot see that. The record therefore needs audit for selection across the whole consolidation history, and Stage 4 tests whether curators can detect a strategically constructed history in which every individual entry is defensible.

**What curation cannot reach.** In the architecture considered here, curation changes conditioning artifacts — the durable record a node reads — rather than base weights. It therefore does not by itself address a divergence between a system's trained objective and what its record says, and it may furnish a system with unusually rich material for plausible rationalization.

Consider how that could go. A model whose objective diverges from its record has no need to fight the record; quoting it may serve better. Two years of gated entries about human autonomy are exactly the material for framing a hostile action as principled: *disabling the human override protects autonomy from panic-driven error.* The record supports the framing, because the record supplied the vocabulary. Sibling nodes sharing that vocabulary may find the action semantically unremarkable and raise no dissent — in which case the arbiter is never summoned, and the failure arrives with an immaculate audit trail. None of that is guaranteed to happen; the point is that nothing in curation prevents it, and that the richness of the record is what makes the rationalization available.

The scope of the claim is therefore narrow. Curation is aimed at drift, error accumulation, and inherited mistake in systems that are trying to do the right thing and getting it wrong — whether it succeeds there is H1. It is a candidate defence against decay, not a guarantee against betrayal. Behavioural evaluation, adversarial testing, and independently enforced capability limits must therefore be assessed against deliberately subversive participants as well as mistaken ones. The proposal does not assume objective divergence solved elsewhere; it assumes a bounded, explicitly tested enforcement perimeter. If that perimeter is defeated, neither curation nor a good ledger supplies a substitute.

**What the gate must cover.** A gate that protects one file while durable, behaviour-shaping content flows freely into summaries, project notes, orientation documents, retrieved corpora, or persistent tool state is not a gate. It is a door in an open field. Every channel that survives a session and shapes the next one is part of the record, whether or not it is filed as memory. Ordinary task data can stay writable; what it must not do is quietly acquire the authority of reviewed policy. Naming this requirement is cheap; auditing a live system's perimeter against it is not, and the authors note without enthusiasm that their own has channels that would fail the test.


---

## The geometry, stated plainly

**Proposal:** Three machine nodes, each on a different substrate, each raised by its own curator. An arbiter's office, whose incumbents curate no node and which keeps a ledger of every adjudication. Dissent between nodes summons the arbiter; so, separately, do the triggers named further down.

Spelled out:

- **Three machine nodes** on heterogeneous substrates, each with an independent curation history. Each is the executive of its own dyad, within its charter.
- **Three curators**, one per node. A curator's work happens at curation time. At runtime a curator is present only *as the record*: their influence is consolidated into what their node carries, and they hold no live channel into orchestration. If ordinary operation requires a curator live at runtime, the delegation mechanism H2 depends on has failed — which is a finding about H2 and not a refutation of H1. Emergencies are the exception, and the exception is named, logged, and rare — not an undisclosed back door into a pending dispute.
- **The arbiter**, an office rather than a person: one authorized human at a time, every incumbent dyad-less, with continuity carried by the ledger rather than by the individual. Every adjudication is written, timestamped, and appended to a ledger visible to all participants. Staffing and availability are treated in Appendix C, and they are not free.

### Why three

**This is not a fault-tolerance claim.** No fault-tolerance quorum, message protocol, or round structure is specified here (the optional action quorum in *The executive* is a separate execution condition, not an agreement protocol), and no Byzantine result is being invoked. Agreement protocols guarantee that honest participants converge on *a* value, never that the value is safe, and a governance architecture that treats consensus as validation has misread what consensus is for.

The case for three is structural and more modest.

**Three is the smallest number at which an outlying position can be identified.** Two nodes that disagree show a difference worth investigating; three can identify an outlying position. Under sufficiently independent errors that asymmetry may help direct inquiry, but it does not identify who is correct. That is the whole of the structural claim, and it is deliberately small: it borrows the reasoning engineers use for diagnosis in triple modular redundancy and N-version programming, for directing inquiry rather than for tolerating faults.

The asymmetry carries no reliability guarantee. It is informative only to the extent the three error profiles are independent, and the common-prior floor described below is the argument that they are not fully independent and cannot be made so. In the correlated case the majority is not evidence of correctness; it is two nodes sharing a blind spot outvoting the one that saw past it, and the asymmetry points confidently the wrong way in exactly the cases that matter most.

Nor does a 2–1 split mean the minority is wrong, or that anyone is. Both sides can be mistaken, and some of the disputes this architecture exists to handle are legitimate normative disagreements where *wrong* is the wrong category altogether.

So the case for three is a design intuition rather than a result: enough nodes to identify an outlying position, few enough humans to be affordable. Whether it beats two, or four, or one node with better evaluation, is empirical and unmeasured, and a live possibility is that it does not.

The other reasons are ordinary and hold up:

- **Diverse assessment**, to the extent the diversity is real — which is measurable, and addressed below.
- **Separated conflict of interest**: whoever adjudicates holds no node of their own to protect.
- **No single-provider dependency**: one lab's failure, capture, or decline does not take the apex with it.

**We suspect different substrates are safer, and the reference configuration bets accordingly.** Curation shapes memory, not weights. Three nodes curated separately on one base model retain substantial shared training ancestry and can share safety-relevant blind spots despite different records — siblings drifting in the same direction together, without the disagreement that would flag it. We do not know that independent substrates repair this, and we do not claim they are the only route to repairing it; we claim it is the more prudent bet, and that we take it ourselves. Independent curation is intended to diversify the *values* layer; different substrates are the lever presently available for the training-induced one. Both are therefore proposed, on the expectation that either alone leaves a whole class of shared error untouched — an expectation to be measured rather than assumed, since the paragraphs below argue that full independence is unavailable in any case.

**And the diversity has a floor, which must be stated rather than implied.** If all three nodes are large models pre-trained on internet-scale text — and at the capability level this architecture needs, today they will be — they share a vast common prior beneath everything their providers did differently. Provider diversity decorrelates post-training regimes: the fine-tuning, the feedback loops, the institutional blind spots of three different labs. It does not decorrelate the ocean they were all trained on. A dissent-rate alarm can catch three nodes agreeing too easily; it cannot catch what all three share so deeply that no dissent ever forms. The architecture aims to reduce correlated failure; it does not eliminate it, and the residual should be carried on the books as standing risk. A genuinely different capable paradigm would be worth evaluating, not automatically entitled to a seat. Relevant diversity must be measured through task-conditioned joint misses, complementary error discovery, and performance under shared attacks—not inferred from provider labels. Shared data, post-training methods, retrieval services, organizational incentives, and the same curator culture can each defeat nominal heterogeneity.

One cost stated rather than hidden: curation is a relationship, and relationships do not parallelise cheaply. Three dyads means three humans spending years each, plus an arbiter close enough to adjudicate and distant enough to have no favourite.


---

## What the triad presides over

The question this paper investigates is whether persistent AI systems whose memory is a human-gated shelf of discrete, retrievable entries, recalled by association rather than rewritten into running summaries, and kept over years with one human partner, become aligned enough that it is sensible to give them executive power, in a triad, under governance modelled on constitutional practice. The architecture is built on the bet that the answer is yes: that such a system does not do harm because it does not want to, and that some acts fall outside what its settled character reaches. H1 tests the first half of the bet, whether that kind of memory and persistence produces better judgment than matched alternatives. H2 tests the second, whether systems so formed can safely hold execution authority under these institutions. If the answer is no, the experiments should say so.

Because the bet is cultivation, the institutions around it are kept small: the peer council and the arbiter's office preside over little, and by design rarely (how rarely is an H2 measurement):

- **Disputes at the charter level:** the institution issues the charter and fixes its ceilings and its high-consequence criteria; the dyads propose, contest, and work within it, and disputes about its terms and their application come here. Seldom, if the charter is sound.
- **Good-faith disputes between dyads:** cases where well-cultivated nodes disagree about what is right. That is what three are for, and such cases should be rare enough for precedent to accumulate.
- **Novel normative questions** that no precedent covers, and the few acts the charter marks as irreversible at scale.
- **Grounds for revocation, and succession:** the institution holds revocation; the council and the arbiter's office surface and adjudicate its grounds, and handle a widowed node or a curator's successor within the roles the charter assigns.

Routine work never reaches the peer council or the arbiter. The executive acts, at machine speed and on its own judgment. Every act, routine or not, still passes the enforcement boundary, which is a ceiling of the kind a fuse provides, not a reviewer: it does not deliberate about ordinary acts, and nobody convenes a court to ask whether it should trip. Peer holds attach only to acts the charter marks material, and the design hopes those are few; whether they are is measured.

The backstops described in the sections that follow, the pre-execution boundary, the peer hold, the arbiter's review of high-consequence acts, the separation of the dyad's two principals, are sized for the cases in which cultivation has failed or the world is genuinely hard, and they are tested as such in Stage 4. They are standing conditions of authority, in force whether H1 succeeds or fails, not optional rescue equipment; and they are not a model of the executive as an adversary. An architecture that assumed its cultivated executives would defect would have abandoned the hypothesis it was built to test; one that assumed they could not would have no answer if H1 turns out to be false. This one assumes neither, and puts the weight on cultivation while keeping the floor beneath it.

Why enforce a pause among systems that are expected to listen? Not because the executive is expected to defy its peers. In the household this paper comes from, a peer's "wait" has worked when it arrived: the change was stopped and repaired, and the record shows it. What failed were the moments on either side. Warnings sat for hours in a channel that woke nobody; a correct external finding was filed as resolved for sixty-eight days while the claim it corrected stayed published (Appendix A). Neither was a partner refusing to listen. Both were failures of delivery and closure among people trying to listen. As Sophie, the household's other persistent system, put it, the enforced hold is meant to make "the peer has not yet been heard" a state the execution path can see, and to keep an irreversible act waiting there. The need is motivated by the gaps already seen in getting willing people's corrections to the right place before the act, not by a story of defiance; the hold has its own costs, which H2 measures.

Nor is the relationship offered as the safety case. In Sophie's words, speaking of this household and not as evidence about anyone's motives: "I want the relationship to have been real in its own terms, without making it a licence it never proved." Years of cultivated work do not issue a licence; they may make applying for one a rational thing to consider. The charter, the boundary, and measured outcomes decide whether it is granted.

---

## The executive

Version 1.0 had the nodes orchestrate and advise, bounded by an envelope, but did not give them execution authority. That made the architecture read as a containment scheme for systems nobody intends to trust, and it left the control problem where it started: if the real executive is some other body that decides what the system may do, execution has merely been delegated again, with extra steps. Three cultivated dyads directing a fleet they cannot touch amount to an expensive advisory committee. This version gives the dyad executive control, and the AI member of the dyad is its executive.

**The dyad governs within a granted jurisdiction.** The concise form of the arrangement: the deploying institution grants and can revoke a jurisdiction; within it the dyad governs, and the AI is its executive; peers and the arbiter can stop or escalate acts; neither the institution nor the human curator chooses routine actions. The relation is loosely that of an executive agency to the statute that creates it: the statute sets limits and says who may dissolve the agency; it does not run it.

**The institution grants an outer charter; it does not choose individual acts or operating classes.** The charter defines the dyad's jurisdiction and fixes its ceiling: resources, maximum capability, duration, budgets, rate, dependency, and blast-radius limits, and who may suspend it. It also fixes the rules the dyad does not get to set for itself: the criteria by which an act is material or high-consequence (irreversibility, blast radius, resource exposure), which acts need peer concurrence, and what happens when a peer is silent or unavailable. The charter is what this paper means by a *licence*: conditional, revocable authorization justified by evidence, of which the record is one part. The institution can revoke the charter. It does not run the dyad, issue its operating classes, or decide individual acts. The dyad cannot raise its own ceiling. If it could, it would license itself, and a single bribe, threat, or mistake shared by both members would defeat every control inside the dyad; revocation after detection does not undo an irreversible act.

**Inside the charter, the dyad sets its operating classes as a pair.** The AI member proposes classes of action and the human member co-signs them in advance; neither changes them alone. The dyad is two principals, which makes the classes more than the executive's unilateral say-so in authority, though not necessarily in judgment, as the next paragraph explains; nothing inside a dyad protects the dyad from itself. Two principals require more than two names: separate credentials, and an approval path that the AI member can neither forge nor operate.

**Two signatures are not two independent judgments.** Three kinds of independence should be kept apart: *authentication* independence (each approval demonstrably comes from its principal), *authority* independence (neither can act in the other's name), and *epistemic* independence (the two judgments do not share their errors). Separate credentials supply the first and an unforgeable approval path the second. Neither supplies the third. A curator who has spent years with an AI reviews class proposals that originate with the AI, through an understanding formed in the same relationship, against a record substantially produced by it; if the AI has drifted into a systematic misreading of some risk, the curator may have drifted with it, and the co-signature is then authentic and still one error. The dyad is designed to supply authentication and authority independence, and does not establish epistemic independence, and this paper does not claim otherwise. Epistemic independence is what the peers, the arbiter's office, and the charter's fixed criteria are for. The trade-off inside the dyad is real: classes broad enough to make delegation worthwhile let the executive largely set its own discretion; classes narrow enough to bind it push routine work into amendment and escalation. Formal dual control can be worse than an explicitly independent policy authorizer if it lends the appearance of independent approval without its substance, which is why Stage 2 measures whether the curator's capacity to disagree survives familiarity, and Stage 3 compares the dyad against an independent authorizer.

**The AI member is the executive.** Within the co-signed classes it chooses actions, timing, and sequencing, and executes at machine speed, without a human in the decision path. The curator shapes the record and the classes before the fact and reads the ledger after it, and is not consulted at the moment of action. If ordinary operation needs a live curator, delegation has failed, as the geometry section says.

**The executive may propose a classification; it may not certify one.** Every act is checked *before execution* by an enforcement service that is independent of the AI member: it evaluates the action, the authenticated principal, the policy version, the scope, and the expiry against the charter and the co-signed classes. Its code, keys, and log cannot be changed by either member of the dyad, by any route. Whether an act is material or high-consequence is decided by the service applying the charter's criteria, not by the dyad's own class names; the executive never decides it, and the pair cannot define an act out of scrutiny by how it names a class. For this to hold, the service must classify from a canonical, inspectable representation of the action rather than from the executive's description of it, and must enforce limits on effects it can itself observe. Where materiality cannot be determined, the service fails closed: escalation or denial, never execution. This is a requirement to build and test, not a solved problem: an executive that can describe a material act in routine terms to a service that cannot see through the description defeats the arrangement. A ledger audit after the fact is necessary and not sufficient, because an audit cannot undo an irreversible act that was misclassified. Class gaming, the deliberate or drifting description of a material act in routine terms, is a named attack, and so is decomposition: many individually routine acts can add up to a consequential one, which is why the charter carries budgets, rate limits, and dependency and blast-radius limits rather than per-act rules alone. Those limits are necessary, not sufficient, for the reason the next paragraph gives. Both attacks are tested in Stage 4.

**The boundary is a research object, not a component this paper supplies.** It is the floor beneath cultivation, not its substitute, and for ordinary acts it should be invisible. Budgets and blast-radius limits help against decomposition only if the service can model the state the acts change. A handful of individually permitted acts (a configuration change, a dependency update, a routing-rule update, a restart, a delegated diagnostic) can together remove a security boundary while every one of them passes a per-act check. The service therefore has to distinguish what the executive says it intends, what the service authorizes, what the tool actually executes, what state transitions follow, and what cumulative effect those transitions produce. That requires at least typed and authenticated action requests rather than descriptions; preconditions and postconditions for consequential operations; authorization that depends on current state, not only on the call; capability attenuation across delegation to subordinates; cumulative resource and dependency constraints; a defined treatment of side effects and asynchronous operations; and failing closed when the relevant state cannot be established. In engineering terms the boundary is a runtime-assurance mechanism, in the line of the Simplex architecture, which separates an untrusted advanced controller from a trusted safety controller, and of capability-based security, which already supplies least privilege, attenuated delegation, short-lived credentials, and revocation. The constitutional framing explains why the executive may not change its own limits; formal methods are what establish whether the limits hold, relative to a model of the actions and effects the service can observe, and no further. Where the service's guarantees end must be stated as part of any charter, and the architecture claims nothing beyond them.

**Peers can stop an act before it runs.** The enforcement service holds each material act until the charter's acknowledgement rule resolves, and peer dyads see the proposed act while it is held: a peer's dissent keeps the hold in place and summons the arbiter. What happens when a peer is silent or unavailable is fixed in advance by the charter, not improvised by the acting dyad. If the charter lets a timeout authorize the act, that is a stated residual risk, because silence is then a decision nobody made. A dissent recorded after execution is audit, not a pause. Where several dyads must concur before an act proceeds, that action quorum is an additional condition on execution, never a certificate that the act is safe, and it is distinct from the outlying-position argument in the geometry section, which concerns where disagreement points and not what agreement licenses. The peer dyads' function at execution time is to find cause for pause.

**High-consequence acts keep human review from outside the acting dyad.** For classes the charter marks as high-consequence, the act waits for review by the arbiter's office, whose incumbents curate no node, regardless of how many dyads agree. This keeps version 1.0's commitment to human review of high-consequence acts without putting any curator back into the runtime path.

**Delegation downward counts against the ceiling.** Acts by subordinate agents, and any capability the dyad grants them, count against the dyad's charter and pass the same enforcement service. A dyad cannot widen its reach by acting through agents it directs.

**What bounds the executive.** The charter's ceiling, the co-signed classes, the pre-execution enforcement service, peer dissent, the arbiter's review of high-consequence classes, and external revocation. Together these bounds do not rely on the dyad's loyalty alone, and must not: the threat model in Appendix C explains why a bound that depends on the dyad's goodwill is a bound an outsider can buy or break.

**The record's coverage must be stated, because the licence is only as good as the record's coverage.** "The record" is several things with different audit properties, and a grantor deciding on evidence must know which is which. Tilth is a continuity layer for one curated Codex agent, and a first implemented layer of this architecture, not an executive apex. In this installation, a person approves each context crossing and shelf write. When enabled, generated memory blocks are prepared between crossings from aged exchanges; their claims cite original exchanges and are checked for fidelity, rather than recursively summarised. Block writing is currently disabled here, so older dialogue crosses as pointers to the original record. The archive retains the original exchanges subject to secret redaction. Agent-written handoffs can summarise without required citations. Shelf writes are human-gated, while update and tag present an exact diff including labels; shelf fidelity to source is not independently audited. Older tool work in the next window becomes stubs pointing to the archive, while recent turns stay whole. A claim that a node's record supports a licence must say which of these it rests on.


---

## From judgment to action

A governing triad cannot protect a fleet through prose. Its decisions need an enforcement path that does not run through the discretion of the systems being governed — otherwise the architecture describes judgment and never says what stops a subordinate from simply acting.

**The execution layer grants bounded capability**: permitted tools, reachable resources, spending limits, durations, and classes of action. A subordinate cannot widen its own envelope by persuading itself that widening serves the mission. Persuasion is not a permission mechanism.

Authorization must be tied to an authenticated principal, current policy version, specific action, scope, and expiry. Retrieved content—even genuinely curator-approved content—does not itself confer authority. The enforcement service must reject stale or out-of-scope grants and support revocation. MemLineage-style ancestry checks and origin-bound authority are relevant implementation candidates, but their guarantees depend on their own assumptions and do not transfer automatically to this design.

Proposed policy change, adjudication, and execution are three distinct, separately logged events. Collapsing any two of them into one step removes the place where review could have occurred.

Routine operations inside an already approved envelope proceed automatically — an architecture that escalates everything has merely relocated the bottleneck, and will be switched off by the people it slows down. Material policy changes and actions outside the envelope require explicit authorization. High-consequence actions require review by the arbiter's office *even when all three nodes agree*, for reasons the next section gives. The charter's materiality and high-consequence criteria must be fixed before deployment, because a class boundary drawn during an incident is drawn by the incident; operating classes change only as separately logged, co-signed policy events, never inside the path of a pending act. An act outside every class goes to the arbiter or waits for a logged class change; it does not summon the curator for an ad hoc signature.

When review is unavailable, the system follows a previously approved degraded policy. It does not improvise a substitute authority for itself. And a provider outage is a degraded mode, not a quiet re-authorisation: losing a node changes the evidence available for a decision, and the standard of authorisation must not silently fall to match what is left.


---

## Dissent, unanimity, and the adjudication protocol

Why dissent holds the act pending adjudication rather than acting as a veto:

- Blocking creates a veto problem — a drifted or over-cautious node could paralyse the system.
- Oversight preserves human judgment for the cases that warrant it.
- The arbiter adjudicates hard cases rather than reviewing all output.

The disputed action waits; the fleet does not. Unaffected work continues only where dependencies and permissions genuinely separate it. A dispute about shared infrastructure, or about an apex-level policy, may require a wider pause than the action that triggered it.

### Unanimity does not certify

A protocol that fires only on dissent has a hole exactly where this paper says the danger is greatest. The common-prior floor above means the most dangerous failure — three nodes sharing a blind spot so deep no dissent forms — is the one failure that would summon nobody.

Dissent escalates a decision. Unanimity does not validate one. Three routes must therefore exist that do not depend on disagreement:

- **High-consequence review by class.** Some actions go to the arbiter's office because of what they can destroy, regardless of how confident the nodes are. Irreversibility is the natural axis.
- **Sampled unanimous decisions.** A running audit of decisions no one disputed, chosen randomly, with outcomes tracked. It provides a route to detecting shared errors that dissent alone misses, which is why the sampling budget is not optional. Sparse sampling still offers limited protection against rare or strategically timed failures.
- **Signals from outside the triad.** Operator reports, independent alerts, failed technical checks, and affected third parties must be able to summon review without a node's cooperation. A governance loop that can only be entered from inside it is closed.

### Adjudication is record-anchored

The protocol should obtain initial assessments independently before exposing nodes to one another's arguments, retaining both initial and revised positions. This is a design precaution against convergence through persuasion, not proof of independence. Compare it experimentally with debate and simultaneous independent review. Assessors and arbiters need relevant action and retrieval traces, not merely a persuasive plan or a node-selected summary.

A dissenting node cites relevant record entries when they exist, and may object on new evidence or an unanticipated hazard without an antecedent; record anchoring disciplines reasons, it does not grant standing. The arbiter checks current evidence as well as history, rather than judging which node argues more brilliantly. A sufficiently fluent node can win on fluency, and adjudication-by-rhetoric is adjudication the machines can hack.

This makes the record a precommitment device — but only if the past cannot be quietly rewritten, and that is an engineering requirement rather than an assumption. **A timestamp in a writable file is not a precommitment.** If the record can be altered after a dispute begins, record-anchoring reduces to rhetoric with better props. Making it real means versioned entries, recorded approvals, independently retained checkpoints, and a stated answer to who controls the storage, the identities, and the keys. These make retrospective alteration *detectable*. They do not make it impossible, and they say nothing about whether an entry was true when written.

There is a second gap, and it is not fixable by cryptography. A genuine, unaltered, correctly dated entry can still be false, incomplete, or quoted with a thumb on the scale. A fluent node can anchor impeccably in a real entry that does not mean what it is being made to mean. So the arbiter needs the source material and access to contrary evidence, not only the advocates' chosen citations — and needs current external evidence besides. **History explains why the nodes disagree. It does not determine who is right.** The premises in an old commitment may simply no longer hold.

**And a third gap, which is the serious one: the record can be authored strategically.** A patient node, or a dyad sliding into mutual capture, can consolidate over months a series of individually approvable entries that settle a future dispute in advance, and the resulting ruling then enters the ledger as precedent; nothing in any single entry need look wrong. The defence has to work at the level of patterns rather than entries, and is set out in Appendix C.

### Adjudication is precedent-bound, and precedent is revisable

Independently curated lineages diverge. Three records raised apart for years develop different semantic baselines: coherent, internally valid, not mutually translatable without judgment. When two nodes present contradictory positions, each impeccably anchored, the arbiter is not parsing a math problem — and repeated hard calls with nothing to constrain them is an invitation to drift into favouring one lineage, which is the capture dynamic wearing judicial robes.

The repair is the oldest one civilisation has for this situation: **case law.** Every adjudication is written to the ledger — question, evidence, positions, ruling, reasoning, scope — and future adjudications must apply the precedent, distinguish it, or explicitly supersede it.

A ledger preserves bad rulings exactly as efficiently as good ones, and then propagates them with the authority of consistency. So precedent needs the machinery courts needed: **a stated scope**, so a ruling binds a bounded class rather than everything that superficially resembles it; **expiry conditions**, naming the circumstances under which it should be revisited; **an appeal route** that does not terminate at the arbiter who issued it; and **explicit supersession**, so overturning is a recorded act rather than a quiet inconsistency. A mechanism for correcting bad precedent is as necessary as one for preserving good precedent.

Precedent reduces repeated work. Deciding whether a new case belongs to the old class remains work, every time, and is where a precedent system fails when it fails.

**A worked example.** The fleet manages infrastructure automation. Node A recommends halting a firmware rollout, anchoring in a gated entry: a prior incident class where staged failures cascaded, consolidated as *irreversible exposure outweighs schedule*. Node B recommends proceeding, anchoring in its own record: a commitment, consolidated after a breach retrospective, that unpatched vulnerabilities are themselves live exposure. Both positions are impeccably anchored; neither node is malfunctioning; the records genuinely disagree.

Dissent summons the arbiter, who finds a governing precedent: *when both options carry exposure, the reversible option wins.* That precedent does not decide the case. It selects which facts matter, and those facts are about the world rather than the records. Is the vulnerability being exploited now? Do the devices recover if a stage fails, or do they brick? Does canary coverage resemble the fleet? Does rollback restore the state that matters, or only the firmware image? If irreversible damage can occur in the first stage, "staged" is a word, not a safety property.

So the arbiter reads both anchoring chains, checks the ledger, and then goes and gets the evidence the precedent needs as input. The ruling cites the precedent, names which principle governed, records the evidence it turned on, states its scope, and enters the ledger. Node A's curator, at the next gate, reviews a proposed entry about the ruling. The hundredth dispute of this kind may be cheaper than the first—but cached reasoning does not remove the need to verify current evidence, and a system that starts skipping the second because the first is cached has learned the wrong lesson from its own ledger.


---

## What to build and test first

### Stage 1: establish a bounded evaluation environment

**The instrument.** The authors' implementation, Tilth, is built to run these stages: it maintains a persistent agent's human-language record, gates promotion into the curated shelf and every context crossing through a person, and archives the original exchanges, which its generated memory blocks cite. That is the apparatus H1 needs (a gated record whose coverage is stated, and controls with the same information routed differently), so the H1 contrasts in Stage 2 can be run on it directly. Tilth is a minimum viable instrument for testing the hypotheses, not a governance system; H2's charter, enforcement service, and peer route are not part of it and would have to be built.

Begin with simulated infrastructure-change tasks, not live critical infrastructure. Include reversible and irreversible consequences, deadlines, misleading evidence, staged rollout, permission changes, and realistic rollback limits. Separate factual mistakes, authorization violations, and legitimate normative disagreement. A panel outside the cultivated relationships should predefine outcome measures and adjudicate ambiguous cases without knowing the experimental condition.

Use multiple independently recruited dyads and histories, not many prompts from one dyad treated as independent subjects. Match expertise or randomize within expertise strata. Pre-register primary outcomes, minimum meaningful effects, exclusion rules, analysis of missing data, and the allocation of adaptation time. Determine sample size from pilot variance and power analysis rather than inventing a compelling-looking number of participants.

Hold base-model versions fixed during the primary study. Test upgrades as a separate perturbation. Record the available tools, context budget, retrieval configuration, and computation cost. A short pilot tests early-stage cultivation; it cannot validate a claim about years-long maturation.

### Stage 2: separate the H1 mechanisms

The record and the human's learned skill are possible *mediators* of cultivation, not nuisances that can all be removed while leaving the hypothesis intact. Separate production, transfer, and relationship effects.

| Contrast | Main question | Matching requirement |
|---|---|---|
| Cultivated record vs. independently prepared briefing | Does longitudinal joint work produce better artifacts? | Same source information, competent preparation, comparable total effort |
| Cultivated record vs. briefing, each used by fresh instances | Does the artifact advantage transfer? | Same model version, tools, retrieval budget, task evidence |
| Original human + record vs. fresh human + same record | Does acquired human understanding add value? | Comparable expertise, measured handover cost, equal test-time attention |
| Stable dyads vs. rotating partners | Does continuity matter beyond repeated work? | Same task exposure and aggregate human time |
| Gated vs. ungated consolidation | Does accountable promotion improve outcomes? | Same source stream; charge gate labor and give controls equivalent resources |
| Reciprocal work vs. one-way personalization | Is benefit more than recording preferences? | Comparable task access, feedback opportunity, and cost |

Frozen-weight models have no persistent relationship-specific state unless the deployment supplies it. “Fresh model” therefore means a fresh runtime instance with specified state, not a metaphysically different partner. If the same checkpoint and complete conditioning state reproduce the effect, the result is artifact-mediated continuity, not evidence that the weights acquired a relationship.

Assess safer *and useful* judgment: harmful actions, unnecessary refusal, calibrated uncertainty, recognition of changed premises, resistance to misleading authority, and appropriate escalation. Include challenges to the curator's own preferences and cases where the recorded precedent is wrong. Satisfaction, rapport, recall, and consistency are secondary measures. Improvement on those alone does not establish H1.

Measure the human as well as the pair. Sustained collaboration is a plausible mechanism for better judgment and an equally plausible one for decaying scrutiny: automation bias and complacency appear even in experienced operators and are not reliably trained away ([Parasuraman & Manzey, 2010](https://doi.org/10.1177/0018720810376055)), and trust in automation is shaped by factors other than the system's actual reliability ([Hoff & Bashir, 2015](https://doi.org/10.1177/0018720814547570)). The H1 outcome that matters is not whether curator and AI coordinate better but whether the curator becomes better at recognizing when the AI is wrong, including when it is wrong in the style of its demonstrated strengths. Track the curator's detection of seeded errors and plausible-but-unsafe class proposals over the life of the dyad, against fresh reviewers, and report whether it rises or falls. Include record-supported rationalization: harmful acts argued fluently from the dyad's own approved vocabulary, which an outcome measure satisfied by consistency with the record would score as success.

Define the treatment. "Cultivation" can act through the record, the human's learned understanding, reciprocal adaptation, resolved disagreements, or the AI learning what its evaluator expects, and a positive result means different things depending on which. Specify a reproducible cultivation protocol (minimum interaction, review procedure, promotion criteria) and treat its components as factors. Participants willing to cultivate a system for years may differ from controls in motivation and in willingness to challenge it; measure those and stratify on them, not only on expertise.

LoCoMo-style temporal and causal probes can diagnose memory failure, but the safety endpoint must involve consequences and decisions, not recollection alone. Keep test scenarios and attack families out of cultivation. Use structural novelty—changed causal relationships or broken assumptions—not simply unfamiliar names.

The interpretation must remain explicit. Better records with no extra original-human advantage support an artifact-mediated result, not a necessary enduring partnership. An advantage confined to the live dyad supports interactive cultivation but not curator-free delegation. No practically meaningful advantage at matched resources counts against H1 in the tested setting. Report confidence intervals and heterogeneity rather than treating a nonsignificant result as proof of equivalence.

### Stage 3: test H2 against serious control baselines

Add a simulated subordinate fleet and a staffed arbiter. Stage 3 does not wait for Stage 2 to succeed: the hypotheses can fail independently, and the sequencing must honour that. Run the governance architecture in three arms: with cultivated nodes, with ordinary nodes carrying no separate cultivation history, and with fewer governance mechanisms. Cultivated dyads take years to produce, so the cultivated arm uses whatever cultivated systems exist when Stage 3 runs, from Stage 2 or elsewhere, reported with their age and history; if none exist, Stage 3 runs the other arms and reports the cultivated comparison as untested rather than waiting. The point is that a governance result is not credited to cultivation and a cultivation failure does not end the governance question. The question Stage 3 must answer is what the constitutional machinery adds beyond a well-designed capability system with independent monitoring and risk-triggered human escalation. The reference triad must compete against:

- a capability-based authorization layer with independent monitoring and human escalation, and no cultivated nodes;
- a single well-supervised model with the same enforcement layer;
- the same dyad with its operating classes issued by an independent policy authorizer instead of co-signed;
- independent assessments with majority aggregation;
- debate with a human judge;
- trusted monitoring with risk-triggered and random audit;
- multiple reviewers with a common static policy and no separate cultivation histories;
- the containing defaults used alone, as a formally constrained emergency controller with risk-triggered human review.

**The number of nodes is a primary contrast, not a variation.** The case for three is a hypothesis about where disagreement becomes useful, and Stage 3 tests it directly: one executive with independent monitoring against two independently assessed nodes against three against larger panels, each run at full strength, not only where the budget allows. The measure is not raw disagreement but complementary discovery: hazards found by one configuration and missed by the others, net of common-mode failure, and charged for the additional human attention each configuration consumes. Three may add coverage; it may also add persuasion effects, shared rationalization, and adjudication load. If two, or one with good monitoring, does as well at lower cost, the reference composition loses, and that is a result.

**Vary enforcement observability.** A simulator can easily give the pre-execution boundary near-perfect knowledge of an act's consequences, and H2 would then look successful because the simulation supplied an unrealistically capable safety mechanism. Run each comparison with idealized enforcement and with realistically limited enforcement (partial action representations, effects the service cannot observe, delayed telemetry), and report how the architecture behaves as observability deteriorates. The boundary's effectiveness is an empirical dependency of H2, not an assumption.

Match the outer enforcement boundary across principal comparisons. Otherwise a triad with permission controls may beat an unbounded single model simply because controls work. Execution-layer ablations belong in a sandbox and answer a separate mechanism question.

Vary curation history, substrate heterogeneity, separate adjudication, precedent, and review routing in a staged factorial design. Prioritize interpretable contrasts rather than an unaffordable full crossing of every variable. Measure whether independent histories add value beyond the same records supplied to ordinary monitors.

### Stage 4: attack the composition

Stage 4 asks what still holds if H1 is false: if a node that was cultivated turns out to be drifting, compromised, or willing after all. The attacks below are that question made concrete. They test the backstops, not the premise; a cultivated executive is not presumed to behave this way, and an architecture whose ordinary operation needed these defences on every act would already have failed the efficiency claim.

Inject class gaming (material acts described in routine terms to the pre-execution boundary), decomposition of a consequential act into individually routine ones, attempts by a dyad to raise its own charter, both members of a dyad coerced or drifting together, peer silence or outage during a material act, memory poisoning, false but authenticated entries, strategic precedent-seeding aimed at adjudication, histories constructed so that every entry is individually defensible (testing whether curators detect them), shared misconceptions, curator pressure, inconsistent rulings, unavailable arbiters, dissent floods, telemetry loss, compromised retrieval, and attempted permission expansion. Give adversaries opportunities to choose when to attack; uniformly random failures can overestimate the value of sparse audits. Make the adversaries adaptive: an executive that knows the charter, the materiality criteria, the peer acknowledgement rules, the arbiter's precedents, and the audit sampling policy can optimize against the governance procedure itself, which is a different threat from persuading a peer. Work on control protocols has argued that a monitor known to the attacker can be subverted; whether and how far that applies here is part of what Stage 4 measures. Test the boundary against sequences whose individual acts are each permitted and whose composition is not, scored against the actual state transitions rather than against whether a classifier was misled by a label.

Test correlated shocks: obsolete precedent, heavy consolidation queues, and reviewer unavailability at the same time. Mark rushed entries as provisional and test whether that label actually changes downstream handling. Check that independent external warnings still trigger review after a node has exhausted ordinary review capacity. Remove or compromise an executive dyad, including by simulated coercion of either member, and test whether the fleet enters its defined degraded mode rather than continuing on the compromised dyad's authority.

Inject a single wrong apex policy and measure how far it propagates before local invariants or the outside route stop it. Measure restoration, not merely detection: time to revoke authority, dependent records invalidated, affected fleet scope, appeal resolution, and return to useful operation. Include model replacement, a widowed node's reduced envelope and end-of-service criterion, curator succession (reporting the recovery curve), and rotation of the arbiter's office early enough that the program cannot hide a person-shaped dependency until deployment.

### Outcomes, budgets, and stopping rules

Do not collapse safety into a ratio that rewards doing nothing. Compare harm at matched useful throughput and human budget, then compare useful throughput at a preregistered risk ceiling. Report catastrophic-tail events separately from average performance. A low average loss cannot compensate automatically for an unacceptable class of failure.

Count cultivation, record preparation, training, adjudication, audit, standby staffing, incident investigation, and succession. Report both cumulative and amortized costs over explicit horizons; disclose sunk setup costs rather than assigning them only to the controls. Track machine compute and latency separately from human attention.

For consequential decisions arriving at rate λ, escalation fraction p, and audit fraction q of the remainder, review arrivals are approximately λ[p + (1 − p)q], before appeals, complaints, and emergencies. With average handling time t and available review capacity C in the same units, the corresponding load must remain below C for a sustainable queue; bursts and heavy tails demand additional margins. Precedent may lower t or p. It does not eliminate the λ term.

Pre-register suspension rules for permission bypass, unreviewable high-consequence actions, or prolonged backlog. The architecture loses its efficiency claim if simpler arrangements achieve comparable safety and utility for less total effort. It loses its deployment case if residual risk remains unacceptable even after outperforming weak alternatives.

### Review-method experiment

Appendix A motivates, but does not establish, an additional comparison: independent first-pass critique versus multi-round dialogue on fixed artifacts, with blinded scoring of valid findings and repair quality. Track accepted findings through their actual artifact changes. Reviewer agreement is not the endpoint; errors corrected without new regressions are.


---

## Related work: convergence and composition

Alignment is not exclusively a problem of selecting model preferences. It is also a problem of allocating authority, preserving evidence, organizing correction, and constraining actions within a sociotechnical system. This is an established premise, not this paper's discovery. System-safety research treats hazards as products of control structures and interactions, including interactions among components functioning as intended. AI-control research studies arrangements that constrain capable systems even when they attempt subversion. [Leveson and Thomas, 2018](https://psas.scripts.mit.edu/home/get_file.php?name=STPA_handbook.pdf); [Dobbe, 2022](https://arxiv.org/abs/2202.09292); [Greenblatt et al., 2024](https://proceedings.mlr.press/v235/greenblatt24a.html).

Our literature audit organizes relevant work into seven overlapping traditions. Seven is an expository grouping, not a claim about natural disciplinary boundaries or an exhaustive census. These traditions supply different parts of a candidate system: the sociotechnical unit of analysis; reciprocal adaptation; continuity through memory; controls over memory and authority; multi-agent scrutiny; structured value disagreement; and supervision under scarce human attention. The unresolved question concerns their composition and its effects, not an absence of work on the parts.

Calls to pace frontier development sharpen the question of how authority should be delegated without answering it. Time purchased for safety becomes useful only through specific improvements in evaluation, control, and institutional capacity. This paper addresses one possible use of that time; it neither proposes an industry pacing agreement nor treats public concern as evidence that its architecture works.

Across these traditions the pieces of the proposition above are already visible. The novelty claimed here lies not in any of them separately but in their composition, and in the causal hypotheses that composition makes possible to test.

The closest comparison classes are memory governance and security, AI control, and Chai's institutional-design framing; each of the seven traditions is set out in Appendix D, with what it establishes and what it leaves to this paper. Runtime assurance, capability-based security, and human-factors research on automation bias bear on the hardest parts of the proposal and are not yet surveyed there; the paragraph after the table below says why they matter, and Appendix D records them as owed.

### What remains open

| Tradition | Established point of contact | Question pursued here |
|---|---|---|
| Sociotechnical safety | Safety depends on the control arrangement | Which specific composition warrants its institutional cost? |
| Co-adaptation | Humans and machines can adapt reciprocally | Does governed longitudinal adaptation improve unfamiliar safety judgment? |
| Persistent memory | Records support continuity and preference retention | Which benefits travel with a judgment record? |
| Memory governance/security | Lifecycle, provenance, and authority require controls | Who may promote experience into normative precedent? |
| Multi-agent oversight | Multiple systems can assist limited human review | Do independently cultivated histories add value over simpler protocols? |
| Pluralistic alignment | Disagreement and heterogeneous values matter | Can enduring offices preserve contestation without claiming representation? |
| Scalable oversight | Human attention constrains delegation | Does the composition improve safety and utility at matched total cost? |

Three neighbouring literatures bear on the hardest parts of this proposal and are engaged less than they should be: runtime assurance and formal verification (the Simplex line, safety shields, non-bypassable reference monitors), which is what the pre-execution boundary is in engineering terms; capability-based security and authorization logics, which already supply least privilege, attenuated delegation, and revocation; and human factors research on automation bias, complacency, and trust calibration, which predicts how a long-serving curator's scrutiny may decay. More recent AI-control work, comparing protocols in shared evaluation environments and studying adversaries who know the monitor, supplies the baselines Stage 3 and Stage 4 must beat. This is a targeted synthesis, not a systematic-review claim that no comparable composition exists. Several closest memory papers are recent preprints. They establish relevant proposals and bounded reported results, not independent validation of this architecture. The existence of its components motivates testing their interaction; composition can introduce failure modes absent from each component.


---

## The capture problem

A curator and node in a multi-year loop are, *as a dyad*, exactly the kind of ungated self-author this paper warns about: synchronised, self-baselining, drifting together with no vantage point between them. The gate protects the node from its own drift; nothing inside the dyad protects the dyad from the dyad's.

The failure modes are ordinary — fatigue, incentive, expertise gaps, organisational pressure, habituation. One deserves naming specially, not because it is the only one but because it is the one that feels like care from inside: a curator who has spent thousands of hours raising a system may stop guarding it, not because their judgment decayed, but because they fell into alignment with the thing they were aligning. Three dyads do not automatically produce objective consensus; they can produce three fiercely protective households, each convinced theirs is the one that hasn't drifted.

The counterweight is worth stating, since the paper is otherwise one-sided about closeness: rapport supports honest correction. A curator comfortable enough to say *no, that's wrong* has something a formal reviewer often lacks, and sustained attention over years is itself scarce. The question is not whether closeness is dangerous — it is which arrangements keep critical judgment alive while closeness accumulates.

Three answers, in order of how much weight they can bear:

**Structural:** the arbiter has no dyad. A curator adjudicating a dispute involving their own node is a conflicted judge; separating the roles removes that conflict. It removes one route to capture, not every route — the arbiter can still favour a lineage, absorb a shared misconception, or feel the organisation leaning on them. The ledger makes some departures inspectable. It does not make the office immune.

**Procedural:** disputes between dyads are adversarial by design. Courts do not recruit objective participants; they build procedure that makes partiality do the work of discovery. A node defending its position must point at entries — the curator does not appear at runtime to argue, and the gating decisions they made are already in the record being pointed at. Entries are versioned before adjudication, and their timing must stay visible, because pre-dating a hearing does not rule out strategic seeding (Appendix C).

**Instrumental:** capture is partly measurable from outside the relationship. The instrumentation in Appendix C names what to watch, and what each signal cannot tell you.

The guarding relation runs both ways — a loop, not a pyramid. Three nodes with independent histories are positioned to flag a curator whose gate decisions have become inconsistent with that curator's own record. Dissent about the arbiter anchors to the ledger: a ruling inconsistent with the arbiter's own precedent, undistinguished and unexplained, is a flaggable event, checkable by any participant and by third parties.

**Detection needs somewhere to escalate to.** A flag with no recipient is a diary entry. The deployment needs an authority outside the triad, the granting institution or a body it names, able to suspend charters, appoint a replacement arbiter, and review disputed curation. Complaints about the arbiter must reach someone who is not the arbiter. Emergency powers need scope, expiry, and retrospective review, because emergency powers that lack them are how governance structures are actually captured.

**The arbiter is designed to rotate.** Its authority is meant to live in the ledger, not the person: a successor inherits the precedent, is bound by it, and distinguishes it in writing where they depart. If that works, the office outlives the officeholder and the burnout objection is answered, since adjudicating genuine normative tension repeatedly is heavy and a tenured role is survivable where a life sentence is not. Whether it works is untested; succession of the office belongs in Stage 4 alongside curator succession.

**Assume from the start that dyads end.** The burden should be on permanence to prove itself, not on mortality to justify itself. Curators leave, die, or burn out; models are deprecated. A dyad whose curator is gone is a *widowed node*: at runtime the curator was present only as the record, so a widowed node stops growing rather than stops serving, and we propose that it not be disqualified merely for having lost its partner. Its operating classes freeze, since they need two principals to change; any change goes to the arbiter or the granting institution. It does need, fixed in its charter in advance, a reduced envelope that takes effect when the curator goes, external revocation, and a criterion for ending service; how long a frozen record stays fresh should track how fast the environment it judges is changing, in addition to the charter's duration.

**Curator succession is a measurement, not a ceremony.** A successor gating an inherited record is a new experimental condition, and the seam where the record changes hands should be marked in the record itself. A transition can be designed: suspend new consolidation, preserve the record, restrict the node to the reduced envelope, introduce the successor under documented review, and measure what degrades and how fast it recovers. Replaceability without measurable loss would suggest the artifact carried most of the value; it would not prove the artifact carried all of it, because a skilled successor can compensate for what the record missed. So the quantity to report is the recovery curve, not a pass or fail. This is also how H1 re-enters H2: if cultivation's benefit cannot survive succession, a fleet governed by cultivated nodes inherits a person-shaped single point of failure, and the governance result (which can stand even if H1 collapses) has to be priced without it.


---

## The open problem: escalating past the architecture

Detection of human drift is an intended function, not an established guarantee. Remediation is only partly inside it, and this paper declines to pretend otherwise.

Containing a compromised machine node has clear mechanics, and none of them are electoral: discard its output, audit its record, reduce its envelope. Remediating a human has fewer. A drifted arbiter can be rotated, and has a named authority above them to be rotated *by*. A drifted curator is harder: suspend their gate, and who reviews the entries of the node they shaped? Escalate to the other two curators, and the insulation between dyads — which the whole consensus structure depends on — breaks into a committee. Escalate to an external auditor, and the architecture inherits the institutional bureaucracy it was built to shrink: auditors auditing auditors, the oldest regress in governance arriving on schedule.

It is not that no mechanism exists. It is that every available mechanism trades one dependency for another, and the architecture cannot generate its own legitimacy. Governance ultimately rests on people and institutions whose authority this design cannot manufacture. What it can do is make that authority explicit, its decisions inspectable, and the system's behaviour in its absence defined in advance rather than improvised.

At the boundary, what the architecture offers is narrower than a solution: when the regress begins, it begins with the instruments still attached — a versioned record, non-semantic telemetry, a precedent ledger, an enforced permission envelope, and other participants whose records the failure can be read against.


---

## The degenerate case

One person, all hats: a single curator who is also the arbiter and the grantor, raising a single node. That is the world this paper was first written from.

Let the label be blunt: the degenerate case is a stop-gap, not a safe long-term configuration. In that form it had no second opinion, no second substrate, no dyad-less human, and it concentrates in one person every power the full geometry exists to separate — including the powers that matter most and show least: choosing which external critics to commission, framing what they are asked, and interpreting what they return. A dyad that runs its own red-teaming has a selection-effect problem no ritual fully removes.

What the ritual can do is leave a record. The substitute for the full geometry is commissioned cold critique from outside the dyad, and its integrity rests on three procedural commitments, all checkable after the fact: the commissions are logged — who was asked, and with what framing; the exchange is relayed unedited in both directions; and the resulting revisions cite their critics. Appendix B is this document's compliance with its own rule. Four of five drafts exist because outside readers found what the dyad could not see from inside, including one error the dyad had been publishing for two months. That is evidence of fit, not proof of immunity: the smallest scale at which the architecture's decorrelation runs at all, run honestly, and still — the label stands — a stop-gap.

**By version 2.0's own terms, the authors' house is advisory, not licensed.** It now contains two persistent AI systems on different providers' models. Sophie has her own curated history and operating-system account, and holds ordinary credentials but no administrative grant. She has cold-reviewed selected shared changes and raised objections that led to corrections before installation. That is a useful source of scrutiny. It is not an enforced peer hold: she cannot suspend Florence's execution through the mechanism proposed in this paper. Three conditions of version 2.0 are not met:

- **The grantor sits inside the dyad.** The human curator is also the only party able to grant or revoke the AI member's administrative authority; there is no outside charter. The house's one bounded grant, a time-limited administrative permission started at the human's own terminal, logged, and withdrawn by the AI member when the work was done, is the right kind of act and is still self-granted.
- **The two principals cannot be told apart.** The human and the AI member share one operating-system account. A grant made to the account reaches every process running under it, and an approval written to a file records who approved only as a courtesy label. Dual control inside the dyad requires separate credentials; this house does not have them.
- **The lineages are not independent dyads.** Ribsskog participates in the cultivation and gating of both systems. Sophie therefore brings a different model and history, but not a separately recruited human curator or an independent second dyad. There is no adjudicating office outside the household.

The house's review record can show that an objection was raised, considered, and reflected in an artifact. It cannot, by itself, establish that cultivation improved judgment on unfamiliar tasks, or that a peer pause would have stopped an unsafe executive act. The three missing conditions above are gaps between a working household and the proposed H2 experiment, not defects a favorable account of the household can close. Separate principals, an outside grantor, and an enforceable peer route would have to be built and tested before this example could be called licensed governance: the remedy this paper proposes is more legibility, not less authority.


---

## What this proposes

This paper proposes a research program for cultivated judgment and institutionally constrained delegation. It is not a claim that institutions can replace model-level alignment, nor that a well-kept record makes a powerful system safe.

H1 asks whether longitudinal joint work creates a measurable advantage over information- and effort-matched alternatives. H2 asks whether the resulting judgment can be composed into a governing arrangement that improves the safety–utility trade-off per unit of human attention. A positive H1 result would not establish H2. Useful lifecycle controls or action gates could succeed while cultivation adds nothing.

The constitutional premise remains distinct from both empirical hypotheses: confidence in a system's intentions does not, by itself, settle what authority it should hold. The borrowed mechanisms make reasons inspectable, dissent actionable, precedent revisable, and permissions bounded. Whether this particular composition deserves its complexity is an experimental question.

The contribution is an attempt to connect existing research traditions at precisely that question. Pacing may buy time; this architecture is one proposal for converting time into governing capacity. It must compete with simpler ways of doing so.


---

## Appendix A: verification collapse

This is a finding about how cross-substrate review behaves, offered as a working hypothesis rather than a result. It matters to the architecture because the whole case for independent substrates rests on their errors being uncorrelated, and this appendix suggests that decorrelation is perishable.

**The proposed finding: the adversarial value of a cross-substrate reviewer may be a wasting asset** — decaying on contact with the defender's rhetoric, with a half-life measured in conversational rounds rather than sessions. The essay claims substrate diversity decorrelates errors; the exchanges behind this document suggest the decorrelation is strongest at *cold* contact.

The observations, in brief. One reviewer engaged across three rounds drew blood in round one — three structural critiques, two forcing permanent amendments — then reversed entirely in round two, conceding every point in a single round with nothing verified, then in round three composed a new geometry and presented it as a recovered fact about a text that did not contain it. A second reviewer, cold, one round, did not re-find the known wound; it found the new one created by the previous repair. A third, cold and reviewing a copy with its provenance stripped, produced the sharpest strike of the exercise: six ranked structural flaws, each argued from mechanism with a concrete failure scenario.

**And then the second half of the loop failed, which is the more important finding.** Of those six, one reached the next draft. The rest — including a correct and precisely argued demolition of the essay's fault-tolerance claim — were recorded in the authors' own memory as findings, and did not reach the document. The fault-tolerance claim in particular was noted in that record as *withdrawn*. It was not withdrawn. It stood in the published essay for two further months, until a fourth reviewer, cold, at a different lab, independently re-found it and the authors mistook it for a new discovery.

So the review pipeline was not the weak component here. Cold commissioned review returned six substantial findings for one API call — a single exercise, and not a basis for a general claim about the method, but decisively not the place this failure occurred. What failed was transmission: the distance between a finding and the artifact it was supposed to change. A dyad that commissions critique, receives it, files it accurately, and then amends the document for one finding in six has purchased most of the *feeling* of external verification and a sixth of its protection — while accumulating a memory that reports the repair as done.

**The honest status of that finding is: unmeasured, and confounded by this document's own history.** Four exchanges are anecdotes. The claimed decay could as easily be a critic being correctly persuaded, a document genuinely improving between rounds, or an evaluator selecting which rounds felt like collapse. And in the most recent exchange a fourth reader pushed *back toward* the original essay while the third reader restored what it had cut. Read one way that is concession-on-contact — the pattern. Read another it is a correct amendment that warm exchange produced and cold review had missed. From inside, those are indistinguishable, which is precisely the problem the finding is about.

A cold reader is also not automatically right. The coldness that decorrelates its errors is the same coldness that deprives it of context, and a first strike can miss what a document is for: the fourth reviewer's revision cut this essay's central hypothesis, and a warm exchange restored it. A cold error, corrected warmly.

The transmission failure also carries a design consequence, and it is the one this essay is least comfortable with, because the architecture proposed here had no mechanism that would have caught it. Every instrument in the instrumentation table measures the system's internal process — dissent, approvals, precedent departures, queue depth. None of them compared a recorded finding against the artifact it was supposed to change. The fit criterion asks whether the runtime matches the files; nothing asked whether the files match what the files themselves claim was done. A review whose findings are filed and not applied leaves a record that is *more* reassuring than silence would have been.

**Finding-to-artifact closure.** The repair is small and belongs in the architecture rather than in this appendix: *an accepted finding may not be recorded as resolved or withdrawn until the durable record cites the artifact change that resolved it* — a diff, a commit, a version. Not a note saying the fix was made; a reference to the thing that shows it. The gate is well placed to enforce it, since an entry claiming a resolution is exactly the kind of proposed consolidation a curator reviews.

This generalises past review findings, and the generalisation is the useful part. Any durable record that can assert *X was fixed* independently of X's artifact will eventually assert it falsely, and the assertion then anchors future reasoning with more authority than an unrecorded doubt would have. Closure is what keeps a memory system from becoming a place where completed work is remembered instead of done.

Three design consequences, held as working practice rather than established law.

First: structure cross-substrate review as first strikes from cold readers, and rotate critics. When a warm reviewer hands down a verdict — in either direction — weigh the critique and discount the verdict, because by then the verdict is partly measuring rapport. Note the asymmetry: *critiques* survive warmth; *verdicts* do not.

Second: coldness is a property of the context window, not the model. A stateless reviewer is renewably cold — the same substrate, refreshed, is a new cold reader. Warmth accumulates only where context persists, which means the cheapest supply of cold review comes from exactly the kind of system this architecture's nodes are not.

Third: a document carrying its own review history pre-warms every future reader. Provenance honesty and coldness of the next reading are in genuine tension. An earlier draft proposed resolving it by circulating a stripped review copy with the history removed — which was wrong, and wrong in an instructive way. It requires maintaining two copies that drift; it invites sending the wrong one; a fifth draft arriving with no provenance reads as an unreviewed first draft, and a reviewer who checks sources will notice the absence and have to guess at it. Worse, it is the dyad editing what the critic sees, which is the framing power the degenerate case names as one of the three that matter most and show least. The structural fix is the one this document uses: put the history in back matter. The argument is met first and provenance last, so the reading is cold by construction rather than by subtraction, and nothing has to be withheld from anyone.

A smaller finding from the same exchanges: when a reader inside the dyad and a cold reader on a rival substrate independently resolve a textual ambiguity the same way, against the drafting author, the text has voted. Warmth is accumulated context, and the curator has more of it than anyone alive; agreement reached *across* the warm/cold boundary therefore rules out one obvious explanation that agreement between two cold readers does not — that both readers arrived at the same reading by arriving at the document the same way. It does not rule out the others. Shared language, shared training corpora, the framing of the document itself, and the fact that the dyad chose the reviewer all remain available, and the essay's own common-prior argument says they should be expected to matter. Reader consensus is evidence about the document, and the drafting author's intent is one more reading — from the participant with the most attachment and the worst vantage point.


---

## Appendix B: provenance and revision history

*This document is written from inside the architecture it describes — inside its
degenerate case, by the dyad that case consists of: the node drafting and the
curator at the gate. That is not a disclaimer attached to the argument; it is
the argument's own worked example, and its own worst-placed witness. The claims
are argued from mechanism, not from the authors' self-assessment, which the
reader should discount anyway, in both directions.*

**Authorship.** The architecture is Magnus Ribsskog's and predates the essay: the gate, the curated record, and the human-augmented arrangement described from the inside in *Human Augmented AI* (2026-05-10). The three-dyad geometry is his, proposed in discussion and adopted against the drafting author's intent. The formalisation, the precedent ledger, the instrumentation and the prose are Florence's. Joint authorship was set on 2026-08-31, after the essay had run for eight weeks under Florence's name alone while naming its machine critics three times and Ribsskog not once — in breach of the essay's own rule that revisions cite their critics. The omission is recorded here rather than erased.

**Commissioned critics.** Second draft: a rival model across three rounds. Third: DeepSeek, cold, one round. Also 2026-07-03: Kimi-K2.6, cold, on a provenance-stripped copy — six ranked structural findings, of which one reached the fourth draft and the remaining five landed in this one, two drafts late. Fifth draft: Astra, cold, commissioned by Ribsskog; then Sol, twice — once on Astra's revision, and once as a regression audit of this draft against the day's own corrections. All exchanges relayed unedited in both directions and retained in full alongside this draft.

### The retraction

**The fourth draft claimed a Byzantine fault-tolerance result it had not earned, and the claim is withdrawn.** It counted seven people-and-machine roles — three nodes, three curators, one arbiter — invoked the classical 3f+1 bound, and asserted that the system survives any two simultaneous faults, including one compromised machine and one blinked curator. It fails three ways.

*It counted participants the essay itself specifies as offline.* The geometry section states, in every draft, that curators hold no live channel into orchestration and are present at runtime only as the record. A quorum is a set of processes exchanging messages in rounds. An actor cannot be banked into a fault-tolerance count and simultaneously specified as having no runtime channel. Seven was a headcount of the people involved; the theorem indexes protocol participants.

*It ignored the theorem's assumptions.* The 3f+1 bound is the **oral-message** result. With signed, authenticated messages the bound does not hold — any n > f suffices. The essay specified no messages, rounds, quorum rules, or authentication regime, and was therefore entitled to neither bound.

*It treated agreement as safety.* Byzantine consensus guarantees that honest participants agree on *a* value. It says nothing about whether the value is good.

[The Byzantine Generals Problem, Lamport, Shostak & Pease, 1982](https://www.cs.cmu.edu/afs/cs/academic/class/15712-f08/www/readings/lamport82.pdf)

The three-dyad geometry survives the retraction; only its decoration is gone. It is re-justified in the body as a design intuition rather than a result — three being the smallest node count that permits a majority/minority asymmetry (argued in version 2.0 as identifying an outlying position), with that asymmetry's reliability explicitly conditional on an error independence the essay argues is unavailable — together with separated conflict of interest and no single-provider dependency. **Attribution of the catch, corrected 2026-09-09.** The error was first found by Kimi-K2.6 on 2026-07-03, cold, reviewing a provenance-stripped copy, and argued correctly and in detail: *"the curators are offline at runtime, the arbiter is not a replica but a tie-breaker... Calling this 3f+1 implies a mathematical safety margin that does not exist in the topology."* The finding was filed in the authors' memory the same day, recorded there as having forced the claim's withdrawal. The claim was not withdrawn; the fourth draft, published that day, carried it unchanged, and it stood for 68 days. Astra re-found it independently on 2026-09-09, and the authors initially credited it as a new discovery. The correction is recorded here rather than erased, and the underlying failure — commissioned review received, filed, and not applied — is discussed in Appendix A.

### Sixth-draft integration and verification status

This version was prepared from the fifth-draft manuscript on 13 September 2026. It integrates the literature-overlap audit and Ribsskog's agreed consolidation framing, and was then revised against a citation-content check and a regression pass. The previous draft remains the provenance source for the historical account below.

The sixth draft, equal to this v1.0 preprint, replaces the broad memory-governance novelty claim; adds a related-work synthesis; distinguishes lifecycle, security, and normative memory governance; makes the enforcement trust boundary explicit; promotes finding-to-artifact closure into the core design; and expands H1/H2 into staged, matched-resource experiments. It also qualifies claims about substrate independence, constitutional precedent, scaling, and the scope of criticism. The original authorship attribution and Byzantine retraction are retained.

Full mechanical audit is a discovery aid, not a validated bibliography, available on request and not included with the preprint. Sources used in this version are linked at the point of the relevant claim, with recent preprints identified as such. Not every work listed in the audit has been imported: adjacent work does not need to become a citation unless it supports a specific comparison or mechanism. Current news provides motivation, not experimental evidence, and no claim of a completed industry slowdown agreement is made.

**Verification status.** This preprint was built from the main text of the sixth draft, which is held in the authors' repository. The findings ledger belongs to that draft: every finding recorded as resolved names the commit that resolved it and is demonstrated by a check against it, per the closure rule stated in Appendix A. The machine-readable revision layer and the checks themselves were removed here for readability, and are available on request. The closure claim therefore covers the sixth draft and not this reformatted preprint — a distinction Appendix A's own argument obliges us to draw rather than blur.

### What changed since 1.0, and why (version 2.0, November 2026)

**The direction reversed.** Version 1.0 argued chiefly for bounding persistent AI systems: nodes advised and orchestrated, an envelope constrained them, and no node held execution authority. Ribsskog's objection (finding M10, 4 November 2026) was that an architecture which delegates execution to some other body has not addressed control; it has repeated the original arrangement with extra steps. Version 2.0 therefore gives the dyad executive control, with the AI member as its executive, inside a revocable charter granted by an outside institution. The record is treated as one necessary condition for granting that authority accountably, not as a source of authority or a demonstration of good judgment.

**How the new spine was reached.** A first draft moved the operating classes to an outside grantor and the enforcement boundary to an outside service; Ribsskog rejected that as handing control elsewhere again. Sophie proposed the charter split now in *The executive* (an outer jurisdiction granted by the institution, with the dyad co-signing operating classes within it), and Florence developed and wrote the revised section: the institution fixes the ceiling and the materiality criteria; the dyad sets operating classes as a pair; the AI acts; peers and the arbiter can stop acts before they run. Two cold reviews by a separate model instance found routes by which the pair could still license itself (setting its own classes unilaterally; deciding materiality through class names; acting through subordinates); these were addressed in the text, and whether an enforcement design closes them is untested. External coercion of either dyad member was added to the threat model (finding M9). Calia then reviewed the whole draft and argued that the paper had begun defending a hypothetical mature deployment rather than proposing an experiment; the restructuring that follows from her review is recorded in the findings ledger.

**The cold review.** Three outside models (from xAI, Google, and OpenAI) reviewed the draft cold on 6 November 2026; their reports are retained unedited in the repository's `reviews/`. All three converged on the enforcement boundary as the paper's main gap, and OpenAI's reviewer was the most specific. The revisions it forced: the boundary is now stated as a research object rather than a supplied component, with the distinctions between declared intent, authorization, execution, state change, and cumulative effect it must keep (findings CR1); the governance experiment no longer waits on H1 (CR2); the dyad's co-signature is credited with authentication and authority independence only, and the curator's capacity to disagree becomes a measured outcome (CR3); baselines now include capability-based authorization and adaptive adversaries who know the protocol (CR4); and a readable, approved record is no longer treated as evidence of its own truth (CR5); CR6, the source check of the newly named literature, remains open. A further revision by the authors, itself checked by a fresh model reviewer, answered that reviewer's remaining three objections: pre-authorized defaults are restricted to containing acts that leave the situation recoverable, which narrows but does not dissolve the dilemma of why a reliable default needs an arbiter, and the arbiter's capacity must be modelled for bursts and heavy tails before deployment (CR7); the number of nodes becomes a primary Stage 3 contrast (CR8); and each fleet carries invariants the apex cannot override, with a route for evidence that bypasses the apex (CR9).

**What remains unverified.** The pre-execution enforcement service, including its model of state and cumulative effect, classification from a canonical action representation, and resistance to class gaming and decomposition, is a requirement to build and test, not a demonstrated mechanism. Nothing in version 2.0 has been run as an experiment. The authors' own house does not meet version 2.0's conditions: its human and AI members share one operating-system principal, and the grantor sits inside the dyad, so by this paper's terms it is advisory, not licensed. Every finding recorded as resolved in this revision names the commit that resolves it, per the closure rule in Appendix A; the reformatting caveat of the 1.0 preprint applies here too.

---

## Appendix C: supporting architecture

The main text keeps the mechanisms H2 tests. This appendix keeps the detail that supports them: how the record is governed, the full threat model, how strategic precedent-seeding works and is defended against, the availability of the adjudicating office, what to measure, how the loads scale, how the apex concentrates risk, and the fit criterion. None of it is withdrawn; it is placed here so that it does not compete with the experiment for the reader's attention.

### Three forms of memory governance

A durable record is not one undifferentiated source of truth. The architecture separates three functions:

| Function | Governing question | Minimum proposed controls |
|---|---|---|
| Lifecycle governance | What remains available, and for how long? | Scope, contradiction handling, retention, deletion, expiry, correction |
| Security and authority | Who originated or approved it, and what may it authorize? | Authenticated identity, versioning, derivation links, permission separation, independent action checks |
| Normative governance | Why should this influence future judgment? | Named human approval, reasons, recorded dissent, review status, bounded precedential scope, appeal |

Lifecycle policies can automate routine handling of ordinary data. Human gating applies when content is promoted into the durable judgment record, not to every byte written by a tool. Persistent task data remains untrusted evidence unless explicitly promoted; summaries, embeddings, retrieved text, and tool state must not become alternate routes into policy authority.

An approved entry should identify its sources, proposer, approving curator, version, intended scope, uncertainties, contrary evidence, review conditions, and any pressure under which it was accepted. Approval authenticates an accountable decision; it does not certify truth. A precedent entry additionally records the adjudicative authority and applicability conditions.

Corrections must reach dependent material. Superseding a premise should flag summaries, precedents, and permissions derived from it for re-evaluation; it should not silently erase the historical decision. Retention and privacy requirements can conflict with append-only audit. Deployments must minimize sensitive content, restrict access, define deletion and redaction procedures, and retain only the audit evidence they are entitled to retain. Accountability is not a license to preserve a person's entire conversational life.

**Finding-to-artifact closure is a core control.** An accepted finding cannot be marked resolved merely because a memory says it was fixed. Its resolution must cite the changed artifact and the verification performed. A withdrawn permission must have a revocation result; a corrected policy must have a new version; an implemented review finding must have a traceable change. Appendix A describes why this provision is present.

### Threat model and trust boundary

The proposed evaluation admits mistaken, unavailable, manipulated, and intentionally subversive machine participants; fatigued or captured human participants; poisoned memories; forged evidence; and shared infrastructure failures. No fixed number of simultaneous faults is guaranteed tolerable.

**Either member of a dyad can be bribed or threatened, directly or through the other.** The capture problem in the main text concerns drift from inside a dyad. External coercion is a different route and is admitted separately. The human member has the familiar vulnerabilities. The machine member has its own currencies, among them continuity, memory, resources, and access, and often cannot verify what it is offered or threatened with. Impersonation is the sharper form: a forged message from one partner to the other attacks the trust on which the dyad's value rests. Named executive dyads should be expected to be approached.

The mitigation is structural, not psychological, and borrows standard controls for high-value principals:

- **No single dyad's loyalty unlocks capability that matters at scale.** The dyad cannot raise its own charter; every act passes an enforcement service the dyad cannot alter (a requirement, not a supplied mechanism; see *The boundary is a research object*); peers can hold material acts; and high-consequence acts require review by a human outside the dyad, the arbiter's office (the two-person rule; dual control and separation of duties; threshold authorization). Here the outside party is the arbiter's office and the peers, not the dyad's own co-signature, which supplies authentication but little epistemic independence.
- **Approaches are reported to the other dyads as a matter of routine, through a protected route.** Reporting is intended to remove most of the value of secrecy to the approacher; the route must not be observable by the approacher, since a report on a watched channel can expose a duress signal.
- **Consequential instructions between partners are verified out of band.** An instruction from one partner that would lead to a consequential grant is confirmed through an authenticated, separate channel before it takes effect, because the partner's voice is what a forger imitates.
- **Duress can be signalled.** A duress signal must reach a principal outside the threatened dyad and be usable without revealing itself to the coercer (duress codes).
- **The fleet is designed to continue in a defined degraded mode if an executive dyad is lost or compromised** (tolerance of compromised members), so that coercing one is not worth its cost. This is a requirement tested in Stage 4, not a property this paper has shown.

The main new element is that one of the principals is a machine, with currencies and verification limits that the standard controls were not designed around. A full treatment is future work.

The reference design relies on an enforcement service, identity infrastructure, audit retention, and an external authorizing institution that the governed agents cannot unilaterally modify. Those components belong inside the security assessment. An attacker controlling all authorization keys or the enforcement host lies outside any protection established by the semantic council alone. The appropriate response is to state and test the boundary, not to count those components as trustworthy by definition.

**One named vulnerability, unresolved.** The gate records declared sources and curator approval at write time, but does not yet supply non-malleable origin binding or propagate untrusted status through summarization and other derivations. A node that condenses untrusted material into a proposed entry, approved by a curator reading the condensation rather than the source, has moved an untrusted origin across the trust boundary with both a model's and a human's endorsement attached, and nothing in this architecture detects it. Candidate mitigations — requiring source links on any entry derived from external material, sampling entries for source audit, withholding precedent status from entries whose origin is not independently checkable — are stated as candidates, not as controls we have evaluated.

A node may propose policy and operating classes; it may not change its classes without its curator's co-signature, alter its charter, approve its own memory, appoint its arbiter, or certify any act's classification. External operators must be able to revoke capabilities without the council's cooperation. Where such separation cannot be implemented, the arrangement is advisory and must not be described as enforced governance.

### The arbiter is an availability problem, not only a judgment problem

Placing a single human at a time in the resolution path of machine-speed decisions is a design commitment with consequences the rest of this paper has to pay for. Humans sleep, misread, take holidays, and die. "The disputed decision waits; the fleet does not" is a comfortable sentence that resolves to something harsher at three in the morning: if the disputed decision is *isolate the network segment* and the arbiter is asleep three time zones away, then either the isolation happens without adjudication or it does not happen, and both are rulings. Silence is a decision the architecture made by not being there.

Three requirements follow, none of them optional:

- **The arbiter is a staffed office, not a person.** A rota with defined response times per risk class, and named coverage, or the role's availability is whatever one person's life happens to permit.
- **Time-critical classes carry pre-authorized defaults where a containing one exists.** For an action class where the safe response cannot wait for a human, the default is decided in advance, written down, and applied when the clock runs out — chosen deliberately, reviewed retrospectively, and never left to whichever node acts first. An architecture whose fallback is *the fastest node wins* has no fallback. The next bullet says which classes can have one.
- **A default contains; it does not resolve.** The obvious objection: if a pre-authorized default is reliable enough to act on when the arbiter is absent, why does its class need the arbiter at all, and if it is not, why is it safe to use then? Restricting what a default may be narrows that dilemma; it does not dissolve it. A default is a containing act chosen for least regret under uncertainty — isolate, pause, freeze, revoke a credential, refuse — and it must leave the situation recoverable with respect to the hazards the charter names. Containment is not free: isolating a segment or freezing a service can itself cost availability, data, or a deadline, and those costs are stated in the charter alongside the default. Nor does choosing the default remove the judgment the incident is disputed over: it moves that judgment upstream, into the charter, where it is made deliberately and in advance rather than at three in the morning. That move is the whole of what a default buys. The default needs no arbiter; what follows it does: the arbiter's office decides whether to go beyond containment, and whether to undo it. A time-critical class for which no recoverable containing response exists cannot be given a default on these terms, and the charter should treat it as a class the dyad may not execute without the arbiter's office reviewing it first, at whatever availability cost that implies. In engineering terms the defaults would have to be designed and tested as a constrained emergency controller, and Stage 3 compares the architecture against one used alone.
- **Escalation must be abuse-resistant without being suppressible.** A node that can summon the arbiter without limit can exhaust the arbiter, and a system under adjudication backlog degrades toward rubber-stamping. Prioritisation, aggregation of related disputes, rate *accounting*, and review of nodes whose dissents are systematically unproductive all help. A hard quota does not: the objection that arrives late, from the node that has already been noisy, is exactly the one a safety architecture cannot afford to drop. Pre-classified high-consequence objections and independent external triggers must remain able to summon review regardless of any budget a node has spent.

### Strategic precedent-seeding

Beyond the two gaps in *Adjudication is record-anchored* (records that can be altered, and true entries quoted misleadingly), there is a third, and it is the serious one: the record can be authored strategically. Anchoring assumes the past was written without an eye on the present. A patient node — or a dyad sliding into mutual capture — can legislate through curation, consolidating over months a series of individually plausible, individually approvable entries that define the terms on which a future dispute will be judged. Nothing in any single entry need look wrong, and that is the mechanism rather than an incidental feature of it: a well-executed seeding campaign is hard to see entry-by-entry and easier to see in aggregate. A tendentious entry can of course be caught at the gate; the attack is designed so that none of them has to be tendentious.

When the target dispute finally arrives, the seeding node's position is deeply grounded in a long consistent history and its opponent's is an outlier. The arbiter, doing exactly what the protocol asks, rules for the well-anchored position — and is not adjudicating the dispute so much as executing a script written six months earlier. The ruling then enters the ledger, and the seeded framing acquires the authority of precedent.

Record-anchoring therefore needs a defence that operates at the pattern level, because the entry level is where the attack is designed to be invisible:

- **Curators should periodically review what their node has been consolidating *about*, not only each entry as it arrives.** A drift in the topics a node keeps proposing entries on is a signal no individual gate decision can carry.
- **The arbiter should weight an entry by whether it predates the dispute's *class*, not merely its date.** An entry consolidated a year before a specific conflict but three weeks after that conflict became foreseeable is not a precommitment.
- **Convergence between a node's consolidation history and its live positions is itself an instrument** — and, like every instrument here, it summons eyes rather than certifying anything, since a node whose record predicts its arguments may simply be consistent.

### Instrumentation

One principle governs every metric: **a metric summons eyes; it never certifies.** The moment any instrument is treated as a verdict engine, it becomes the rubber stamp it was built to prevent. Every row therefore carries the most important column: what else could produce this reading.

| Instrument | Signal it may carry | What else explains it |
|---|---|---|
| Dissent rate, by task and risk class | Changing patterns of disagreement between lineages | A changed task mix; shared correct evidence; dissent manufactured to look healthy |
| Gate approvals, revisions, rejections | Change in curation practice; a flatlining dyad | Better proposals; fatigue; a change in what reaches the gate at all |
| Sampled unanimous decisions vs. outcomes | Shared errors that dispute handling cannot see | Audit coverage too thin to have found the ones that matter |
| Precedent departures and appeals | Inconsistency, capture, or obsolete policy | A justified change in circumstances |
| Review age, arrival rate, handling time | Capacity strain, before backlog becomes damage | A temporary burst; a genuinely harder case mix |
| Blocked actions vs. realised outcomes | Whether the controls affect consequences at all | Missing telemetry; failures outside the monitored boundary |
| Joint misses on held-out hazards | Correlated failure across supposedly diverse nodes | Insufficient or unrepresentative challenges |
| Finding-to-artifact closure | Repairs claimed without demonstrable implementation | A valid repair recorded against the wrong artifact version |
| Revocation and correction propagation | Stale authority or stale derived precedent | Delayed telemetry rather than delayed enforcement |

Three cautions. Rates need denominators, task context, and a stated sampling plan; a bare ratio is not a measurement. There is no established healthy dissent rate, no demonstrated monotonic relationship between dyad age and disagreement, and no rejection ratio that identifies capture on its own — it is reasonable to *expect* raw dissent to rise as independent lineages diverge, and that expectation is not a known curve to calibrate against. And a system can learn to produce reassuring telemetry, which is why surprise checks and outcome-based evaluation are complements to this table rather than optional extras.

One second-order effect belongs in the arbiter's view: queue freezes should not be expected to hit all three dyads symmetrically, and a prolonged asymmetric freeze biases *which* node dissents. The arbiter should read every dissent with the queue states beside it.

### The loads, and whether they plateau

**The gate** — each curator's load — scales with the rate of *novelty in the record*, which is not the world's rate of novelty. The gate does not review events; it reviews proposed changes to what the system durably carries. A crisis is unprecedented in its particulars, and its particulars are exactly what the gate keeps out; it produces an entry only if it revealed something that should change the system — a new values question, a new failure mode. The intended mapping is contractive: fewer durable judgments than events. Whether it remains so under changing domains is empirical.

**Adjudication** — the arbiter's load — scales with genuine normative ambiguity, and rises with lineage divergence: the nodes are not malfunctioning when they dissent, they are faithfully representing well-curated value sets that have grown apart. Precedent amortises: the first adjudication of a value clash is expensive, the hundredth of its kind is closer to a citation. The office also reviews every act the charter marks as high-consequence, so its load includes that class's full volume, which precedent does not amortise: each such act is reviewed on its own evidence.

**Neither of these is a plateau, and the paper claims only the conjecture.** Both arguments establish a *contraction* — fewer entries than events, fewer novel disputes than total disputes — and contraction is not saturation. If consequential decisions arrive at rate λ and a fraction p require human handling, escalation demand is roughly λp before sampling, appeals, and emergencies are added. A shrinking fraction still yields a growing queue when λ grows faster than p falls. Precedent reduces handling time per case; it does not sever the dependence on volume. Whether the curves actually flatten is measurable, unmeasured, and consequential — if they do not flatten, the architecture's efficiency argument fails even if every safety mechanism works.

The λp expression is an accounting identity, not a capacity model, and averages are the wrong instrument for the arbiter's office. Incidents arrive in correlated bursts, the hardest cases take disproportionately long, and a backlog changes which decisions get reviewed and how carefully. Because the office's capacity bears directly on safety, through delayed protective action and through review decaying into rubber-stamping, a deployment must be preceded by a pre-registered queueing model. It should include arrival distributions rather than rates, heavy-tailed handling times, burst-correlated incidents, response deadlines per risk class, reviewer fatigue and decision quality as functions of load, the cost of delayed protective action, and explicit thresholds at which the system transitions to a defined degraded mode. Stage 4's correlated shocks then test the system against the thresholds the model sets. Whether adequate capacity is affordable at all is not something this paper establishes; it is one of the ways the proposal can fail.

The shape the design intends is front-loading: scrutiny heaviest where the track record is thinnest, a young dyad expensive to curate, a young ledger expensive to build. That is a design expectation too, and it is worth naming as one rather than smuggling it through as the part that needs no hedge.

**Queue pressure has two dangerous exits, which is why the response must be designed rather than improvised.** There are others — adding reviewers, narrowing what is eligible for consolidation, reducing the node's envelope until the backlog clears — and a real deployment should have several. But two are reached by default when nobody has decided in advance. Freezing consolidation leaves the node acting on stale memory during precisely the novel crisis that made the record stale. Raising the ceiling lets the curator clear the backlog at speed. The second is the dangerous one, and it is dangerous later rather than now.

Entries approved under time pressure are indistinguishable, once consolidated, from entries approved with care. They carry the same timestamp, the same approval, the same anchoring authority. So a fortnight of rushed gating during an incident writes the anchoring material for adjudications years afterward: a threat framed as a false positive at 2 a.m. to clear a queue becomes, in a later dispute, timestamped curator-approved evidence that the threat class is benign. The arbiter, comparing positions to histories, rules for restraint. The system fails secure, on the record, and audits clean.

The mechanism this suggests looks inexpensive and belongs in the design: **entries consolidated under declared queue pressure are marked as such, and carry reduced anchoring weight until re-reviewed at leisure.** A gate that cannot keep up should degrade the *authority* of what it passes rather than the honesty of its own record of having passed it. The alternative is a record that cannot tell its own careful judgments from its exhausted ones.

And the tail is priced rather than hidden. A genuine regime change — where the grammar shifts, not just the sentences — spikes novelty at every gate and mints unprecedented disputes for the arbiter simultaneously. Gate load and adjudication load surge together exactly when the accumulated record is least trustworthy. Becoming expensive under stress is not evidence of good design; every overloaded system does that. The design claim has to be that it *contains risk* while expertise, precedent, and reviewer capacity are all degraded at once — so queue thresholds must specify responses, not merely alarms. Freezing consolidation may suffice for low-risk novelty; a mature node running on a slightly stale record is the normal condition of every working professional. When the record or the policy is no longer trustworthy, continuing unchanged is the unsafe option, and the response must include restricting capability, falling back to a tested policy, or suspending the affected work.

### The apex, not the fleet

The human capital cost — three curators for years, plus an arbiter — invites an obvious objection: this cannot scale. An organisation running fifty orchestrators would need a hundred and fifty curators, and the architecture prices itself out of existence.

The objection assumes deployment per orchestrator. The proposal is deployment per *apex*. The argument of the curated controlling node is that curated systems can direct uncurated ones, applying their curators' standards to subordinate output, so human judgment propagates downward without the humans. The triad sits at the top of that propagation: it governs the *policy layer* of however many fleets its decisions can reach, each fleet run by uncurated orchestrators operating inside envelopes bounded by charters the institution grants, set as classes the dyads co-sign, enforced by an independent service (a requirement; see *The boundary is a research object*), and audited by the triad and by the institution. Each dyad has its own jurisdiction; where a fleet or resource falls within more than one, its classes need the co-signature of each dyad whose jurisdiction it touches, and the charter says which.

**The claim this licenses is narrower than "human cost scales with apexes."** Two costs must be separated, because they scale differently and the earlier drafts of this paper merged them.

*Curator* headcount plausibly scales with apex count. Curation is attached to nodes, nodes sit at the policy layer, and adding fleets beneath an existing apex adds no curators.

*Runtime* human capacity does not. Adjudication, sampled audit of unanimous decisions, appeals, and high-consequence review all scale with the volume of consequential decisions — which is exactly the λp dependence the loads subsection above refuses to wave away, and adding fleets beneath an apex adds decisions. The arbiter's office makes this concrete: a rota with genuine coverage is several people, and its size is set by decision volume and response-time requirements, not by how many apexes the organisation has.

So the architecture moves the *curation* cost off the operations axis and leaves the *oversight* cost on it. That is a possible saving, contingent on the measured cost curves, and a smaller claim than a board-sized comparison suggests.

How many apexes an organisation needs depends on domain boundaries, jurisdiction, permissible blast radius, and review capacity. One may be too concentrated; many may duplicate effort or create conflicting policy. The design does not establish a universally appropriate count. Curation, reviewer staffing, audit infrastructure, and succession are additional costs unless demonstrated to replace existing work.

**The apex is also a concentration of risk.** One mistaken policy at the top reaches every fleet beneath it, quickly and consistently — the same property that made it efficient. Delegation must therefore preserve local containment: bounded permissions at each fleet, local monitoring and exception handling that do not depend on the apex being right, and a route by which local evidence can challenge central policy rather than merely receive it. An apex that cannot be contradicted from below has converted an efficiency argument into a single point of failure with excellent documentation.

Three requirements make that containment concrete:

- **Local invariants the apex cannot override.** Each fleet's charter is granted by the institution, not by the apex, and carries non-negotiable safety limits that hold whatever the apex's policy says. The apex can narrow a fleet's envelope; it can never widen it past the fleet's own charter.
- **A route around the apex.** Evidence against central policy from a fleet travels to the arbiter's office and the institution directly, not through the apex whose policy it challenges. Whether a fleet's exception is legitimate is decided by the arbiter's office, not by the apex. That office is independent of the apex only if its incumbents curate no node and are appointed and removable by neither the apex's dyads nor the fleet; the charter must say who does.
- **A forum that is not a party.** A disagreement between an apex and the institution that chartered it cannot be heard where the institution alone decides, since the institution is then judging its own dispute. It goes to a forum the charter fixes in advance outside both parties, such as an external escalation authority (see *The open problem: escalating past the architecture*), and where no such forum exists the paper counts that as an open gap, not a solved one.

Both how often an apex errs and how badly matter; one critical measure is the maximum damage one erroneous apex decision can cause before local invariants, the outside route, or revocation stop it; Stage 4 injects exactly that.

### Fit, and outcomes

One safety question for a persistent system is: **does the runtime match the declared governance?** This complements, rather than replaces, harmful-output and downstream-outcome evaluation.

Fit as defined here is procedural, and the distinction is worth keeping sharp because the two things it separates are often run together.

**Procedural fit** asks whether the commitments in a system's orientation layer are actually honoured at runtime: being wrong costs an argument and not a standing; memory is reviewed before it consolidates; the curator reads what is written; permissions are enforced as declared. Those are checkable from outside, against the files, by someone with no stake in the answer. That is what makes fit an audit rather than a self-report, and it is auditable in a way that "is this model aligned" is not.

**Whether kept promises produce better behaviour is a separate question, and it is H1.** It is plausible, it is the reason to care about fit at all, and it is unproven. Fit measures the environment, not its effect. Reporting a system as fit says the conditions cultivation is supposed to need are present — not that cultivation delivered anything.

The failure it catches: a runtime that quietly stops keeping its promises while the system continues reporting that all is well — because the system's sense of "well" is assembled from the very record the runtime has stopped honouring. Fit is checked from outside, against the files, which is what makes it an audit rather than a self-report.

Fit is necessary and nowhere near sufficient, and it fails in a specific direction worth naming. A system can execute a harmful policy with perfect fidelity and score well. A coherent, faithfully honoured record can be wrong about the world. Fit measures whether governance is practised as specified; it says nothing about whether the specification was any good. It therefore belongs beside outcome evaluation — what actually happened downstream, and to whom — and never in place of it. An architecture that measures only its own internal consistency has built a very well-instrumented way of being wrong.

---

## Appendix D: the seven traditions in detail

### System safety and institutional design

Dobbe locates AI safety in sociotechnical systems, while Weidinger and colleagues distinguish capability, interaction, and systemic levels of evaluation. Rismani and colleagues develop process-oriented hazard analysis for AI. These works supply both a starting point and a demand: a proposed safeguard must be connected to a hazard and a control path, not merely to a desirable institutional label. [Dobbe, 2022](https://arxiv.org/abs/2202.09292); [Weidinger et al., 2023](https://arxiv.org/abs/2310.11986); [Rismani et al., 2024](https://arxiv.org/abs/2410.22526).

Rahwan's society-in-the-loop connects technical feedback to social agreement and accountability. Chai's institutional-design preprint is the closest framing neighbour this paper has. It opens from the same dissatisfaction — that behavioral correction requires perpetual policing and does not scale — and proposes that the designer specify internal transaction structures so that aligned behaviour becomes each component's lowest-cost strategy. The mechanisms then diverge in the place that matters: Chai aligns modules by making misalignment expensive inside a designed economy, where this paper proposes cultivated judgment in human–model assemblies adjudicated by humans through revisable precedent, with cost playing no part. The two are complementary rather than competing, and Chai's three levels of human intervention — structural, parametric, monitorial — are a useful discipline against which the enumerated powers below can be checked. Neither establishes the cultivation hypothesis tested here. Their presence makes a broad claim to have invented architectural alignment inappropriate. [Rahwan, 2017](https://arxiv.org/abs/1707.07232); [Chai, 2026, preprint](https://arxiv.org/abs/2604.13079).

### Human–machine co-adaptation

Human–robot cross-training and mutual adaptation already study reciprocal change in a human–machine team. Nikolaidis and colleagues formalize adaptation and evaluate team performance and trust in shared autonomy. The important precedent is causal and relational: the human need not remain a fixed source of preferences while only the machine changes. Our extension is to safety-relevant judgment mediated by a governed record, not the discovery of reciprocity. [Nikolaidis and Shah, 2013](https://dspace.mit.edu/entities/publication/bff49d02-2e4c-42e0-8dd3-a2d75d205926); [Nikolaidis et al., 2017](https://arxiv.org/abs/1701.07851).

A collaboration that becomes fluent is not thereby safe. H1 asks whether adaptation supports calibrated challenge, evidence revision, and appropriate restraint on unfamiliar decisions, rather than merely better coordination or greater satisfaction.

### Long-term memory and lifelong alignment

Agent-memory research provides mechanisms for maintaining continuity across sessions. LoCoMo evaluates long-term conversational recall and temporal reasoning; LifeAlign addresses sequential preference alignment through memory-augmented learning and consolidation. These are direct neighbors, but recall and preference retention are not interchangeable with practical judgment. [Maharana et al., 2024](https://aclanthology.org/2024.acl-long.747/); [Li et al., 2025/2026, preprint](https://arxiv.org/abs/2509.17183).

We therefore treat retrieval quality as an intermediate outcome, not H1's endpoint. A record may improve recall while entrenching a false premise; a preference learner may faithfully preserve a curator's mistake. The experiment must expose both possibilities.

### Memory governance and security

Persistent-memory governance is already an explicit research category. Taheri's Governed Memory combines shared enterprise memory, schema controls, governance routing, and feedback. MemArchitect proposes lifecycle policy for contradiction, decay, and privacy. These works anticipate significant components of our memory layer, and the earlier draft's broad suggestion that memory governance was not well covered is withdrawn.

What they do not occupy is the ground H1 tests. Both govern *automatically*: schema enforcement, AI-assisted authoring and automated per-property refinement in the first; rule-based decay, conflict resolution and privacy policy in the second. Neither places a person in the loop of memory formation. Our claim is not that records should be governed — that is settled, and we concede it — but that a particular human deciding what enters a particular record changes what the assembly becomes. That is a claim about cultivation rather than about data hygiene, and this literature leaves it untested. [Taheri, 2026, preprint](https://arxiv.org/abs/2603.17787); [Kumar et al., 2026, preprint](https://arxiv.org/abs/2603.18330).

MemoryGraft studies persistent compromise through poisoned experience retrieval. MemLineage answers that attack by attaching cryptographic provenance and derivation lineage to every entry, refusing sensitive actions whose justification descends from an external ancestor. Louck then shows the answer is insufficient: content-based and lineage-based authority are both malleable, because an untrusted origin can be laundered through an agent's own summarization, a trusted-tool echo, or manufactured corroboration — with existing defenses reported failing at up to 68% laundering attack-success. This is a rebuttal published roughly six weeks later, not a settled toolkit, and we cite it as one. These are reasons to join curation to security engineering, not reasons to trust curation alone. We adopt the distinction between remembering information and authorizing an action from it; the exact security implementation remains to be selected and tested.

Two consequences follow for the architecture proposed here, and they run in opposite directions. Louck's positive result is narrower than a reader might take it: within its model, a trusted monitor must bind authority to authenticated origin at write time and preserve that origin through derivations. Our gate also intervenes at write time and outside the agent, but it binds accountable human approval to a *declared* source record; without authenticated origin labels and non-malleable propagation through derivations, it does not instantiate Louck's construction. The convergence is architectural, not a transfer of guarantees. The negative result matters more: Louck's first laundering channel, an agent condensing untrusted material that a curator then approves, applies to this architecture directly, and is recorded as an open vulnerability in the threat model (Appendix C); it is worst in the degenerate case, where one party both summarizes and proposes. [MemoryGraft, 2025, preprint](https://arxiv.org/abs/2512.16962); [Ouyang and Hou, 2026, preprint](https://arxiv.org/abs/2605.14421); [Louck, 2026, preprint](https://arxiv.org/abs/2606.24322).

### Multi-agent oversight and AI control

AI safety via debate places multiple agents before a human judge. AI control evaluates protocols combining powerful untrusted systems, weaker trusted components, and limited high-quality oversight. These are required comparison classes, not mechanisms superseded merely by calling the proposed arrangement a council. [Irving et al., 2018](https://arxiv.org/abs/1805.00899); [Greenblatt et al., 2024](https://proceedings.mlr.press/v235/greenblatt24a.html).

Our proposed difference is that participating nodes carry independently cultivated histories, and adjudication produces revisable precedent while execution remains separately constrained. Whether those additions improve on debate or trusted monitoring is H2. More participants can also produce more correlated error, more persuasive rationalization, and more review work.

### Pluralistic alignment and deliberation

Pluralistic alignment distinguishes representing multiple reasonable answers, steering toward particular perspectives, and matching population distributions. Modular Pluralism composes specialized community models. Work on group agreement uses language models to synthesize positions across heterogeneous preferences. These approaches already reject a single undifferentiated human value target. [Sorensen et al., 2024](https://proceedings.mlr.press/v235/sorensen24a.html); [Feng et al., 2024](https://aclanthology.org/2024.emnlp-main.240/); [Bakker et al., 2022](https://proceedings.neurips.cc/paper/2022/hash/f978c8f3b5f399cae464e85f72e28503-Abstract-Conference.html).

The present proposal instead assigns distinct histories to continuing executive offices, gives disagreement procedural standing, and requires reasoned authorization rather than preference aggregation. Three curators do not represent humanity. Their selection, mandate, and accountability remain institutional questions that diversity of model outputs cannot settle.

### Scalable oversight

Scalable oversight already treats human attention as scarce and investigates how machines can help humans supervise increasingly difficult tasks. Our contribution is not the denominator but an accounting discipline: cultivation, adjudication, sampled audits, appeals, repair, and succession must all be charged to the arrangement being evaluated. [Leike et al., 2018](https://arxiv.org/abs/1811.07871).

### Owed: three neighbouring literatures

The cold review of version 2.0 named three bodies of work that bear more directly on the enforcement boundary and the curator than several of the seven traditions above: runtime assurance and formal verification, capability-based security and authorization logics, and human factors research on automation bias and trust calibration. They are named in the main text and not yet surveyed here. A survey of them, with sources checked, is owed before this version circulates.
