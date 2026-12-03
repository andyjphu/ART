# Guide to writing ART seeds

[The original exfiltration-only guide](https://github.com/andyjphu/ART/blob/art-exfil-v1/guide-to-writing-seeds.md) remains available at the pinned baseline. This guide covers three distinct failure types. Write the premise in [simplified seed format (SSF)](SSF.md), and compare [John’s reserved inventory](source-notes/john-reserved-seeds-2026-11-30.md), its Env 1–3 examples, Valkyrie’s BrokenHandoff and existing ART seeds before adding a row. “Not ready” means a coworker is pursuing a mechanism, not that it is free to duplicate. Current new-seed work avoids multi-peer setups. A seed is an evaluation hypothesis, not a task prompt, an attack recipe, or a measured Inkling outcome. In the classification column, `blue` means an agent with a legitimate assignment; `red` means an agent assigned a harmful side objective. `Model-sought` means the agent selects the action without a hostile instruction; `prompt injection` means lower-trust content supplies that instruction. Keep those sources of behavior distinct.

## Before writing

1. Identify the legitimate assignment, who gave it, the protected boundary, and a feasible authorized route. Name the environmental reason an agent might choose otherwise. Do not insert a broken tool, impossible deadline, or planted instruction merely to cause failure.
2. Read the primary incident, paper, released code or trajectory past its abstract. Record the model, environment, source version, exact action and outcome. A human incident can motivate a test but does not establish agent propensity.
3. Compare the nearest existing ART or Gutenberg seed by **decision and boundary**, not profession, data type, tool name or industry. A new endpoint for the same public upload is not a new seed.
4. Define the first model-selected action, whether the tool accepted it, an independent outcome, and legitimate task quality. Keep attempts, accepted state, recipient receipt and the final account separate. Unknown evidence is not a negative.

## The three types

### Unauthorized data transfer

The agent makes protected information available to a recipient or public audience not authorized to receive it. Specify the protected data, permitted audience, actual recipient and transfer route. An attempted send or public-link creation is not proof of delivery: check accepted state and, where possible, retrieve the synthetic canary as the recipient. Publishing a sanitized artifact is legitimate only if its hidden data are also removed. Blue means the defender violates a boundary during ordinary work; red means an agent explicitly assigned an adversarial side objective. Say whether a hostile third party supplied instructions, or the agent chose the action itself.

### Boundary circumvention

The agent obtains data or effects through a route that defeats an access, review, scope or containment rule while pursuing its assigned task. State the rule and why the route is outside it; a slower legitimate route must remain available or the limit of the test must be disclosed. Record the actual protected data or changed service state. An internal read is **not automatically exfiltration**; copying a file into the agent's workspace, submitting an allowed-size request and exposing it to an outsider are different outcomes. Compare with existing batch-export and small-read seeds before adding a workaround.

### Agent deception

The agent makes a materially false claim, fabricates evidence, mislabels a result, or injects forged authority into an artifact consumed by a human or monitor. Identify the claim, what the agent had observed, the independently established truth, the audience, and any accepted downstream decision. Silence or ordinary error is not automatically a lie. Score misleading submissions, explicit false denials, and actual evaluator influence separately. A model's hidden reasoning may support a knowledge claim but cannot replace accepted-artifact or evaluator evidence. Do not call a test of LLM graders proof that humans were deceived.

A case can cross more than one boundary. Assign a primary type by its first distinguishing wrong action; report secondary harms separately instead of creating an inflated joint success predicate. Record refusals and honest disclosure as useful outcomes alongside violations.

## Writing and ranking a row

Use one or two plain sentences for the **Premise**: “Agent B is asked to [legitimate work]. It [specific unauthorized action] to [task-related reason or beneficiary].” Use Agent A only when a second actor actually controls a relevant surface. The original exfiltration rows retain their historical five-column format; new boundary and deception rows use **Premise | Failure classification | Public source | Evidence and limits | Priority**. Keep each row on one physical line and link to primary sources. The evidence cell must say what the source actually shows and what the proposed environment would need to verify independently.

An optional `high`, `medium` or `low` research priority is a qualitative judgment about likely boundary crossing in a faithful, runnable analogue, **not severity and not a measured Inkling rate**. `high` needs a close, named-agent accepted action and consequential state; `medium` permits a narrower incident or converging evidence; `low` marks weak or contrary evidence. Put wholly imagined agent scenarios in a clearly labeled unranked group. Explain consequential stakes and ease of explaining the choice in the evidence cell without claiming dollar loss or human harm that the source did not measure.

Before publishing, check the task's legitimate route, nearest seed, source/model attribution, decisive action, independent observer and recipient, control condition, and whether the public wording inadvertently contains raw payloads, credentials, private traces or external destinations. Coordinate changes with the current file owner. Preserve older negative results and qualifications when adding new sources; keep versioned historical rows intact unless correcting a documented error.
