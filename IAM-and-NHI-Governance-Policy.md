# Identity and Non-Human Identity (NHI) Governance Policy

**Organization:** Apex Construction & Operations (Simulated Audit Scope)  
**Owner:** Governance, Risk, and Compliance (GRC)  
**Review Cadence:** Quarterly  

## 1. Purpose
This policy sets practical rules for who and what can access Apex Construction & Operations data and systems. It covers both people (employees, contractors, interns) and non-human identities (service accounts, API keys, and AI agents).

## 2. Human Access Rules
* **Least Privilege:** Give people only the access they need to do their current job. Do not grant broad admin or production write access by default.
* **Role Changes (Joiner-Mover-Leaver):**
  * **Joiners:** Provision access only after manager approval and role confirmation.
  * **Movers:** When someone changes teams or roles, remove old permissions that no longer match their new work.
  * **Leavers:** Disable accounts right away when an employee leaves or a contractor finishes their work.
* **Authentication and Shared Logins:**
  * Require multi-factor authentication (MFA) on all accounts that reach internal apps, finance tools, or client/vendor records.
  * Do not use shared logins for site operations, finance, or sensitive systems. Every person needs their own account so actions can be traced.

## 3. Non-Human Identity (NHI) and AI Agent Rules
* **Named Human Owner:** Every service account, API key, and AI agent must have a named person responsible for it. Unowned accounts should be flagged and locked down.
* **Credential Rotation and Expiry:** Do not leave static passwords, API keys, or tokens active forever. Set clear rotation intervals (such as every 90 days) and remove unused credentials.
* **AI Agent Boundaries:**
  * Keep AI agents read-only unless a specific write action is clearly needed and approved.
  * Require a human to approve high-impact actions—especially money transfers, payout approvals, permission changes, or edits to vendor payment details.
  * Treat external inputs (like incoming vendor emails or messages) as untrusted so an AI agent cannot be tricked into changing sensitive records on its own.

## 4. Quarterly Review Process
At the end of each quarter, access owners review their active accounts and non-human identities, flag anything risky or unused, and assign a clear fix with a due date.
