# Danda

An open protocol for collaborative fraud defense.

Fraud crosses payment networks. The evidence often doesn't. Danda gives fintechs a common way to share a fraud signal, check it against what they see, and correct it when they get it wrong. The goal is to catch fraud earlier without making legitimate payments harder.

## How it would work

Imagine a fintech confirms that an account received money from a stolen wallet. The next fintech shouldn't have to discover the same pattern from scratch.

1. **Report.** The first fintech sends a time-limited signal to authorized participants. It includes a reason and a reference, not the customer's entire file.
2. **Corroborate.** A second fintech checks the signal against its own records. It can add independent evidence or leave the signal unconfirmed. A customer paying from their spouse's account shouldn't be blocked just because the names differ.
3. **Retract.** If the report was wrong, the sender issues a correction through the same channel. Everyone who received the signal gets the update and can revisit any decision that relied on it.

## What stays open, and what stays private

Danda is a shared language, not a shared blacklist. The specification and reference implementation are intended to be open. Evidence is not public, and each fintech remains responsible for its own decisions. No Danda signal by itself should block a payment.

Middlefour is starting the project. Ithamar can speak Danda, but no participant should have to use Ithamar or hand Middlefour control over its payments.

## The first pilot

Start with two fintechs and one case: suspected mule accounts. Run the pilot in shadow mode, where alerts can't block payments. Measure how much earlier teams spot real fraud, how many legitimate users would have been flagged, and how quickly both sides receive a correction.

**Status:** Early design. The protocol, reference implementation, and pilot are proposed, not live.
