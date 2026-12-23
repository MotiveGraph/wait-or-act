> **Moved to [Deal Desk → Wait or Act](https://github.com/MotiveGraph/deal-desk/tree/main/wait-or-act).** This repository preserves earlier releases and commit history. For current code, download [Deal Desk](https://github.com/MotiveGraph/deal-desk) and open `wait-or-act/` for the original commands. From the new repository root, run `python -I -B -S agent.py combined example` for the joined review. [Migration and input guide](https://github.com/MotiveGraph/deal-desk/blob/main/docs/combined.md).

<h1><picture>
  <source media="(max-width: 600px)" srcset="docs/cover-small.svg">
  <img src="docs/cover.svg" width="1200" alt="Wait or Act · Find the last safe moment to ask a buyer for clarification.">
</picture></h1>

**Put a limit on how long a deal can wait for an answer.** Compare a decision available now with a question that could unlock better terms. Include the cost of asking, the possibility of silence and the expiry of the fallback.

[Agent starter](docs/starter.md) · [Run an agent review](docs/agent-run.md) · [Compare runs](docs/agent-run.md#compare-two-reviews)

[**Use your data**](#use-your-own-data) &nbsp; · &nbsp; [Output JSON](docs/example-decision.json) &nbsp; · &nbsp; [Policy format](examples/early.json) &nbsp; · &nbsp; [Timing rules](src/timing.mjs)

| The fallback deadline | What to expect |
| --- | --- |
| **Bring** | An immediate option, possible answers, response delays, expiry rules and a minimum acceptable outcome. |
| **Read** | A worst-case loss, the time left to ask and a weighted comparison when response probabilities are available. |
| **Deal owner** | Review the downside with the deal owner. Recheck availability and permission when the buyer actually replies. |

Run `node handoff.mjs --example --brief` for a short decision with the example files. Add `--brief` to your `--folder` command for the same view of a private export. The saved JSON keeps the exact values for reconciliation.

## Is a clarification still worth the wait?

In the fictional offer, a two-minute wait risks $50. A six-minute wait reaches the expiry boundary and risks $1,150. The seller can accept $1,100 now. Asking costs $50 and could unlock $1,600. The current option expires at minute 12.

<picture>
  <source media="(max-width: 600px)" srcset="docs/decision-small.svg">
  <img src="docs/decision.svg" width="1080" alt="Waiting two minutes risks $50. Waiting six risks $1,150 against the same immediate option. Fictional case.">
</picture>

| Scenario | Result | Interpretation |
| --- | --- | --- |
| Wait 2 min | **$50** | At minute 8 the fallback remains available. The guaranteed net is $1,050 and the weighted mean is $1,300. |
| Wait 6 min | **$1,150** | Minute 12 closes the fallback. Silence leaves a negative $50 after fees, below the required floor. |
| Wait 8 min | **$1,150** | At minute 14 both options have expired. Every answer produces the same negative $50 after fees. |

Compare the [two-minute policy](examples/early.json) with the [six-minute policy](examples/late.json). Only the delay changes. An answer at the deadline arrives too late in both cases.

[Saved outcomes](docs/results.json) &nbsp; · &nbsp; [Command code](src/wait-review.mjs)

## How long can we wait for a reply?

Fictional replay with one change to the input.

| Expected delay | 2 minutes | 6 minutes |
| --- | --- | --- |
| Worst loss | $50 | $1,150 |
| Time left after waiting | 3 minutes | 1 minute late |
| Review | [REVIEW](docs/example-decision.json) | [HOLD](docs/changed-decision.json) |

The last safe wait is five minutes. A six-minute reply arrives after the fallback closes. Take the immediate option to the owner for review.

[Reproduce the change](docs/bring-your-data.md) · [Copy an agent prompt](docs/starter.md) · [See the terms route](https://github.com/ai-gtm-co/revenue-skills/blob/main/docs/routes.md#terms)

## Use your own data

Use Node.js 22.18 in the project root. Start in a private workspace with a new sibling folder. The first command creates sample files. The second reads that folder locally.

~~~sh
node handoff.mjs --init ../wait-or-act-input
node handoff.mjs --folder ../wait-or-act-input
~~~

Keep the original export read-only. Follow the [input map](docs/bring-your-data.md#input-map) to replace the sample files together for one authorized review. Run only the `--folder` command again. Keep the inputs and results outside Git.

**Read the result.** Read `worst_loss` with `floor_ok` before considering a weighted answer. `last_wait_minutes` sets the boundary for this policy. Recalculate if an option expires or its terms change.

[Operator guide](docs/operator-guide.md) · [Decision schema](docs/decision.schema.json) · [Save the decision privately](docs/bring-your-data.md#save-the-decision-privately)

## Review a folder

The folder command uses fictional inputs for this run. At two minutes, the worst loss is $50. Five minutes is the last acceptable wait.

~~~sh
node handoff.mjs --example
~~~

Expect `REVIEW` and exit 0. Review the question internally. Recheck permission and the deadline at reply.

[Set up your own folder](docs/bring-your-data.md) · [Expected summary](docs/example-decision.json) · [Change one condition](docs/changed-decision.json) · [Command reference](workflow.json)

## Run the example

From the project root, use Node.js 22.18 or later to run the fictional case locally.

~~~sh
node try-case.mjs
node try-case.mjs --json
~~~

Use `--json` to inspect the evidence. A successful replay can include a held decision. Open [Review.html](Review.html) locally to compare the outcomes.

## How the decision works

Evaluate yes, no and silence separately. Deduct the question fee in every branch. Require a strict expected improvement and at least $1,050 in each branch. Before the fallback closes, the break-even yes rate is 10%. The desk keeps the immediate option on a tie.

## Change the inputs

Try one change in a separate practice copy. Keep the original as a baseline.

~~~sh
node wait.mjs examples/early.json --json
~~~

In a private copy set the delay to five, then six. At five the fallback still exists. At six it has expired. At a safe delay try weights of 1, 4 and 5 for yes, no and silence. Exactly 10% yes cannot justify asking.

[Follow the input rules](docs/operator-guide.md) · [See the exact commands and exit codes](docs/replay.md)

## Who decides next

Ask the deal owner to document the fee, deadline and worst acceptable result. Use observed response weights only if defensible. Recheck the permission and available options when the answer actually arrives.

The sample weights are fictional. Arithmetic on declared contributions does not estimate actual reply probabilities. The tool drafts a choice and never contacts a buyer or reserves capacity.

## In the next review

Track how often replies arrive before the last safe minute. Compare realized waiting cost with the prior forecast and retain unanswered requests in the denominator.

[Compare both results and prepare the owner’s decision note](docs/decision-note.md)

When the answer changes which jobs compete for capacity, rebuild the resource options in [Deal Desk](https://github.com/MotiveGraph/deal-desk).

## Scope and feedback

Version 0.3.0. See the [rights notice](LICENSE). This edition adds no project-wide open-source license. After extraction, open [Handbook.html](Handbook.html) to search the guides offline. On GitHub the HTML links display source code. [Safe use](SECURITY.md) · [Report a discrepancy](CONTRIBUTING.md)

[Files also available in Revenue Skills](docs/shared-materials.md) · [Type and illustration notices](docs/design/README.md)
