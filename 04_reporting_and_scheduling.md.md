
### Rationale

After deciding how logs are stored and queried, the next step is to design how the daily report is generated and sent to users. I want this prompt to focus only on the reporting workflow, so the AI explains clearly how the daily job runs, how the report files are created, and how users receive them.

The main goal in this step is to make sure the reporting process is simple, reliable, and practical. It should also handle the requirement that report links remain accessible for a long time.

### Prompt

Assume that the previous steps are already completed, and that DNS logs are now stored in Amazon S3 in a format that can be queried.

Also assume that daily report data can be calculated from the stored logs using a suitable AWS query or analytics service.

Now focus only on the daily reporting, scheduling, and delivery part of the system.

Do not write code, IaC, scripts, or low-level implementation details in this step.

## Requirements for this step

The design should:
- run once every 24 hours
- calculate the required daily report metrics
- generate the same report in **`.json`**, **`.html`**, and **`.pdf`** formats
- store the report files durably
- email the reports or report links to a list of users
- make sure the reports remain accessible for months or years
- remain practical under the total budget of **800 USD per month**

## Guidance

Please use AWS services for this design.

Keep these points in mind:
- use a simple AWS-based scheduling method
- use a clear workflow for generating the report step by step
- use Amazon SES for email sending
- prefer stable long-term report access instead of short-lived temporary links
- avoid depending only on expiring signed URLs for long-term access

## What I need from you

### 1. Daily reporting workflow
Explain the full daily workflow step by step, including:
- how the reporting job is triggered every 24 hours
- how the report data is calculated from the stored logs
- how the output is generated in JSON, HTML, and PDF
- how the report files are saved in Amazon S3
- how users receive the reports by email

### 2. Scheduling and orchestration
Explain:
- what AWS service can be used to trigger the daily reporting job
- what AWS service can be used to manage the reporting steps
- why this approach is simple and reliable

### 3. Report storage and long-term access
Explain:
- where the report files should be stored
- how the file paths should be organized
- how report links can remain stable for a long time
- how the design avoids depending only on short-lived presigned URLs

### 4. Security and configuration
Explain:
- where recipient email addresses should be configured
- how sender details should be managed
- how secrets or sensitive values should be stored safely
- what basic IAM access is needed for the reporting workflow

### 5. Failure handling
Explain:
- what should happen if the daily query fails
- what should happen if HTML or PDF generation fails
- what should happen if email sending fails
- how retries or alerts can be handled in a simple way

### 6. Rough cost check
Give a short explanation of:
- rough daily or monthly cost of the reporting workflow
- approximate cost of query, report generation, and email sending
- why this part should stay a small part of the total budget

## Output format

Please provide:
- a step-by-step explanation of the daily reporting flow
- a table showing the main components and their purpose
- a short list of failure cases and how they are handled
- a short list of assumptions made in this step

Do not write code, IaC, SES templates, or scripts in this step.

Only focus on a clear and practical design for daily report generation, scheduling, and delivery.
