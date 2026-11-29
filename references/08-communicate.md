# Step 8: Communicate

Package all the work into a compelling deliverable. The best analysis is worthless if it isn't communicated clearly.

This step has two tracks with **different content rules**:
- **Slides** *(default)*: Distilled content with one takeaway per slide. Use the [slide rules](08-slides-content.md).
- **Vertical**: Narrative prose with room for longer evidence chains. Use the [report rules](08-vertical-content.md).

Use the format requested or suggested by the brief. Ask only if slides versus a written report would materially change the answer. Read the content rules for that track.

---

## Establish audience and format

Identify the audience, what it already knows, and the decision or action the content should support. Use the brief's length, format, and sensitivity constraints. Propose a title and the narrative structure that fits the audience. Lead with the answer by default. Use a comparative structure when choosing between options or an evidence-first sequence when a counterintuitive conclusion needs to be established.

---

## CRITICAL: No Literal Framework Labels

**Never use framework terminology as slide titles, section headers, or labels.** The frameworks shape structure — the audience sees only context-specific content.

Instead of "Situation" -> describe the actual context. Instead of "Complication" -> describe the actual disruption. Instead of "Resolution" -> describe the actual solution. Instead of "Current State" / "Future State" / "Bridge" -> describe what's happening, the vision, and the path.

**Exception**: "Executive Summary" is a standard navigational label and should be used as-is.

---

## Assembly Order

Follow the brief's required sections, exclusions, and length. Use this order for choices the brief leaves open.

```
1. Title slide or document title
2. Executive summary when length or audience warrants it
3. Context and objectives where needed to frame the decision
4. Main argument, evidence, and decision or next steps
5. Appendix for supporting detail worth retaining
```

### Frontmatter for the vertical document in Full mode

