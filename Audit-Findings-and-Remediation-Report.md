# Quarterly Access Audit: Findings and Remediation Plan

**Organization:** Apex Construction & Operations (Simulated Audit Scope)  
**Target Scope:** `Identity-Access-Review-Log.csv` (14 accounts reviewed)  
**Focus Areas:** Human access hygiene, service accounts, API keys, and AI agent permissions  

## 1. Key Problems Found

### Critical Issues (Fix Right Away)
* **Contractor access left open after exit (`IAM-002`):** A contractor kept admin access to cloud tools and VPN for weeks after the contract ended. Leaving old accounts active creates an easy entry point if credentials are leaked or reused.
* **Shared site-office login without MFA (`IAM-003`):** A site operations desk account with vendor scheduling and project record read/write access used a single shared password and no MFA. If something goes wrong, it is hard to tell who made the change.
* **Unowned service account with broad write access (`NHI-009`):** A billing sync account had wide read/write access to billing and vendor data with no assigned owner and a password that never changed.
* **AI agent approving payouts on its own (`NHI-010`):** A vendor invoice and claims agent could approve payouts up to INR 75,000 automatically without a human checking first.

### High Issues (Fix Soon)
* **Old permissions kept after a team move (`IAM-001`):** Someone moved from Finance Operations to Client Relations & Marketing four months ago but kept billing approval access.
* **Intern given production write access (`IAM-007`):** A project analytics intern had read/write access to live production data instead of working in a safe test or masked dataset.
* **Long-lived external vendor API key (`NHI-012`):** An external supplier billing API key ran for over a year without rotation or tight limits on which sites or endpoints it could reach.
* **AI agent editing vendor bank details from email (`NHI-013`):** A procurement agent reading outside vendor emails could also update vendor banking info, creating a real risk if a message is spoofed or manipulated.

### Medium Issues (Schedule Fixes)
* **Extra export rights (`IAM-005`):** An HR account had payroll export access that went beyond day-to-day needs.
* **Quiet backup account (`NHI-014`):** A project archive service account had no activity for nearly six months and lacked a fresh owner sign-off.

## 2. Practical Fixes
1. **Tighten offboarding and role-change checks:** Tie access removal directly to HR offboarding and role transfers so old permissions do not linger.
2. **Enforce MFA and replace shared logins:** Move shared site-office logins to named accounts with MFA enabled.
3. **Assign owners and rotate secrets:** Give every service account, API key, and AI agent a real owner, set expiry/rotation dates, and remove unused access.
4. **Put humans in the loop for risky AI actions:** Keep AI agents in draft or suggest mode for money moves, vendor payment updates, and permission changes.
