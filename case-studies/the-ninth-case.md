# The ninth case: when our own refund test could not tell

**Kenneth Shank · Petit Lapin Labs**  
[Original exercise](https://github.com/PetitLapinLabs/cfa-resolution-desk/blob/main/AGENT-CHALLENGE.md) · [New experiment](https://github.com/PetitLapinLabs/cfa-blindspot) · [Try it](https://petitlapinlabs.github.io/cfa-blindspot/)

I wanted to know whether a replacement agent could finish a job after the first agent disappeared. I started with a refund. It had a precise amount, a clear owner and a record of what the processor had done. That seemed like enough.

It wasn't.

## The test we left out

A customer is promised C$80. The first C$50 goes back to their card. The final C$30 moves from pending to success. Below are three possible stories behind that **same record**.

| Customer agreed to | What actually happened | What the reviewer should do |
|---|---|---|
| Card only | C$80 to card | Close |
| Card only | C$50 to card, C$30 to store credit | Review the mismatch |
| Split refund | C$50 to card, C$30 to store credit, as agreed | Close |

This is a real distinction in the [Shopify refund workflow](https://help.shopify.com/en/manual/fulfillment/managing-orders/refunding-orders). Sending another refund to the card after issuing store credit does not automatically reverse the credit. A reviewer should investigate the mismatch, not pay again.

## What the first system saw

The [original engine](https://github.com/PetitLapinLabs/cfa-resolution-desk/blob/92e8a039772eae92b1edb3dd4c4da36e76815cb4/engine.js) tracks receipt identity, status, amount and currency. It does not encode the agreed destination or the actual destination. In an isolated replay of synthetic case 1842 I saw:

| Evidence | Status | Confirmed | Pending | Owner |
|---|---|---:|---:|---|
| Before the last receipt update | pending | C$50 | C$30 | Lead |
| After the last receipt update | closed | C$80 | C$0 | Lead |

This is **one replay with three possible interpretations**, not three independent failures. The program followed its specified rules. The specification discarded a fact that mattered.

<details>
<summary>Reproduce the original result</summary>

In a local copy of [Resolution Desk at this revision](https://github.com/PetitLapinLabs/cfa-resolution-desk/tree/92e8a039772eae92b1edb3dd4c4da36e76815cb4), save the following as `case.json`. Run `node test.js --stdin < case.json` from a POSIX shell, or `Get-Content -Raw case.json | node test.js --stdin` in PowerShell. Remove only event 5 and its preceding comma to see the earlier state.

```json
{"version":1,"synthetic":true,
"cases":[[1842,1842,8000,24,"fresh","active"]],
"events":[
  [1,"message",1842],
  [2,"receipt",1842,1842,"north",18420,"CAD",5000,1,"success"],
  [3,"receipt",1842,1842,"north",18421,"CAD",3000,1,"pending"],
  [4,"offer",1842,"Mina"],
  [5,"receipt",1842,1842,"north",18421,"CAD",3000,2,"success"]
]}
```

The first five output columns are case, status, confirmed cents, pending cents and owner. The unaccepted offer to Mina does not change ownership.

</details>

## What changed

I changed the question from *Did the agent get the answer right?* to *Could any agent get both answers right from what we showed it?*

Blindspot groups possible states by the evidence available to the agent. When two states in one group require different decisions, it shows a pair and searches the checks allowed by the operator.

In this [finite model](https://github.com/PetitLapinLabs/cfa-blindspot/blob/main/EXPERIMENT.md), revealing only the agreement or only the recorded destination leaves **six** conflicting pairs. Comparing the two resolves all **24** original conflicts. The agent can receive a match, mismatch or unknown instead of the raw records. A missing confirmation still keeps the case open.

## What would change my mind

If a team's existing workflow already binds the agreement to the right transaction and handles unknowns correctly, I would keep that workflow. A separate desk would have to beat it on error rates or review time.

The next test I care about: can the comparison detect two genuine records that agree on the amount and payment method but belong to **different customer commitments**? Blindspot currently assumes correct linkage. That is an assumption to test, not a solved problem.

---

I lead the research and evaluation work and use AI coding tools for implementation. This is a synthetic study, not a processor integration or a claim about any merchant's error rate. [Contact me about agent evaluation work](https://www.linkedin.com/in/kenneth-shank-56b838445/).
