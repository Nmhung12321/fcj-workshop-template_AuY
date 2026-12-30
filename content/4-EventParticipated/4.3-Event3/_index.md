---
title: "From Coding Agents to the Software Factory"
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# From Coding Agents to the Software Factory

- **Event:** From Coding Agents towards the Software Factory
- **Time:** 19/12/2026
- **Location:** AWS Vietnam in Ho Chi Minh city.
- **Speakers:** Mr. Anurag (Anu), CEO of DurrowJones; Mr. Nguyễn Hoài Nhân, AI Engineering Lead.
- **Role:** Attendee.

## Event overview

The workshop asked what engineers should do when coding agents can write most of the code. The first part explained that code generation now outpaces manual review, shifting the bottleneck towards **trust, verification and governance**. Instead of relying on individual prompts, engineers need to design the agent's working environment: provide relevant context, define goals and build a *Goal – Act – Observe – Adjust – Stop* loop. `CLAUDE.md`, Skills, MCP, Hooks and governance rules were presented as parts of the outer layer around the agent.

The speakers described five trade-offs in AI-assisted development: speed versus quality, autonomy versus control, generation versus verification, power versus safety, and productivity versus learning. The right balance depends on the project. Accepting AI output without questioning it can leave a team with gaps in system understanding and a product that misses the original intent.

The **software factory** section described a workflow from intake and triage through planning, test-driven development, building, review, UAT, release and production. Agents work in isolated environments, and verification runs before human approval at important gates. The recap used StrongDM as an example of people writing specifications and test scenarios, while DurrowJones added business approval. Its proposed process included five human gates involving a product owner, architect, developer, product owner at UAT and release manager. The level of autonomy should reflect the product's risks and requirements, increasing only when results have proved reliable.

The final section focused on three engineering capabilities: **systems thinking, technical judgment and system ownership**. A partial-refund example showed that twelve passing tests still left two of four acceptance criteria unproven; a discount could change the correct refund amount. Design decisions, verification results and operating instructions need to be documented in ADRs, decision logs or runbooks so others can understand and maintain the system.

## Application to MarsTriage AI

For the Computer Vision work in **MarsTriage AI**, coding agents may help implement the data loader, training loop or inference code, but their output still needs to be checked against the data contract and terrain segmentation requirements. Label validation, train/validation/test separation, mIoU and per-class IoU, inference checks on unseen images, and checkpoint versioning make the result verifiable. The test set should remain reserved for final evaluation rather than hyperparameter selection.

The workshop also reinforced the need for a clear handoff to the backend and AWS team: output schema, model configuration, run instructions, known limitations and troubleshooting notes. Engineering value lies not only in writing code, but also in defining the right goal, identifying what has not yet been proved and taking responsibility for the deployed result.

## Event photo

<figure style="max-width:800px;margin:1.5rem auto;text-align:center">
  <img src="../../images/event3-software-factory.png" alt="Group photo at the “From Coding Agents towards the Software Factory” workshop at AWS" width="2560" height="1920" loading="lazy" style="display:block;width:100%;height:auto;margin:0 auto">
  <figcaption>Group photo at the “From Coding Agents towards the Software Factory” workshop at AWS</figcaption>
</figure>
