# Danda

![Danda. Open Source Defense (OSDef). An open protocol for collaborative fraud defense.](assets/danda-osdef-banner.svg)

An open protocol for collaborative fraud defense.

Fraud crosses payment networks. The evidence often doesn't. Danda gives fintechs a common way to share a fraud signal, check it against what they see, and correct it when they get it wrong. The goal is to catch fraud earlier without making legitimate payments harder.

Our vision is a **distributed immune system for Africa's financial ecosystem**: a defense that sees threats early, shares intelligence across institutions, adapts as fraud evolves, and protects legitimate activity. No single institution needs to see or control the whole network.

## Why the name Danda?

The name comes from the Igbo saying *ibu anyi danda*: “No load is too heavy for danda.” In the saying, *danda* is a kind of ant. Nigerian philosopher [Innocent Asouzu](https://www.pdcnet.org/collection/fshow?file_type=pdf&id=tap_2011_0003_0002_0009_0034&pdfname=tap_2011_0003_0002_0013_0038.pdf#page=2) drew on the saying to explain what becomes possible when each contributes to a shared effort.

That's why the ant is our mark. No fintech sees the whole picture on its own. Together, they can piece it together without handing any one participant control.

## Inspired by nature: social immunity

Ant colonies do something remarkable. They protect themselves collectively despite having no central decision-maker directing every worker. Biologists call the collective defenses against disease **social immunity**. We draw on this and other aspects of ant collective behavior to design Danda.

### 1. Decentralized intelligence

An ant colony allocates work through local encounters rather than instructions from a central commander. Each ant knows very little about the colony as a whole, yet the interactions between them produce coordinated behavior. [Research on ant task allocation](https://web.stanford.edu/~dmgordon/old2/Gordon1996_Nature.pdf).

**In Danda:** each fintech sees its own transactions and makes its own decisions. Institutions exchange a common, authenticated signal instead of handing over their customer records or risk decisions to a central authority. The network can become more informed than any one participant without any one participant controlling the others.

### 2. Alarm signals that respect context

Ants can alert one another through chemical signals. In *Temnothorax rugatulus*, researchers found that the same alarm signal attracted workers near their home nest but deterred them from a potential new nest. The response depended on context. [Research on context-dependent alarm signals](https://pubmed.ncbi.nlm.nih.gov/25013103/).

**In Danda:** a reported event is a call to investigate, not an instruction to freeze funds. A receiving fintech checks the signal against its own evidence, the circumstances of the payment, and its obligations. Different participants may reasonably take different actions on the same alert.

### 3. Recognize real threats without harming legitimate activity

Carpenter ants recognize nestmates through chemical cues. In experiments, an alarm-related chemical improved recognition in both directions: fewer outsiders were accepted and fewer nestmates were mistakenly rejected. [Research on recognition accuracy](https://pubmed.ncbi.nlm.nih.gov/30720368/) and [the follow-up study on speed and accuracy](https://pubmed.ncbi.nlm.nih.gov/34605911/).

**In Danda:** we want the same improvement in both directions. Catch more actual fraud while interrupting fewer legitimate transactions. No person should be treated as a threat because of their identity, nationality, or membership in a group. Decisions must be based on relevant, lawful evidence. A Nigerian merchant receiving payment from a customer's spouse, for example, should not lose a legitimate sale because of a name mismatch alone. Zero false positives is our ambition; we must measure missed fraud as well.

### 4. Adapt and contain

In a study of black garden ants exposed to pathogens, both exposed ants and their nestmates altered their network of contacts in ways that limited disease transmission. The colony adapted its behavior in response to a changing threat. [Research on social network plasticity](https://pubmed.ncbi.nlm.nih.gov/30467168/).

**In Danda:** newly confirmed patterns should help the right authorized institutions prioritize their investigations. The network should limit the spread of both fraud and unreliable information. Share only the necessary evidence with the appropriate recipients, and coordinate proportionate, independently governed responses rather than indiscriminate or network-wide restrictions.

### 5. Reinforce what holds up; correct what doesn't

Ant recruitment uses positive feedback, but negative feedback helps prevent a colony from becoming stuck following an unhelpful trail. Pheromone traces can also decay. [Research on flexible collective decisions](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0044501) and [trail decay](https://doi.org/10.1046/j.1365-3032.2003.00332.x).

**In Danda:** independent corroboration can strengthen evidence; copying the same report cannot. Contradictions, corrections, and expiry must reduce a signal's influence. Retractions must reach the original recipients promptly, and stale or replayed reports must not restore a withdrawn signal. The network must be as good at clearing a mistaken suspicion as it is at raising a valid one.

## Danda Swarm: the long-term intelligence

The protocol is the common language. The swarm is the intelligence that could emerge as independent participants use it to learn together.

- **Observe locally.** Each institution detects and investigates through its own systems.
- **Share selectively.** Authenticated, purpose-limited signals reach authorized recipients quickly; raw customer records stay with their custodians.
- **Corroborate independently.** Independent evidence, not the number of repeated claims, determines how much weight a lead deserves.
- **Learn from outcomes.** Confirmed fraud, cleared cases and corrections can help improve detection rules. Review proposed changes, test in shadow mode, measure both missed fraud and false flags, and keep changes reversible.

Danda Swarm is a proposed future intelligence layer on top of the open protocol, not a live system or a requirement to use an AI model. Collective intelligence must never become collective punishment. An entire network can be wrong, which is why independent decisions, accountable review, safeguards against corrupted signals, and a clear correction path matter.

**The goal is not to make payments harder. It is to make fraud harder while making legitimate payments safer and smoother.**

## Open Source Defense (OSDef)

**Open Source Defense is the practice of building the rules, tools, and tests for collective defense in the open, while keeping sensitive evidence restricted and decisions with the people accountable for them.** OSDef is Danda's term for this approach, not an established industry standard.

### What OSINT taught us

[Open Source Intelligence (OSINT)](https://www.dni.gov/files/ODNI/documents/IC_OSINT_Strategy.pdf#page=5) turns publicly or commercially available information into intelligence that answers a specific question. A public report about an impersonation site, for example, can give another team a lead to check instead of starting from scratch. The lesson isn't that every source should be public. It's that an observation becomes more useful when others can check it, add context, and act on what they learn.

OSINT asks **where the intelligence comes from**. OSDef asks **how defenders work together and what rules they can inspect**. An OSDef system can use OSINT, but it can also work with time-limited, lawfully shared signals derived from private evidence. Opening the protocol does not open anyone's transaction history.

### The baseline we're building on

- **A common language.** [OASIS STIX and TAXII](https://oasis-open.github.io/cti-documentation/) show how separate security tools can describe and exchange threat intelligence without adopting the same product. Danda takes that interoperability principle into fraud defense.
- **Clear limits on sharing.** [FIRST's Traffic Light Protocol](https://www.first.org/tlp/) gives incident responders a shared way to communicate who may receive information. Danda needs explicit rules for who can receive a signal, for what purpose, and for how long. A sharing label is not a legal basis or an access control.
- **Collaboration with privacy safeguards.** [FATF's work on collaborative analytics and data protection](https://www.fatf-gafi.org/en/publications/digitaltransformation/documents/data-pooling-collaborative-analytics-data-protection.html) explores what financial institutions can learn together while protecting personal data. That supports testing collaboration, not assuming that more sharing is always better or that the same rules apply everywhere.

### What Danda adds

The first version should prove that a fintech can **report, corroborate, and retract** a signal, and that another team can implement a receiver from the published spec and synthetic tests alone, without a Middlefour account, SDK, or hosted service. Every signal should have a source, a reason, and an expiry. An uncorroborated report is a lead, not a verdict. A correction should reach the same recipients as the original, and no signal should block a payment on its own.

We believe OSDef can be the foundation for fraud intelligence that improves as participants learn what they got right and wrong. The first test is practical: can teams see real fraud earlier, disturb fewer legitimate payments, and correct mistakes faster than they do today? **Zero false positives is the ambition, not a claim.** Start in shadow mode, measure missed fraud as well as false flags, and make changes reviewable and reversible before they affect real payments.

**Open rules. Restricted evidence. Independent decisions.**

## Why we're building Danda

Fraud makes everyone pay. Fintechs absorb direct losses and spend time investigating the same patterns in isolation. Customers lose trust when their money goes missing, but also when a legitimate payment gets held up and nobody can tell them why. Fighting fraud shouldn't make it harder for people to use their own money.

Fintechs in Nigeria and across Africa can pool engineering effort, share what they learn from incidents, and build defenses that adapt faster than any one team could alone. **Pool the work, not the power.** The protocol is shared. Customer records aren't pooled, and each institution keeps control of its decisions.

- **Customers and merchants** should be able to pay, get paid, and run their businesses without unnecessary holds or extra checks. When a decision is wrong, there should be a way to correct it.
- **Fintechs and payment partners** can get earlier warnings, avoid duplicating investigations, and learn from each other's mistakes without giving up control over their own risk decisions.
- **Investors and boards** need to trust that a business can grow without letting fraud losses or unnecessary payment friction grow with it. Measure both, alongside how quickly teams correct mistakes.
- **Regulators and auditors** need to see why evidence was shared, who could access it, and how a decision was made or corrected. Compliance is the floor. The defense still has to work as fraud changes.

## What we believe

**Legitimate users should not pay the price for fraud.** Zero false positives is the north star, not a claim. A signal should give a fintech a reason to investigate, not a verdict to enforce. A different account name or a payment made on someone else's behalf can be normal. If the evidence is weak, Danda should make that uncertainty visible. We should measure both the fraud we miss and the legitimate payments we would have disrupted.

**Collaboration should make everyone faster.** One fintech may see only part of a pattern. Another may have evidence that confirms it or shows why it was mistaken. The protocol should let signals reach the right team before a payout decision, and let corrections travel just as fast. Fintechs can share what they learn without outsourcing their judgment.

**Compliance belongs in the design.** Share the minimum needed for a defined purpose, only with authorized participants and on a lawful basis. Make access auditable and give signals clear expiration and retention rules. Start with how payments actually work in Nigeria, and account for local payment practices and legal requirements as the network grows.

**The long-term vision is an intelligence that learns from the network.** Danda should adapt as fraud changes and as participants learn what their rules get wrong. Confirmed cases, corrections, and evidence that clears legitimate activity should all inform the next version. Test changes in shadow mode, review the results, and make changes reversible before putting them into use. Self-evolving should mean getting better from feedback, not changing the rules in secret or deciding who gets paid.

## How it would work

Imagine a fintech confirms that an account received money from a stolen wallet. The next fintech shouldn't have to discover the same pattern from scratch.

1. **Report.** The first fintech sends a time-limited signal to authorized participants. It includes a reason and a reference, not the customer's entire file.
2. **Corroborate.** A second fintech checks the signal against its own records. It can add independent evidence or leave the signal unconfirmed. A customer paying from their spouse's account shouldn't be blocked just because the names differ.
3. **Retract.** If the report was wrong, the sender issues a correction through the same channel. Everyone who received the signal gets the update and can revisit any decision that relied on it.

## An open standard shaped by its participants

Danda is a shared language, not a shared blacklist. Fintechs can implement the protocol with their own tools and keep control of their payment decisions. No signal by itself should block a payment.

Middlefour started the project. The goal is for participating fintechs to shape the specification together through an open working group.

## The first pilot

Start with two fintechs and one case: suspected mule accounts. Run the pilot in shadow mode, where alerts can't block payments. Measure how much earlier teams spot real fraud, how many legitimate users would have been flagged, and how quickly both sides receive a correction.

**Status:** Early design. The protocol, reference implementation, and pilot are proposed, not live.
