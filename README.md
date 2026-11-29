# Consulting Problem Solving

An agent skill for turning a business question into a decision, with evidence the reader can check. Use it to test a market-entry case, structure a feasibility study, plan a commercial due diligence, draft a consulting proposal, or review a report or slide deck.

## Get started in Codex

For personal use across projects, install the skill in your Codex skills directory:

```sh
mkdir -p ~/.agents/skills
git clone https://github.com/vitalylabetsky-dev/consulting-problem-solving.git \
  ~/.agents/skills/consulting-problem-solving
```

To share a pinned version with teammates, add it as a submodule from the root of the Git project that uses it:

```sh
git submodule add https://github.com/vitalylabetsky-dev/consulting-problem-solving.git \
  .agents/skills/consulting-problem-solving
```

Commit both `.gitmodules` and the submodule entry. Teammates can clone the project with `--recurse-submodules` or run `git submodule update --init` from an existing checkout.

Start Codex in the project and mention `$consulting-problem-solving` in your prompt. See the [Codex skills documentation](https://developers.openai.com/codex/skills) for discovery and invocation.

For another agent, use its skill discovery mechanism or ask it to read [SKILL.md](SKILL.md) and the references that match the task. Keep the `references/` directory next to the skill. The skill consists of Markdown instructions. The host supplies research, workbook, and rendering capabilities.

## Try it

Use a specific decision, audience, time horizon, and known constraints if you have them.

| Goal | Example prompt |
|---|---|
| Get a focused decision brief | “Should we lease a second site or validate demand first? Use the attached numbers. Show the threshold that would change your recommendation.” |
| Run a full engagement | “Assess entry into the mid-market segment. Start with the decision question and scope. Stop for my approval before building the issue tree.” |
| Draft a consulting proposal | “Draft a three-week commercial due diligence proposal for an investment committee. We have access to management and the data room. Flag exclusions and open pricing inputs.” |
| Review a deck | “Review these board slides in their original language. Give me paste-ready headline edits and flag any figures that disagree across slides.” |

In **Focused mode**, the agent completes the requested task using the supplied brief and asks only for information that could materially change the output. In **Full mode**, the user approves agreed milestones. You can start from completed analyses or ask for any one step.

## Full engagement outputs

| Step | Output |
|---|---|
| Define the problem | Decision question, boundaries, and success criteria |
| Structure the problem | Issue tree and testable hypotheses |
| Prioritize | Analysis priorities and rationale |
| Build the work plan | Analysis, dependencies, and data needs |
| Analyze | Evidence, calculations, uncertainty, and hypothesis status |
| Synthesize | Decision answer and the findings that support it |
| Recommend | Options, trade-offs, and next actions |
| Communicate | Slide-ready or report-ready content in Markdown |

[SKILL.md](SKILL.md) is the entry point. [Evidence and quality review](references/evidence-and-review.md) explains source grading, scenario testing, and metric reconciliation. The [worked case](examples/second-site-decision.md) shows a decision brief based on a small synthetic dataset.

[MIT License](LICENSE)
