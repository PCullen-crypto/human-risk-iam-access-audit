# human-risk-iam-access-audit

Quarterly Identity and Access Management (IAM) governance review simulating an internal audit across human accounts, service accounts, API keys, and autonomous AI agents for **Apex Construction & Operations** (a fictional organization modeled on real construction, site administration, and procurement workflows).

The review focuses on practical operational access risks—privilege creep after role changes, orphaned vendor accounts, shared site-office logins, ownerless service accounts, stale API tokens, and over-privileged AI agents operating without human sign-off.

## Repository Contents

* `Identity-Access-Review-Log.csv` — 14-record quarterly access review dataset covering staff, contractors, service accounts, API keys, and AI agents, including risk findings, severity ratings, and remediation actions.
* `IAM-and-NHI-Governance-Policy.md` — Baseline access control rules covering Joiner-Mover-Leaver (JML) workflows, least privilege, Non-Human Identity (NHI) ownership, key rotation, and AI agent approval boundaries.
* `Audit-Findings-and-Remediation-Report.md` — Summary of high-risk audit gaps, control breakdown analysis, and prioritized remediation steps.

## Audit Scope & Review Criteria

Each identity in `Identity-Access-Review-Log.csv` was evaluated against four core controls:

1. **Least Privilege & Role Alignment:** Does current access match the user's active department and job function?
2. **Lifecycle Hygiene (Joiner-Mover-Leaver):** Were permissions updated on role transfer or revoked upon offboarding?
3. **Authentication & Accountability:** Is individual login enforced with MFA, or are credentials shared across staff?
4. **Non-Human Identity (NHI) & AI Agent Governance:** Does every service account, API key, and AI agent have a named human owner, rotation schedule, and read/write scope boundary?

## Summary of Findings

* **Total Identities Reviewed:** 14 (8 Human Accounts, 6 Non-Human Identities)
* **Critical Findings:** 4 (Orphaned contractor admin access, unmonitored AI agent approving payouts, shared site-office login without MFA, ownerless billing sync service account)
* **High Findings:** 4 (Privilege creep after department transfer, unrotated vendor API key, over-scoped procurement AI assistant, over-privileged intern account)
* **Medium Findings:** 2 (Excessive payroll export permissions, dormant backup service account missing owner sign-off)
* **Compliant / Pass:** 4 (Properly scoped least-privilege identities with active MFA/rotation and named owners)
