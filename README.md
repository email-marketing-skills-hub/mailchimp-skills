# Mailchimp Skills – Automations.app

**If these skills were useful, please give this repo a star ⭐.**

![Mailchimp Skills cover: 12 skills for Mailchimp email marketing](assets/cover.svg)

[Automations.app](https://automations.app/) · [MIT License](LICENSE)

Plan, troubleshoot and improve Mailchimp email marketing with 12 standalone skills. Start with a goal, anonymized settings, or an aggregate report. The pack can draft, analyze, and recommend changes; it does not connect a Mailchimp account, send email, or modify live settings.

## Install

**Claude Code:** Clone the repository and load it locally:

```bash
git clone https://github.com/email-marketing-skills-hub/mailchimp-skills.git
claude --plugin-dir ./mailchimp-skills
```

Try `/mailchimp-skills:mailchimp-segmentation` or `/mailchimp-skills:mailchimp-reporting`. On other [Agent Skills](https://agentskills.io/specification) hosts, install the complete folders you need from `skills/` using the host’s instructions.

## Try it

> Design a Mailchimp segment for first-time buyers from the last 45 days who are eligible for marketing email. Exclude people already enrolled in the post-purchase flow. Return exact AND/OR logic and examples that should and should not match. Don’t change anything in the account.

See the [worked example](examples/campaign-optimization.md) for a reporting-to-experiment handoff.

## Skills

| Skill | Best for |
| --- | --- |
| [Account audit](skills/mailchimp-account-audit/SKILL.md) | Audit a Mailchimp account from sanitized reports or user-provided settings and prioritize audience, campaign, deliverability, and automation fixes. |
| [Audience architecture](skills/mailchimp-audience-architecture/SKILL.md) | Design Mailchimp audiences, tags, groups, and merge fields for a new setup or consolidation. Choose this for durable contact organization rather than a one-off target list. |
| [Contact import and consent QA](skills/mailchimp-contact-import-qa/SKILL.md) | Prepare a Mailchimp contact import or cleanup from a sanitized CSV and validate field mappings, consent provenance, suppression records, duplicates, and safe defaults. |
| [Segmentation](skills/mailchimp-segmentation/SKILL.md) | Build Mailchimp segment rules for targeting or suppressions using tags, groups, signup data, purchases, or recent campaign engagement. |
| [Email campaign drafts](skills/mailchimp-campaign-drafts/SKILL.md) | Draft Mailchimp newsletters, launches, or promotional emails with a subject line, preview text, body, and a send-ready review checklist. Does not send. |
| [Automation flow design](skills/mailchimp-automation-flows/SKILL.md) | Plan Mailchimp Marketing Automation Flows for welcome, onboarding, re-engagement, and lifecycle messages with clear timing, branches, and exit rules. |
| [Ecommerce flow design](skills/mailchimp-ecommerce-flows/SKILL.md) | Plan Mailchimp ecommerce automations for abandoned carts, post-purchase education, win-back, and replenishment using evidence from store events. |
| [A/B test design](skills/mailchimp-ab-testing/SKILL.md) | Design a Mailchimp A/B or multivariate email experiment and interpret the result without overreacting to noisy opens or small samples. |
| [Campaign reporting](skills/mailchimp-reporting/SKILL.md) | Analyze Mailchimp email campaign and automation reports from aggregate CSVs or authorized read-only data. Compare outcomes and explain metric caveats. |
| [Deliverability triage](skills/mailchimp-deliverability/SKILL.md) | Triage Mailchimp delivery and engagement changes from redacted reports and domain-authentication evidence. Distinguish bounces, complaints, bot activity, and tracking effects. |
| [Signup forms and growth](skills/mailchimp-forms-and-growth/SKILL.md) | Plan Mailchimp signup forms, preference capture, and permission-based audience growth for a landing page, website, or newsletter. |
| [Marketing API review](skills/mailchimp-marketing-api/SKILL.md) | Plan or review read-only Mailchimp Marketing API data access for audiences, campaigns, and reports. Use for integration design, not to send or modify data. |

## Limits

Standalone guidance, not an official Mailchimp plugin or a live connector. Feature availability depends on your Mailchimp plan and store integration. Never share credentials or raw subscriber lists in a prompt.
