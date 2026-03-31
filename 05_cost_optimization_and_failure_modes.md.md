### Rationale

After designing the main parts of the pipeline, I want this step to review the full design from a practical point of view. The main purpose here is to make sure the design still fits within the budget and can handle common failure situations properly.

In this prompt, I want the AI to check the main cost areas, identify what can fail during normal traffic or during the daily spike, and give a simple set of implementation guidelines for the next phase.

### Prompt

You have now already designed:
- the overall AWS architecture
- the ingestion and buffering flow
- the storage and query approach
- the daily reporting and delivery workflow

Now focus on reviewing the design from a cost and reliability point of view.

Do not write code, IaC, or low-level implementation details in this step.

## Requirements for this step

Please do the following:

1. Check whether the full design is realistic under the total budget of **800 USD per month**
2. Identify important failure cases in the system
3. Explain how those failures can be handled or reduced
4. Give a short list of practical guidelines for the later implementation phase

## Guidance

Keep these points in mind:
- normal traffic is **5,000 logs per second**
- daily spike traffic is **100,000 logs per second** for **10 minutes**
- assume each log is about **1 KB**
- Amazon S3 is used for durable raw log storage
- the design may use one or more AWS services for buffering, querying, reporting, and email delivery
- keep the full system practical and cost-aware

## Important points

- Do not just say the design is under budget without showing rough reasoning
- If any part of the design seems too expensive, suggest a simpler or cheaper option
- Do not ignore failure cases during the burst traffic window
- Do not ignore failures in report generation or email delivery
- Keep the recommendations practical and easy to follow

## What I need from you

### 1. Rough cost breakdown
Give a simple cost breakdown for the main parts of the system, such as:
- raw log storage
- ingestion and buffering
- querying and reporting
- email delivery
- any other important part of the design

For each one, include:
- the main usage assumption
- a rough monthly cost estimate
- whether it is a major or minor cost driver

Also explain whether the total design stays within the **800 USD per month** budget. If not, suggest changes.

### 2. Failure cases
For each of the following, explain:
- what the failure might look like
- what impact it can cause
- how it can be handled or reduced

Failure cases to cover:
- ingestion service becoming slow or throttled
- buffering or consumer lag during the 100,000 logs/second spike
- temporary storage write failures
- daily report query or generation failure
- email sending failure

### 3. Practical implementation guidelines
Give a short and prioritized list of implementation guidelines for the next phase.

Examples:
- use IaC for all infrastructure
- avoid manual configuration drift
- store secrets securely
- monitor important health metrics
- add alerts for failures and backlog growth

## Output format

Please provide:
- a table with the rough cost breakdown
- a short subsection for each failure case
- a short bullet list of implementation guidelines

Do not generate code in this step.

Only focus on cost, reliability, trade-offs, and practical readiness for implementation.