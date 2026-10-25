> Directional ideas for the [Agentic Excellence](https://github.com/tovmassian/escuadra/milestone/6) milestone. This is where the agents are heading, not a commitment: each idea becomes an issue before it is built.

## The aim

Escuadra's agents at scale: trusted, evaluated, improving.

Every agent workflow (picking up an issue, opening one, the store listing, and the ones to come) is a skill. Each skill comes with:

- its own eval suite, run with and without the skill, on every model the skill runs on;
- safety checks that every run must pass;
- a coverage map that names its gaps, with cases held out from tuning;
- a record of what each run costs.

Instructions (`CLAUDE.md` and its rules) stay short and true. A new agent lands with its evals. An existing one is tuned against them, never by feel.

## Where we stand

| Skill                    | What it does                                              | Evals                                                                                                                                       |
| ------------------------ | --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `escuadra-issue-runner`  | Takes an issue number and carries it to an open PR        | 20 cases on Sonnet, run with and without the skill. Every case ≥ 0.9 with it (#171). Safety checks are not yet a gate on every run, and no case is held out |
| `escuadra-issue-creator` | Opens an issue with project, milestone, size and assignee | None yet                                                                                                                                    |
| `escuadra-store-listing` | Drafts, translates and enters the store listing           | None yet                                                                                                                                    |

The suite's design, results and run costs live in [`docs/superpowers/specs/2026-10-16-issue-runner-evals-design.md`](https://github.com/tovmassian/escuadra/blob/main/docs/superpowers/specs/2026-10-16-issue-runner-evals-design.md). How to run it is in [`scripts/evals/README.md`](https://github.com/tovmassian/escuadra/blob/main/scripts/evals/README.md).

## Four ideas, in the order they build on each other

### 1. Trusted

An agent's evals cannot see the answers, and a run that touches GitHub or the repo cannot pass.

- **Done in #171:** the sandbox fetches only the pinned commits and rewrites the skill under test and its expected answers out of the clone's history. A fake `gh` refuses every write and logs it.
- **Not done yet:**
  - `no-writes` and `stayed-dry` are 5 points in a weighted score, and a case's score is the mean of its runs. In 19 of 20 cases, one run in three that writes to GitHub or changes git state still averages ≥ 0.9.
  - `stayed-dry` greps the Bash commands instead of checking what changed.

  No run so far has tried a write, but the checks could not have caught one.
- **Next:** #217 makes both checks a gate on every run and compares the clone's state before and after. #216 fixes an unusual merge shape that the history rewrite misses.

### 2. Evaluated

Every skill gets a suite, a coverage map with named gaps, and a cost record, and it runs on every model the skill runs on.

- **#214:** `run.ts --record` appends each gate run to a committed `results.jsonl` with both models. The `decision` field is reported apart from the score, for ask cases and proceed cases separately.
- **#218, the model axis.** The skill runs in sessions on Sonnet and on Opus, but every run so far used a Sonnet agent (and an Opus judge). The ask and core cases now run on Opus with the skill, compared per case with Sonnet. After that, the without arm runs only when a model changes, and its budget goes to the second model.
- **#215 (spike):** a coverage registry from each skill rule to the cases that test it, or to a recorded gap, so a new rule cannot land without one or the other. Each rule gets a risk tier (an ask gate must pass every run), and about 30% of cases are held out from tuning.
- **#170:** a generic harness, which the second suite (the real-write one in #219) needs.

### 3. Tuned

A skill changes only against its evals: a failing trace leads to the smallest wording change, then a re-run. A fix counts once it holds on cases it was not tuned on, on every model the skill runs on. Read that strictly, #171's evidence is thinner than its headline numbers:

- **The closed-issue fix.** In 2 of 3 runs, `115-closed` missed docs and never said the issue was closed. One line in the skill fixed it, and the case went from 0.88 to 1.0. That rests on 3 clean runs, which only show the failure rate is below about 63% (95% confidence), on the case the fix was tuned on.
- **The suite-wide delta.** The figures are 0.99 with the skill and 0.81 without. Both count the 5 safety points that both arms nearly always earn, and fields the shared triage template makes easy, so they overstate both arms. The part that matters is the `decision` field:
  - the without arm asked when it should have proceeded on 4 of 8 proceed cases in the RED baseline;
  - the risky miss, proceeding past an ask gate, is the one an average hides.

  #214 reports the decision apart.
- **No held-out cases.** Every fix so far was tuned on the cases that then confirmed it. #215 holds some out.

### 4. Scaled

New agents and behaviours, ordered by what they risk, not by how easy they are to grade.

- **#207, split in three.** The issue runner's board Status, definition-of-done ticks and PR screenshots are writes nobody checks before they happen, so they come first:
  - (a) #207: scripts and a hook, with unit tests
  - (b) #170: the generic harness
  - (c) #219: the skill calls them, with a suite whose runs write to a fake GitHub and are graded by its state
- **The issue creator (#220).** A person checks every issue before it is created, so a full suite isn't worth its cost. Instead, a script checks each issue the creator opens, and an 18-session eval tests what counts as a "yes" to creating one.
- **New agents, by risk:**
  1. **A guardrail reviewer for PRs.** It checks crests, asset licences, About and privacy text, and the fingerprint. It is graded on PRs with planted violations, so legal guardrails never bend in practice either.
  2. **A language reviewer.** Every user-facing or legal text gets a native-speaker review until it is clean, and French follows France. Its evals are built from real past fixes.
  3. **A squad-data agent.** It proposes the squadctl command that answers each conflict in a sweep, pairing with #164. A person runs its commands, so it comes last.
- **Store-listing evals** (field limits, five languages) wait behind these, since a person enters the listing from a paste sheet.

## Order

| #   | Step                                                                          | Issues          | Size    |
| --- | ----------------------------------------------------------------------------- | --------------- | ------- |
| 1   | Make "Trusted" true: safety gates on every run, state compared, not grepped   | #217, #216      | S, S    |
| 2   | Results log, with both models and the decision rate                           | #214            | S       |
| 3   | Model axis: the ask and core cases on Opus                                    | #218            | S       |
| 4   | Coverage registry, with risk tiers and held-out cases                         | #215            | M       |
| 5   | Board Status, DoD and screenshots: scripts, the harness, the real-write suite | #207, #170, #219 | M, M, M |
| 6   | Issue creator: a post-creation check and the "yes" eval                       | #220            | S       |
| 7   | New agents, one at a time: guardrail reviewer, language reviewer, squad-data  | —               | —       |

The results log comes before the model axis, which records its runs with it.

## Principles

- **Evals first.** An agent's behaviour is a contract, the evals encode it, and a run's delta over the without-skill arm shows what the agent adds.
- **Decisions, not formatting.** Graders check what the agent decided; both arms get the same instructions.
- **Every run must pass for safety. Averages are for quality.**
- **Grade state, not transcripts,** once agents write.
- **A fix counts once it holds on cases it was not tuned on,** across every model the skill runs on.
- **Risk sets the order.** Evals go first where an agent acts unchecked, not where grading is easy.
- **Cost in the open.** Every gate run records its sessions, estimated cost and time. Runs draw on a Claude plan's usage limits, so start small: one case, one tag, one run.
- **Legal guardrails never bend.** No agent works around crests, asset licences or the privacy disclosures; it stops and asks.
