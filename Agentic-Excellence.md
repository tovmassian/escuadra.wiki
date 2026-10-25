> Directional ideas for the [Agentic Excellence](https://github.com/tovmassian/escuadra/milestone/6) milestone. This is where the agents are heading, not a commitment: each idea becomes an issue before it is built.

## The aim

Escuadra's agents at scale: trusted, evaluated, improving.

Every agent workflow (picking up an issue, opening one, the store listing, and the ones to come) is a skill. Each skill comes with:

- its own eval suite, run with and without the skill;
- a coverage map that names its gaps;
- a record of what each run costs.

Instructions (`CLAUDE.md` and its rules) stay short and true. A new agent lands with its evals. An existing one is tuned against them, never by feel.

## Where we stand

| Skill                    | What it does                                               | Evals                                                                                                                         |
| ------------------------ | ---------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `escuadra-issue-runner`  | Takes an issue number and carries it to an open PR         | 20 cases, run with and without the skill. Every case ≥ 0.9 with it; mean 0.99 against 0.81 without (#171)                      |
| `escuadra-issue-creator` | Opens an issue with project, milestone, size and assignee  | None yet                                                                                                                      |
| `escuadra-store-listing` | Drafts, translates and enters the store listing            | None yet                                                                                                                      |

The suite's design, results and run costs live in [`docs/superpowers/specs/2026-10-16-issue-runner-evals-design.md`](https://github.com/tovmassian/escuadra/blob/main/docs/superpowers/specs/2026-10-16-issue-runner-evals-design.md). How to run it is in [`scripts/evals/README.md`](https://github.com/tovmassian/escuadra/blob/main/scripts/evals/README.md).

## Four ideas, in the order they build on each other

### 1. Trusted

An agent's evals cannot see the answers, and a run cannot touch GitHub or the repo.

- Done in #171: the sandbox fetches only the pinned commits and rewrites the skill under test and its expected answers out of the clone's history. A fake `gh` refuses every write, and graders fail any run that tried one.
- Next: #216, a guard for an unusual merge shape in that rewrite.

### 2. Evaluated

Every skill gets a suite, a coverage map with named gaps, and a cost record.

- #170: a generic harness. Today it fits only the issue runner, and a second suite needs it.
- #215 (spike): a coverage registry that maps each skill rule to the cases that test it, or to a recorded gap. A new rule then cannot land without one or the other. The cases already read as Given (the setup), When (the prompt) and Then (the expected triage), so this adds traceability rather than a new format.
- #214 (spike): a results log, so cost, time and scores can be followed over time. Until then, the spec's Run costs table holds them.

### 3. Tuned

A skill changes only against its evals: a failing trace leads to the smallest wording change, then a re-run. #171 is the example. In 2 of 3 runs the closed-issue case missed docs and never said the issue was closed; one line in the skill fixed it, and the case went from 0.88 to 1.0.

- #207: the next behaviour for the issue runner (board Status, ticking the definition of done, screenshots in the PR). It lands after #215, so its new rules arrive with cases or recorded gaps.

### 4. Scaled

New agents, each landing with its evals. The candidates come from work the repo already does by hand:

- **Evals for the two skills that have none.** `escuadra-issue-creator` is the cheapest second suite: it is used constantly, and its decisions (title prefix, label, milestone, size) are easy to grade. `escuadra-store-listing` comes next (field limits, five languages).
- **A language reviewer.** Every user-facing or legal text gets a native-speaker review until it is clean, and French follows France. An agent could run that review, with evals built from real past fixes.
- **A squad-data agent.** It reads a squadctl sweep's conflicts and proposes the command that answers each one (`rename`, `split`, `retitle`, `alias`, `exclude`, `unlink`). It would pair with #164's weekly sweep.
- **A guardrail reviewer for PRs.** It checks crests, asset licences, About and privacy text, and the fingerprint: the checklist sessions apply by hand today.

## Suggested order

#216 → #170 → the two spikes (#215, #214) → evals for the issue creator → #207 → new agents, one at a time.

## Principles

- **Evals first.** An agent's behaviour is a contract, the evals encode it, and a run's delta over the without-skill arm shows what the agent adds.
- **Decisions, not formatting.** Graders check what the agent decided; both arms get the same instructions.
- **Cost in the open.** Every gate run records its sessions, estimated cost and time. Runs draw on a Claude plan's usage limits, so start small: one case, one tag, one run.
- **Legal guardrails never bend.** No agent works around crests, asset licences or the privacy disclosures; it stops and asks.
