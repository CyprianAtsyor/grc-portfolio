# Mini Compliance Program: ISO/IEC 27001:2022

A small but complete compliance program for a fictional SaaS startup. It follows the work a GRC analyst does when a growing company starts preparing for an audit or certification: define the scope, list the assets, choose a baseline of controls, assess where the company stands, and plan the fixes.

> The company, people and findings in this repository are fictional.

## Scenario

**Brightwave Software GmbH** is a 35-person Berlin startup selling a B2B project management platform on AWS. Its first enterprise customers have started asking for ISO 27001 certification. This project builds the foundation for that certification.

## What is in this repository

| File | Description |
|------|-------------|
| [`compliance-program-overview.md`](compliance-program-overview.md) | One-page overview: scope, goals, approach, current maturity, top gaps and next steps |
| [`control-matrix.csv`](control-matrix.csv) | 28 Annex A controls with requirement, process or asset, status, maturity, current state, owner, needed actions and priority |
| [`asset-inventory.csv`](asset-inventory.csv) | 17 assets with type, owner, classification and scope |
| [`gap-remediation-plan.csv`](gap-remediation-plan.csv) | The five most important gaps with realistic remediation steps, owners, effort, target and evidence |

## Method

1. **Choose the company and framework.** A fictional SaaS startup and ISO/IEC 27001:2022.
2. **Define the scope.** Systems, users, data types and boundaries, including what is out of scope and why.
3. **Identify the assets.** Each asset gets a type, an owner and a classification.
4. **Select the controls.** 28 of the 93 Annex A controls, chosen to cover all four themes and the way a cloud software company really works.
5. **Assess the current state.** Each control is rated implemented, partially implemented or not implemented, with a maturity score and a short description of what exists today.
6. **Assign owners and actions.** Every control has a responsible role and a concrete next step.
7. **Prioritize the gaps.** Five gaps are written up with remediation plans that a company of this size could carry out in 30 to 90 days.

## Results snapshot

| Result | Controls |
|--------|----------|
| Implemented | 5 |
| Partially implemented | 18 |
| Not implemented | 5 |

Average maturity is 1.6 out of 5, with technological controls (1.9) ahead of organizational (1.4) and people controls (1.4). 14 of the 28 controls are rated high priority.

The five gaps:

1. No incident response capability
2. Access lifecycle and privileged access not controlled
3. No asset inventory or information classification
4. No security awareness training
5. No central logging or monitoring

## Maturity scale

| Score | Level | Meaning |
|-------|-------|---------|
| 0 | Non-existent | Nothing in place |
| 1 | Initial | Done ad hoc, depends on individuals |
| 2 | Repeatable | Done regularly but informal or partly documented |
| 3 | Defined | Documented, approved and followed |
| 4 | Managed | Measured and reviewed with metrics |
| 5 | Optimized | Continuously improved |

## How the framework is structured

ISO/IEC 27001 has two parts. Clauses 4 to 10 describe the management system: context, leadership, planning and risk assessment, support, operation, performance evaluation and improvement. Annex A is a catalog of 93 controls in four themes: organizational (A.5), people (A.6), physical (A.7) and technological (A.8). A company decides which controls apply and records that decision in a Statement of Applicability. This project covers a subset of Annex A as a starting point.

## Notes on sources

- Control numbers and titles follow ISO/IEC 27001:2022 Annex A. The requirement column is written in my own words and is not the standard's text.
- The official standard is available from ISO: <https://www.iso.org/standard/82875.html>.
- A real program would also include a risk assessment, a Statement of Applicability for all 93 controls, approved policies and collected evidence. Those are listed as next steps in the overview.

## Skills demonstrated

- Reading and applying a compliance framework
- Scoping a management system and building an asset inventory
- Mapping controls to business processes, owners and evidence
- Rating maturity and prioritizing gaps by risk
- Writing realistic remediation plans
- Documenting compliance work clearly for auditors and managers
