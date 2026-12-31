# Kenneth Shank

**Agent evaluation & reliability** · Petit Lapin Labs · Calgary, Canada  
Open to research operations, AI evaluation and applied product roles in Calgary or remotely in Canada. [Contact me on LinkedIn](https://www.linkedin.com/in/kenneth-shank-56b838445/)

## An agent scores 8/9. Would you let it issue refunds?

In my [Blindspot experiment](https://github.com/PetitLapinLabs/cfa-blindspot), an agent that puts everything on hold gets **7/9**. A second policy gets **8/9** and closes a case where the refund method doesn't match the agreement.

[The ninth case](https://github.com/PetitLapinLabs/PetitLapinLabs/blob/main/case-studies/the-ninth-case.md) is the story of what our first test missed. Two refunds can look identical to an agent and require opposite decisions. A better prompt can't recover a fact that isn't there.

**[Try the grader](https://petitlapinlabs.github.io/cfa-blindspot/)** · [Run the controls](https://github.com/PetitLapinLabs/cfa-blindspot/blob/main/EXPERIMENT.md) · [Inspect the search algorithm](https://github.com/PetitLapinLabs/cfa-blindspot/blob/main/core.js)

These are scripted controls in a synthetic exercise, not scores from a model benchmark.

## Three questions I test

| Question | Experiment | What to look for |
| --- | --- | --- |
| What did we promise? | [Resolution Desk](https://petitlapinlabs.github.io/cfa-resolution-desk/) | C$50 is confirmed against C$80 promised. Who owns the remaining C$30 when the agent disappears? |
| What was the agent allowed to do? | [CFA × NeMo Relay](https://github.com/PetitLapinLabs/Cognitive-Firewall-Aperture/tree/8f36021b45095ecf48515c4d785889c30015b1a3/experiments/native-nemo-relay-cognitive-security-pilot) | An approved tool call changes before execution. Test the final arguments against the original authority. |
| What actually happened? | [CF-KYA refund sandbox](https://github.com/PetitLapinLabs/cf-kya-refund-sandbox) | The provider records a refund and times out. Recover the receipt without paying twice. |

## How I work

I turn ambiguous requirements into test cases, choose baselines and look for the result that would change my mind. I use AI coding tools for implementation. My focus is the experiment design, evidence review and the decision to ship or stop.

One decision I’m glad I made: [keeping a forecasting model out of deployment](https://github.com/PetitLapinLabs/PetitLapinLabs/blob/main/case-studies/lenny-paper-evaluation.md) when it failed to beat the simpler benchmark.

[Research index](https://github.com/PetitLapinLabs/PetitLapinLabs/blob/main/RESEARCH-INDEX.md) · [Technical site](https://petitlapinlabs.github.io/) · [Work Receipts](https://github.com/PetitLapinLabs/work-receipts)
