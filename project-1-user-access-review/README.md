# User Access Review: Financial System

A hands-on user access review (UAR) for a small company whose financial system has accumulated excessive and outdated permissions. The goal is to show how to evaluate access against job duties, document the findings, and prioritize the fixes, not just run tools.

> All employees, names and permissions in this repository are fictional.

## Scenario

A company has five employees who all still have access to the financial system:

| Role | Notes |
|------|-------|
| Accounting | Uses the ledger and payables daily |
| Human Resources | Manages employee records and compensation |
| Sales | Manages customers and earns commission |
| IT | Maintains the system |
| Former employee | Left the company 2 weeks ago, account still active |

The task: decide who still needs which access, document what to investigate, recommend changes, and decide what to fix first.

## Method

For each account I asked the same questions:

1. **What does this person do?** Access must follow the job, not the other way around (least privilege).
2. **What can the account do today?** Read, write, approve, administer.
3. **What is the gap?** Anything beyond what the role needs, or any combination of rights that lets one person control a whole process (segregation of duties).
4. **What evidence do I need before changing it?** Logs, last login, activity history.
5. **Who confirms the change?** Access is owned by the business, so department managers or the CFO approve changes that depend on how the role is actually used.

## Findings

| Employee | Department | Main problem | Recommendation |
|----------|------------|--------------|----------------|
| Jonas Weber | Procurement (left 2 weeks ago) | Active account with vendor-edit and payment-approval rights | Disable today, keep for audit, rotate shared credentials |
| Sofia Marin | Sales | Can see payroll | Remove; check logs for past access |
| Tobias Brandt | IT | Full admin plus read/write on all financial records | Technical admin only, separate admin account |
| Maria Keller | Accounting | Admin rights, payroll access and payment approval combined | Remove admin and payroll; set approval limit |
| Daniel Okafor | Human Resources | Ledger, vendor and AP access | Reduce to payroll only |

The full table with current access, recommended access and the reasoning for each person is in [`user-access-review.csv`](user-access-review.csv).

## Priorities

| # | Issue | When |
|---|-------|------|
| 1 | Former employee still has an active account | Today |
| 2 | Salesperson can see payroll | This week |
| 3 | IT admin has full access to financial data | Within 2 weeks |
| 4 | Accounting has admin rights and too much combined access | Within 2 weeks |
| 5 | HR has ledger, vendor and payables access | Within 30 days |
| 6 | Root cause: offboarding and review process | Within 30 days |

**Why this order:**

- **The former employee comes first.** It is the only account that nobody is entitled to use, so any activity on it is suspect. The first step is to disable it, not delete it, so the logs stay available as evidence.
- **Payroll exposure is second.** It is a quick fix, and if the logs show access it may also be a personal-data issue under GDPR/DSGVO, which means involving the data protection officer.
- **IT and Accounting follow.** These are privilege and segregation-of-duties problems. They matter, but they need coordination with managers rather than an emergency change.
- **HR is lower risk.** Their access is partly justified and only needs trimming.
- **The root cause is last on the list but matters most.** Fixing five accounts does not help if the same gaps return next month.

The investigation steps, actions and approvers for each item are in [`remediation-priorities.csv`](remediation-priorities.csv).

## What I would investigate first (former employee)

- Last login date and source IP, and whether any login happened after the last working day
- Vendor master or bank-detail changes in the last 90 days
- Payments and purchase orders the account approved
- API keys, service accounts and shared passwords the person knew
- Access to connected systems (email, VPN, other applications)
- Why the account was not disabled: no link between HR leaver notices and IT

## Root cause and process fixes

- Trigger account disablement automatically from the HR leaver process, on the last working day
- Run this review for every user, not only these five, and look for other orphaned or shared accounts
- Repeat the access review quarterly, and monthly for administrators
- Require manager approval and a documented reason for every new permission
- Log and review administrator activity

## Key concepts

- **Least privilege:** give each person only the access their job requires.
- **Segregation of duties:** no single person should be able to create, approve and pay.
- **Joiner, mover, leaver (JML):** access must be granted, adjusted and removed as people join, change roles and leave.
- **Access recertification:** managers periodically confirm that each person's access is still needed.

## Repository contents

| File | Description |
|------|-------------|
| [`README.md`](README.md) | Overview, method, findings and priorities |
| [`user-access-review.csv`](user-access-review.csv) | Employee, department, current access, recommended access, reason |
| [`remediation-priorities.csv`](remediation-priorities.csv) | Issues ranked by priority, with investigation steps, actions and approvers |
