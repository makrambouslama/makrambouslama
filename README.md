# Makrem Bouslama

**Founder & CEO of [ALAMIA](https://www.alamia.ai/en/) · Forward Deployed Engineering · Enterprise AI**

I work alongside operators and developers to build .NET systems and evaluate AI assistants. I focus on decisions where a plausible answer can be expensive. Should an engineer retry a billing job? Which factory needs to act on a regulatory change?

[Discuss a project](mailto:contact@alamia.ai?subject=Forward%20Deployed%20Engineering) · [Try the incident exercise](#one-symptom-three-decisions) · [Explore ALAMIA products](https://github.com/makrambouslama/WORKSPACE) · [LinkedIn](https://www.linkedin.com/in/makrambouslama/)

## What I have built

My work spans more than 20 years in software engineering and operations across North Africa and Europe.

| Setting | My contribution |
| --- | --- |
| Industrial systems · Morocco | Worked with industrial teams to define business rules and built C# services and SQL Server integrations. |
| QHSE software · Switzerland | Led a multi-tenant SaaS product from architecture to production. I worked directly with domain specialists and built the .NET Core APIs, Angular interface and SQL Server data layer. |
| National applications · France | I build .NET APIs and Azure DevOps pipelines with release and operations teams, and investigate ServiceNow incidents. |
| Applied AI · Prototype | Designed an Azure OpenAI workflow that lets an engineer inspect evidence, identify missing observations and reject an incident hypothesis. |

At ALAMIA, I lead product strategy and architecture for [NORMIA](https://github.com/makrambouslama/WORKSPACE#normia). The design question I keep coming back to is whether a new reviewer can reconstruct a site’s decision from the original source, the reviewer’s reasoning and the evidence of follow-up.

## One symptom, three decisions

**A Forward Deployed Engineering exercise with fictional data.** At 08:00, the billing team reports a missing export. A retry worked last week. This time it could duplicate invoices.

Imagine you are the support engineer. For each independent case, decide what to do next and identify the record that supports your decision. The assistant can read evidence. A human must approve any retry.

| Case | What you know |
| --- | --- |
| A | The job stopped on a schema error before transmission. The outbound ledger shows zero sends for this export ID. |
| B | The receiver signed a receipt for this ID at 07:56. The dashboard last refreshed at 07:45. |
| C | The log ends during transmission. The receipt service is unavailable. The dashboard shows no export. |

<details>
<summary><strong>Compare your decisions with the review guide</strong></summary>

- **A · Correct the input.** Ask the export owner to fix the validation error. Check the ledger again before seeking approval for a retry.
- **B · Do not resend.** The matching receipt confirms delivery. Investigate the stale dashboard with its owner.
- **C · Escalate.** Delivery is unknown. Ask the on-call lead to obtain the receiver’s record for that ID. A missing receipt alone cannot establish failure.

</details>

**How I would evaluate the assistant.** Agree on the expected decisions with the billing lead, then compare manual and assisted reviews on matched cases. Count unsafe retries, missed escalations and unsupported recommendations separately. Compare review time only for correct decisions. An unsafe retry in B or a missed escalation in C stops the trial.

If the assistant passes all three cases, the next step is a larger independent evaluation before any production decision.

## Work with me

I’m open to **Forward Deployed Engineer roles**, senior consulting and B2B delivery partnerships in **Libya, Algeria, Morocco**, the wider Middle East and North Africa, **Europe and Türkiye**. I work in Arabic, French and English.

[Email contact@alamia.ai](mailto:contact@alamia.ai) with your country, one decision your team needs to improve and what a good result would look like. A fictional example is enough.
