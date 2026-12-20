# Danda

An open protocol for collaborative fraud defense.

Fraud crosses payment networks. The evidence often doesn't. Danda gives fintechs a common way to share a fraud signal, check it against what they see, and correct it when they get it wrong. The goal is to catch fraud earlier without making legitimate payments harder.

## What is Open Source Defense (OSDef)?

Open Source Defense is our name for a simple idea: make the tools and rules for defending against fraud open to review and improvement, without making sensitive evidence public.

Open Source Intelligence (OSINT) starts with publicly available information. OSDef is about **how we defend together**. In Danda, anyone can inspect the proposed protocol for reporting, corroborating, and retracting fraud signals. Only authorized participants can see the evidence they're allowed to receive, and each fintech decides how to respond.

**Open rules. Restricted evidence. Independent decisions.**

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