Save the vertical content as `08-vertical-content.md`. Include upstream references only when their targets exist. For slides, record upstream references in the [slide file header](08-slide-content-format.md#file-structure) and keep evidence citations in each slide's Source field.

```yaml
---
id: 08-final-deliverable
type: communication
step: 8
title: "Final Deliverable"
status: draft
addresses: "01-problem-definition.md#kq"
presents:
  - "07-recommendations.md#rec-core"
  - "06-synthesis.md#ans"
narrative_structure: answer-first  # answer-first | evidence-first | narrative-arc | transformation | comparative | sequential
format: vertical
page_count: 0
---
```

---

## Narrative Structure Playbooks

Each playbook has two variants: a **slide sequence** (for the slides track) and a **section outline** (for the vertical track).

### 1. Answer-First (Pyramid)
**Arc**: Conclusion -> Supporting Arguments -> Evidence

**Slide sequence**:
```
Title -> [Exec summary] -> [Context] -> THE ANSWER (core rec) -> Argument 1 + evidence -> Argument 2 + evidence -> Argument 3 + evidence -> Implementation/next steps -> [Appendix]
```

**Section outline**:
```
Title page -> [Exec summary] -> [Context] -> The Recommendation (section) -> Argument 1 (section with sub-sections for evidence) -> Argument 2 -> Argument 3 -> Implementation Roadmap -> [Appendix]
```

### 2. Evidence-First (Build)
**Arc**: Observations -> Pattern -> Conclusion

**Slide sequence**:
```
Title -> [Exec summary] -> [Context] -> Observation 1 -> Observation 2 -> Observation 3 -> The pattern/insight -> Implication -> Recommendation -> Next steps -> [Appendix]
```

**Section outline**:
```
Title page -> [Exec summary] -> [Context] -> Key Observations (section per observation with supporting data) -> The Pattern (synthesis section) -> Implications -> Recommendation -> Next Steps -> [Appendix]
```

### 3. Narrative Arc (SCR)
**Arc**: Situation -> Complication -> Resolution

**Slide sequence**:
```
Title -> [Exec summary] -> [Context] -> Baseline context (2 slides) -> Disruption + stakes (2 slides) -> Key insight -> Recommendation -> Specific initiatives -> Quantified benefit -> Next steps -> [Appendix]
```

**Section outline**:
```
Title page -> [Exec summary] -> [Context] -> The Landscape (2-3 pages of baseline) -> What Changed (disruption, evidence, stakes) -> The Path Forward (insight + recommendation) -> Initiatives in Detail -> Expected Impact -> Next Steps -> [Appendix]
```

Use context-specific headlines — never label sections "Situation," "Complication," "Resolution."

### 4. Transformation (Current -> Future -> Bridge)
**Arc**: As-Is -> To-Be -> How to Get There

**Slide sequence**:
```
Title -> [Exec summary] -> [Context] -> Today's reality + what's broken -> The vision + what good looks like -> The path (initiatives) -> Roadmap -> [Appendix]
```

**Section outline**:
```
Title page -> [Exec summary] -> [Context] -> Where We Are Today (detailed current state) -> Where We Need to Be (vision with specifics) -> How We Get There (initiatives, phasing, ownership) -> Roadmap & Milestones -> [Appendix]
```

Never use "Current State," "Future State," "Bridge" as labels.

### 5. Comparative Evaluation
**Arc**: Alternatives -> Evaluation -> Selection

**Slide sequence**:
```
Title -> [Exec summary] -> [Context] -> The alternatives (1 slide each) -> Evaluation approach/criteria -> Comparative results -> Why winner wins -> Risks -> Implementation -> [Appendix]
```

**Section outline**:
```
Title page -> [Exec summary] -> [Context] -> Options Overview -> Option A (detailed section) -> Option B -> Option C -> Evaluation Framework & Criteria -> Comparative Analysis -> Recommendation & Rationale -> Risks & Mitigations -> Implementation -> [Appendix]
```

### 6. Sequential / Process
**Arc**: Phase 1 -> Phase 2 -> ... -> Phase N

**Slide sequence**:
```
Title -> [Exec summary] -> [Context] -> Overview (phases at a glance) -> Phase 1 + detail -> Phase 2 + detail -> ... -> Dependencies/risks -> Timeline/resources -> [Appendix]
```

**Section outline**:
```
Title page -> [Exec summary] -> [Context] -> Approach Overview -> Phase 1 (detailed section with activities, milestones, dependencies) -> Phase 2 -> ... -> Cross-Phase Risks & Dependencies -> Resource Requirements & Timeline -> [Appendix]
```

---

## Context & Objectives (when selected)

Use the brief or the agreed problem definition to describe the triggering event, decision and scope, approach, and success criteria. State any material boundary the source leaves open.

---

## Source material

In a full engagement, use the agreed problem definition, findings, synthesis, and recommendations that are available. For a stand-alone draft, use the supplied brief and evidence directly. If the inputs leave a material claim unsupported, qualify or omit it and identify the verification needed. Cite source locators and retain conditions that could change the decision.

## Build and review the content

1. Outline the storyline as a sequence of headlines or section takeaways. Check that they tell the whole argument when read in order.
2. Challenge the storyline using [evidence and quality review](evidence-and-review.md). Surface claims that lack support, contradictory metrics, and material caveats. In Full mode, agree on changes to the recommendation or agreed assumptions at the review milestone.
3. Draft `08-slide-content.md` using the [slide rules](08-slides-content.md) and [format](08-slide-content-format.md), or draft `08-vertical-content.md` using the [report rules](08-vertical-content.md). Keep decisive conditions, the evidence locators, and the requested action in the narrative.
4. Reconcile figures against the source material and any working model. Review the content with the user at the cadence agreed for Full mode. In Focused mode, deliver the requested content directly after checking it. Mark what remains unverified.

---

## Language Quality: Final Editing Pass

Before presenting, run all prose through editing per `references/writing-style.md`: cut filler, active voice, specific language, complete-sentence titles (slides) or strong topic sentences (vertical), read exec summary aloud. The goal is prose worthy of a top-tier consulting firm.

---

## Pitfalls

- **Topic titles instead of action titles**: "Q3 Revenue" tells nothing (applies to both tracks — slides use action titles, vertical uses strong section headings)
- **Wrong structure for audience**: Evidence-First for a time-constrained CEO is wrong
- **Building around numbers**: Numbers emphasize points, not construct them. If a slide/section is meaningless without its numbers, rewrite around the insight
- **Flabby prose**: Apply Strunk & White ruthlessly
- **Exposing framework scaffolding**: Never use literal framework labels as titles/headers
- **Losing a condition during editing**: Keep qualifications that would change the decision
