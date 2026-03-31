### Rationale

This file is required in the assignment. In this step, I want the AI to review its own design and check for a few common mistakes that can happen in a pipeline like this.

The main issues I want it to check are:
- using temporary report links that may expire too soon
- hard-coding secrets or email addresses
- suggesting services that may go beyond the budget
- using a weak design that may lose logs during the large traffic spike

I am adding this review step so the AI checks for these problems before moving to final implementation.

### Prompt

Before finalizing any architecture, configuration, or implementation for this DNS log pipeline, perform a self-review focused on common mistakes, wrong assumptions, and security risks.

Please check the design carefully in the following areas:

### 1. Long-term report access
Make sure the design for report access does not depend only on short-lived temporary links.

Check that:
- report links can remain usable for months or years
- the design does not rely only on expiring S3 presigned URLs
- if temporary links are mentioned, clearly explain their limitation and suggest a better long-term access pattern

### 2. Secrets and configuration
Make sure that sensitive values are not hard-coded.

Check that:
- secrets such as credentials, keys, or tokens are not placed directly in code or configuration examples
- recipient email addresses are not hard-coded inside the application logic
- secure configuration sources are used for secrets and settings

### 3. Budget realism
Make sure the design still fits the total budget of **800 USD per month**.

Check that:
- no expensive always-on service is included without clear justification
- no part of the design assumes unlimited scaling without cost impact
- the final design still remains practical and cost-aware

### 4. Reliability during traffic spike
Make sure the system can still handle the daily burst safely.

Check that:
- the design can handle **100,000 logs per second for 10 minutes**
- logs are buffered durably and not kept only in temporary memory
- the design avoids data loss as much as possible
- retries and duplicate handling are considered where needed

## What I need from you

Please produce a short **Review and Corrections** section that:
- lists any issue you found in the above areas
- explains how you corrected it
- clearly says if no correction was needed for any area

Only after this review should the design be treated as ready for final implementation steps.