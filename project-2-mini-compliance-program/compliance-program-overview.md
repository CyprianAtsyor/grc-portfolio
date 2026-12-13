# Compliance Program Overview

**Organization:** Brightwave Software GmbH (fictional)
**Framework:** ISO/IEC 27001:2022, Annex A controls
**Assessment date:** December 2026
**Prepared by:** GRC analyst (portfolio project)

## 1. Organization profile

Brightwave Software is a Berlin-based startup with 35 employees. It sells a B2B project management platform as a subscription service. The platform runs on AWS (eu-central-1), the code lives in GitHub, and staff work from a shared coworking office and from home. Customers are companies, and the platform processes their business data and the personal data of their end users. The company is growing and its first enterprise customers are asking for ISO 27001 certification in their security questionnaires.

## 2. Scope of the program

| In scope | Out of scope |
|----------|--------------|
| The SaaS platform and its AWS production and development environments | Customers' own systems and networks |
| Source code, CI/CD pipeline and secrets | The coworking provider's building systems (covered by the supplier control A.5.19 and a yearly attestation) |
| Corporate IT: Google Workspace, Jira and Confluence, Slack, 35 laptops | Internal workings of third-party SaaS products (covered by supplier controls only) |
| Customer personal data, employee personal data and the processes that handle them | |

The full list of assets is in [`asset-inventory.csv`](asset-inventory.csv). Data is grouped into three classes: Public, Internal and Confidential.

## 3. Goals

1. Reach certification readiness for ISO 27001 within 12 months.
2. Close the high-priority gaps in the first 90 days so that customer security questionnaires can be answered with evidence.
3. Give every control a named owner and a review date.
4. Build the habit of regular reviews (access, backups, suppliers) so the program continues after certification.

## 4. Approach

I selected 28 of the 93 Annex A controls that fit a cloud-based software company and cover all four themes: organizational, people, physical and technological. For each control I recorded the requirement in my own words, the business process or asset it protects, the current state, a maturity score, an owner and the actions needed. The result is in [`control-matrix.csv`](control-matrix.csv).

## 5. Current maturity

Maturity is scored from 0 (non-existent) to 5 (optimized); the scale is explained in the README.

| Result | Controls |
|--------|----------|
| Implemented | 5 |
| Partially implemented | 18 |
| Not implemented | 5 |

| Theme | Controls assessed | Average maturity |
|-------|-------------------|------------------|
| Organizational | 10 | 1.4 |
| People | 5 | 1.4 |
| Physical | 2 | 1.5 |
| Technological | 11 | 1.9 |
| **All** | **28** | **1.6** |

The picture is typical for a young company: technical basics such as encryption, malware protection and change management are in place, but policies, processes and evidence are missing. 14 of the 28 controls are rated high priority.

## 6. Top five gaps

1. **No incident response capability** (A.5.24, A.6.8)
2. **Access lifecycle and privileged access not controlled** (A.5.15, A.5.18, A.6.5, A.8.2)
3. **No asset inventory or information classification** (A.5.9, A.5.12)
4. **No security awareness training** (A.6.3)
5. **No central logging or monitoring** (A.8.15, A.8.16)

Remediation steps, owners, effort and evidence for each gap are in [`gap-remediation-plan.csv`](gap-remediation-plan.csv).

## 7. Next steps

1. Approve the policy set and appoint an information security lead.
2. Carry out a formal risk assessment and agree a risk treatment plan.
3. Extend the matrix to all 93 controls and produce a Statement of Applicability.
4. Complete the five gap remediations and collect evidence as they close.
5. Run an internal audit and a management review.
6. Book the certification audit (Stage 1 and Stage 2) with an accredited body.
