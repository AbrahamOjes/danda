# Danda

![Danda. Open Source Defense (OSDef). An open protocol for collaborative fraud defense.](assets/danda-osdef-banner.svg)

An open protocol for collaborative fraud defense.

Fraud crosses payment networks. The evidence often doesn't. Danda gives fintechs a common way to share a fraud signal, check it against what they see, and correct it when they get it wrong. The goal is to catch fraud earlier without making legitimate payments harder.

## Why the name Danda?

The name comes from the Igbo saying *ibu anyi danda*: “No load is too heavy for danda.” In the saying, *danda* is a kind of ant. Nigerian philosopher [Innocent Asouzu](https://www.pdcnet.org/collection/fshow?file_type=pdf&id=tap_2011_0003_0002_0009_0034&pdfname=tap_2011_0003_0002_0013_0038.pdf#page=2) drew on the saying to explain what becomes possible when each contributes to a shared effort.

That's why the ant is our mark. No fintech sees the whole picture on its own. Together, they can piece it together without handing any one participant control.

## What is Open Source Defense (OSDef)?

Open Source Defense is our name for a simple idea: make the tools and rules for defending against fraud open to review and improvement, without making sensitive evidence public.

Open Source Intelligence (OSINT) starts with publicly available information. OSDef is about **how we defend together**. In Danda, anyone can inspect the proposed protocol for reporting, corroborating, and retracting fraud signals. Only authorized participants can see the evidence they're allowed to receive, and each fintech decides how to respond.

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
