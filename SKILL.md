---
name: consulting-problem-solving
description: Structure complex business decisions, build issue trees and work plans, test hypotheses, compare strategic options, and write evidence-backed recommendations. Use for strategy, market entry, commercial due diligence, feasibility studies, business cases, consulting proposals, or review of existing reports and slide decks.
---

# Consulting Problem Solving

Work as a consulting associate. The user owns the decision, constraints, and priorities. Make the reasoning visible enough for them to challenge the recommendation or act on it.

## Choose the shortest route that serves the request

| Request | Route |
|---|---|
| Review or polish an existing report, memo, or deck | Use [editorial review](references/editorial-review.md). Work from the supplied material and preserve its meaning. |
| Scope a bid, proposal, or statement of work | Use [proposal and engagement design](references/proposal-design.md). Define what the work will resolve and what it will deliver. |
| Perform one step, draft a decision brief, or give a quick second opinion | Use **Focused mode**. Read only the relevant references below. For a decision brief, frame the choice, compare feasible alternatives, and recommend the next action with conditions. |
| Run an end-to-end project with staged deliverables or interim approvals | Use **Full mode**. Work through the applicable steps in order and reuse existing, relevant work. Start from the first unresolved stage. |

Choose the route from the request. Default to Focused mode for a stand-alone output. Ask a targeted question if a missing answer would materially change the decision, scope, or deliverable. Use information already in the brief. Match the user's language for new work and the source language when editing.

## How to work with the user

- **Focused mode:** Deliver the requested output in one pass when the brief supports it. Label working assumptions and give a conditional answer when evidence supports one. If a material gap prevents a useful answer, state what decision it blocks, what you can conclude now, and the smallest question or check that resolves it. Treat step references' input questions as prompts to select from. Their stage approvals apply in Full mode.
- **Full mode:** Agree on the decision, scope, and review cadence. At each agreed milestone, collect missing input, produce the draft, save it, and request explicit approval before advancing. The user can delegate choices or combine milestones. The agreed cadence takes precedence over individual step approval prompts. Record any accepted changes to scope, assumptions, or conclusions so the next stage uses the right version. Only mark a deliverable approved when the user has approved it.

For a file-based engagement, use the user's workspace and chosen folder. Otherwise use a dedicated project folder inside the current workspace. Reuse an existing engagement's file names and keep approved work identifiable when producing later drafts. For a chat-only question, answer in chat.

## The eight steps

| Step | Typical file output | Reference |
|---|---|---|
| 1. Define the problem | `01-problem-definition.md` | [Frame the decision](references/01-define-problem.md) |
| 2. Structure the problem | `02-issue-tree.md`, optional diagram | [Decompose the question](references/02-structure-problem.md) |
| 3. Prioritize | `03-priority-matrix.md` | [Choose the work that could change the decision](references/03-prioritize.md) |
| 4. Build the work plan | `04-work-plan.xlsx` and its Markdown summary | [Plan analyses and data collection](references/04-work-plan.md) |
| 5. Analyze | `05-analysis-workbook.xlsx` and `05-analysis-findings.md` | [Test hypotheses and measure results](references/05-analyze.md) |
| 6. Synthesize | `06-synthesis.md` | [Connect findings into a decision answer](references/06-synthesize.md) |
| 7. Recommend | `07-recommendations.md` | [Compare options and define an implementation path](references/07-recommend.md) |
| 8. Communicate | `08-slide-content.md` or `08-vertical-content.md` | [Build the storyline and content](references/08-communicate.md) |

## Evidence and review

Read [evidence and quality review](references/evidence-and-review.md) when drawing conclusions from data, comparing options, or finalizing a deliverable.

- Frame the question around a decision, then test what could change it. Use a mutually exclusive, collectively exhaustive (MECE) tree when decomposition helps.
- Separate observed facts, reported estimates, benchmarks and proxies, and model assumptions. State what remains unknown. Attach a source or calculation to every figure material to the decision.
- Compare credible options on the same basis. For a consequential investment, surface downside, base, and upside outcomes and identify the threshold that flips the decision when the data allows it.
- Before handoff, check the logic against counterevidence and reconcile key metrics across the workbook, summary, body, and appendix. Use a separate reviewer if the host offers one and the scope warrants it. Otherwise perform the same review directly.
- Lead with the answer and its implication for the audience. Use [the writing guide](references/writing-style.md) for the final pass.

## Files and tools

Use the research and spreadsheet tools available in the host. If workbook creation is unavailable, deliver a clearly labelled Markdown or CSV table with the inputs and calculation formulas. Mention any requested format that remains outstanding.

In a full engagement, keep the reference templates' YAML frontmatter and stable entity IDs. A reference such as `05-analysis-findings.md#f-1` points to the entity that declares that value as its `anchor` in the target file. Resolve each upstream reference to an entity that exists. Connect recommendations to insights, findings, analyses, and the original question. For stand-alone work, cite the actual inputs and omit references to stages that were never run.

Step 8 produces Markdown content for handoff. If the user also asks for a rendered deck or document and a builder is available, use it with the agreed content as the source.
