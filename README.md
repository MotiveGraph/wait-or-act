<h1><picture>
  <source media="(max-width: 600px)" srcset="docs/cover-small.svg">
  <img src="docs/cover.svg" width="1200" alt="Wait or Act · Waiting two minutes risks $50. Waiting six risks $1,150 against the same immediate option. Fictional example.">
</picture></h1>

[**Run the example**](#run-the-example) &nbsp; · &nbsp; [Compare two decisions](docs/decision-note.md) &nbsp; · &nbsp; [Use your data](docs/bring-your-data.md) &nbsp; · &nbsp; [Operator guide](docs/operator-guide.md) &nbsp; · &nbsp; [Input](examples/early.json) &nbsp; · &nbsp; [Saved results](docs/results.json) &nbsp; · &nbsp; [Source](src/wait-review.mjs)

**Waiting two minutes risks $50. Waiting six risks $1,150 against the same immediate option.**

The desk can take $1,100 now. A favorable answer would unlock $1,600 for a $50 question fee. The immediate offer expires at minute 12. At minute 6, the length of the wait changes what happens if no one replies.

## Run the example

Open a terminal at the root of the extracted folder. Use Node.js 22.18 or later. The fictional example runs locally without installing packages or connecting an account.

~~~sh
node try-case.mjs
node try-case.mjs --json
~~~

The first command checks each saved outcome. The second prints the evidence behind it. Exit 0 from the rehearsal means the outputs match, including any holds. Open [Review.html](Review.html) locally to make your own call and compare the outcomes.

## Is a clarification still worth the wait?

<picture>
  <source media="(max-width: 600px)" srcset="docs/decision-small.svg">
  <img src="docs/decision.svg" width="1080" alt="Waiting two minutes risks $50. Waiting six risks $1,150 against the same immediate option. Fictional case.">
</picture>

| Scenario | Result | Interpretation |
| --- | --- | --- |
| Wait 2 min | **$50** | At minute 8 the fallback remains available. The guaranteed net is $1,050 and the weighted mean is $1,300. |
| Wait 6 min | **$1,150** | Minute 12 closes the fallback. Silence leaves a negative $50 after fees, below the required floor. |
| Wait 8 min | **$1,150** | At minute 14 both options have expired. Every answer produces the same negative $50 after fees. |

Compare the [two-minute policy](examples/early.json) with the [six-minute policy](examples/late.json). Only the delay changes. Both options use exclusive deadlines and integer USD cents.

## How the decision works

Evaluate yes, no and silence separately. Deduct the question fee in every branch. Require a strict expected improvement and at least $1,050 in each branch. Before the fallback closes, the break-even yes rate is 10%. The desk keeps the immediate option on a tie.

## Change the inputs

Copy the necessary inputs to a private folder outside the repository. Preserve a baseline and use a separate, authorized source for the facts that govern the decision. Start with the bundled example below.

~~~sh
node wait.mjs examples/early.json --json
~~~

In a private copy set the delay to five, then six. At five the fallback still exists. At six it has expired. At a safe delay try weights of 1, 4 and 5 for yes, no and silence. Exactly 10% yes cannot justify asking.

[Follow the input rules](docs/operator-guide.md) · [See the exact commands and exit codes](docs/replay.md)

## Who decides next

Ask the deal owner to document the fee, deadline and worst acceptable result. Use observed response weights only if defensible. Recheck the permission and available options when the answer actually arrives.

The sample weights are fictional. Arithmetic on declared contributions does not estimate actual reply probabilities. The tool drafts a choice and never contacts a buyer or reserves capacity.

## Review a folder

At two minutes, the worst loss is $50. Five minutes is the last acceptable wait. This is the fictional input for the folder command.

~~~sh
node handoff.mjs --example
~~~

Expect `REVIEW` and exit 0. Review the question internally. Recheck permission and the deadline at reply.

[Set up your own folder](docs/bring-your-data.md) · [Expected summary](docs/example-decision.json) · [Change one condition](docs/changed-decision.json) · [Command reference](workflow.json)

## In the next review

Track how often replies arrive before the last safe minute. Compare realized waiting cost with the prior forecast and retain unanswered requests in the denominator.

[Compare both results and prepare the owner’s decision note](docs/decision-note.md)

## Scope and feedback

Version 0.3.0. See the [rights notice](LICENSE). This edition adds no project-wide open-source license. After extraction, open [Handbook.html](Handbook.html) to search the guides offline. On GitHub the HTML links display source code. [Safe use](SECURITY.md) · [Report a discrepancy](CONTRIBUTING.md)

[Files also available in Revenue Skills](docs/shared-materials.md) · [Type and illustration notices](docs/design/README.md)
