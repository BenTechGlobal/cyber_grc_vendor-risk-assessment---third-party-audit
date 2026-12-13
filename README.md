# Vendor Risk Assessment & Third-Party Audit Simulation

**Apex Microfinance Bank Ltd. × PaySwift Cloud Solutions**

A complete, end-to-end **Cybersecurity Governance, Risk & Compliance (GRC)** and **Third-Party Risk Management (TPRM)** portfolio project.

This repository demonstrates the practical skills required of a Junior / Entry-Level GRC Analyst and Third-Party Risk Assessor. It follows a realistic scenario in which a Nigerian microfinance institution evaluates a cloud payroll SaaS vendor before contract signature.

---

## Project Overview

| Item | Detail |
|------|--------|
| **Organization** | Apex Microfinance Bank Ltd. (Abeokuta, Ogun State, Nigeria) |
| **Vendor** | PaySwift Cloud Solutions (fictional cloud payroll provider) |
| **Assessor Role** | Junior GRC Analyst / Third-Party Risk Assessor |
| **Primary Frameworks** | ISO/IEC 27001:2022, NIST CSF 2.0, Nigeria Data Protection Act (NDPA) 2023 |
| **Assessment Type** | Document-based / questionnaire + evidence review (simulation) |
| **Final Recommendation** | **Conditional Approval** pending Corrective Action Plan completion |

**Business Context**  
PaySwift will process sensitive employee PII (including NIN, BVN, bank account details) and salary payments. Apex must confirm that adequate security controls exist before onboarding the vendor.

---

## What This Portfolio Demonstrates

Recruiters and hiring managers will see evidence that the author can:

- Translate business requirements into a formal Project Charter and clear scope boundaries
- Perform vendor criticality and data sensitivity classification
- Design and evaluate a security questionnaire mapped to ISO 27001 and NIST CSF
- Review simulated evidence and identify control gaps / deficiencies
- Apply a transparent qualitative risk scoring methodology (Likelihood × Impact)
- Maintain a professional Risk Register and Audit Findings Register (5Cs format)
- Develop a prioritized Corrective Action Plan with owners and target dates
- Write a defensible Vendor Approval Recommendation and Executive Summary
- Package work into clean, recruiter-ready documentation

---

## Repository Structure

```
vendor-risk-assessment-simulation/
├── README.md                          ← You are here
├── docs/
│   ├── project-charter.md             ← Formal authority, scope & objectives
│   ├── vendor-assessment-report.md    ← Master integrated assessment report
│   ├── executive-summary.md           ← One-page summary for leadership
│   └── vendor-approval-memo.md        ← Formal recommendation to CRO
├── spreadsheets/
│   └── vendor-risk-assessment.ods     ← Vendor Profile, Questionnaire, Evidence Log, Risk Register
├── audit/
│   ├── audit-workpapers.md            ← Testing procedures & observations
│   └── findings-register.csv          ← Formal findings (Condition–Criteria–Cause–Effect–Recommendation)
└── remediation/
    └── corrective-action-plan.csv     ← CAP with owners, dates & residual risk targets
```

---

## Key Findings at a Glance

| Finding ID | Title | Risk Rating | Status |
|------------|-------|-------------|--------|
| FIND-01 | Absence of Universal User MFA | High | CAP-01 – Mandatory MFA for all users |
| FIND-02 | Deficient Incident Notification SLA | Moderate | CAP-02 – 48-hour client notification clause |
| FIND-03 | Incomplete Contractor Vetting | Moderate | CAP-03 – Background checks for all personnel |

**Overall Residual Risk (post-remediation):** Moderate → targeting Low after CAP completion.

---

## How to Navigate This Portfolio

1. Start with **`docs/project-charter.md`** – understand purpose, scope and limitations.
2. Review the **spreadsheet** (`spreadsheets/vendor-risk-assessment.ods`) for the Vendor Profile, Questionnaire responses and Risk Register.
3. Read **`audit/audit-workpapers.md`** and **`audit/findings-register.csv`** for the evidence-based findings.
4. Examine the **Corrective Action Plan** in `remediation/`.
5. Read the formal **`docs/vendor-approval-memo.md`** and **`docs/executive-summary.md`**.
6. For the complete narrative, open **`docs/vendor-assessment-report.md`**.

---

## Tools Used

- LibreOffice Calc (Risk Register, Questionnaire, Evidence Tracker)
- Markdown (all documentation)
- Browser-based GitHub publishing (no command-line Git required)

No enterprise GRC platforms, Kali Linux, or paid tools were used — demonstrating that high-quality GRC work can be performed with free, lightweight tooling.

---

## Important Notes

- This is a **simulated portfolio project**. All vendor responses, evidence artifacts and findings are fictional and created for educational / demonstration purposes.
- No real organization or vendor was assessed.
- The project intentionally focuses on **document review and qualitative risk analysis** rather than live technical testing (consistent with many real-world TPRM engagements for SaaS vendors).

---

## Author

**Adepoju Gbenga Festus**  
Junior GRC Analyst / Third-Party Risk Assessor (Portfolio Project)

---

## License & Usage

This portfolio is published for educational and professional demonstration purposes. Feel free to fork, adapt the structure, or use it as a learning template. Please retain attribution if you republish substantial portions.
