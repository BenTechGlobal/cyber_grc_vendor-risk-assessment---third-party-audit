# Vendor Risk Assessment Report  
**PaySwift Cloud Solutions – Cloud Payroll Services**

**Prepared for:** Chief Risk Officer, Apex Microfinance Bank Ltd.  
**Prepared by:** Adepoju Gbenga Festus, Junior GRC Analyst  
**Assessment Date:** October 2026  
**Report Version:** 1.0  
**Classification:** Internal – Confidential (Simulation)

---

## 1. Executive Summary

Apex Microfinance Bank Ltd. engaged in a structured Third-Party Risk Assessment of PaySwift Cloud Solutions prior to outsourcing monthly payroll processing and employee records management. PaySwift will handle highly sensitive employee Personally Identifiable Information (PII), including National Identification Numbers (NIN), Bank Verification Numbers (BVN), bank account details, and salary data.

**Overall Risk Rating:** Moderate  
(Inherent risk assessed as High; residual risk expected to reduce to Low–Moderate upon successful completion of the Corrective Action Plan.)

**Recommendation:** **Conditional Approval** of PaySwift Cloud Solutions, subject to verified remediation of three identified control gaps within the agreed timelines.

**Key Strengths**
- Strong encryption posture (AES-256 at rest; TLS 1.2/1.3 in transit)
- Annual independent penetration testing with documented remediation
- Formal Information Security Policy approved at executive level
- Appointed Data Protection Officer and published privacy notice aligned with NDPA 2023

**Key Weaknesses**
- Multi-Factor Authentication (MFA) not enforced for all user accounts
- Incident Response Plan lacks explicit client breach notification SLAs
- Background screening not consistently applied to contract / temporary personnel

Full approval should be deferred until evidence of CAP completion is reviewed and accepted.

---

## 2. Project Charter Summary

| Element | Detail |
|---------|--------|
| **Project Title** | Vendor Risk Assessment and Third-Party Audit Simulation |
| **Target Organization** | Apex Microfinance Bank Ltd., Abeokuta, Ogun State, Nigeria |
| **Target Vendor** | PaySwift Cloud Solutions (fictional SaaS payroll provider) |
| **Sponsor** | Chief Risk Officer (CRO) |
| **Assessor** | Junior GRC Analyst – Adepoju Gbenga Festus |
| **Primary Drivers** | Protection of employee PII, regulatory compliance (NDPA 2023), operational resilience of payroll processes |

**In-Scope**
- Cloud-hosted payroll application, database, authentication mechanisms, employee self-service portal
- Third-party hosting infrastructure (AWS)
- Domains: Governance, Access Control, Encryption, Vulnerability Management, Incident Response, Business Continuity, Data Privacy

**Out of Scope**
- Physical site inspection of PaySwift offices (reliance on SOC 2 Type II summaries)
- Active penetration testing or vulnerability scanning of live systems

**Limitations**
Assessment is based on point-in-time review of questionnaires, simulated policy extracts, and evidence artifacts rather than continuous monitoring or on-site testing.

---

## 3. Vendor Profile & Criticality Assessment

| Attribute | Detail |
|-----------|--------|
| **Vendor Name** | PaySwift Cloud Solutions |
| **Service Description** | Cloud-based automated payroll, tax calculation, and HR records portal |
| **Data Types Processed** | Employee Names, NIN, BVN, Bank Account Details, Salaries |
| **Data Sensitivity** | High (PII + Financial Information) |
| **Business Criticality** | Critical (failure impacts monthly salary disbursement) |
| **System Access** | Direct API and web portal integration with employee database |
| **Hosting** | AWS (Frankfurt Region) |
| **Subcontractors** | Yes (cloud hosting + SMS notification gateway) |
| **Initial Risk Classification** | **High** |

Because the vendor processes high-sensitivity data and supports a critical business process, a rigorous questionnaire-based assessment and evidence review was warranted.

---

## 4. Security Questionnaire Evaluation (Summary)

A structured 10-question core questionnaire (expandable to 25 in operational use) was administered across key domains. Selected results:

| Q_ID | Domain | Evaluation Status | Key Observation |
|------|--------|-------------------|-----------------|
| Q01 | Governance | Satisfactory | Formal IS Policy signed by CEO (Jan 2026) |
| Q02 | Access Control | Partial / Gap | MFA enforced for admins; optional for regular users |
| Q03 | Data Protection | Satisfactory | AES-256 at rest; TLS 1.2/1.3 in transit |
| Q04 | Vulnerability Management | Satisfactory | Annual external pen test + quarterly internal scans |
| Q05 | Incident Response | Deficiency | IRP exists but lacks explicit client notification timelines |
| Q06 | Business Continuity | Satisfactory | Daily backups; annual restoration testing |
| Q07 | Personnel Security | Deficiency | Background checks for engineering staff only |
| Q08 | Subcontractor Risk | Gap | Relies on AWS SOC 2; no formal records for SMS gateway |
| Q09 | Privacy & Compliance | Satisfactory | DPO appointed; NDPA-aligned privacy notice |
| Q10 | Data Return / Deletion | Satisfactory | Data returned/deleted within 90 days of termination |

Full questionnaire responses and expected evidence requirements are maintained in the accompanying spreadsheet (`spreadsheets/vendor-risk-assessment.ods`).

---

## 5. Evidence Review Summary

| Ev_ID | Document Requested | Mapped Q | Review Status | Notes |
|-------|--------------------|----------|---------------|-------|
| EV-01 | Information Security Policy | Q01 | Accepted | Comprehensive, current, board-approved |
| EV-02 | MFA Configuration Standard | Q02 | Accepted with Reservation | Admin MFA confirmed; user MFA toggleable |
| EV-03 | Penetration Test Summary | Q04 | Accepted | Oct 2025 external test; medium findings remediated |
| EV-04 | Incident Response Plan | Q05 | Deficiency Identified | Missing mandatory client notification clause |
| EV-05 | HR Onboarding & Screening | Q07 | Deficiency Identified | Core staff checked; contractors omitted |

---

## 6. Risk Assessment Methodology

**Formula:** Risk Score = Likelihood × Impact  

**Likelihood Scale (1–5):** Rare → Almost Certain  
**Impact Scale (1–5):** Negligible → Critical  

**Risk Rating Bands**
- Low (1–4): Acceptable – monitor periodically
- Moderate (5–9): Treatment plan within 90 days
- High (10–16): Immediate remediation within 30 days
- Critical (17–25): Executive escalation / potential contract halt

---

## 7. Vendor Risk Register (Key Entries)

| Risk ID | Risk Description | Likelihood | Impact | Inherent Score | Existing Controls | Residual Score | Treatment |
|---------|------------------|------------|--------|----------------|-------------------|----------------|-----------|
| RSK-01 | Unauthorized access due to optional user-level MFA | 4 | 4 | 16 (High) | Admin MFA + password complexity | 8 (Moderate) | Mandate MFA for all users (30 days) |
| RSK-02 | Delayed incident notification violating regulatory duties | 3 | 4 | 12 (High) | General IRP in place | 6 (Moderate) | Update IRP with 48-hour client SLA |
| RSK-03 | Insider threat via unvetted contract personnel | 3 | 3 | 9 (Moderate) | Core staff screening | 4 (Low) | Extend background checks to all contractors |
| RSK-04 | Subcontractor security blind spots (SMS gateway) | 3 | 3 | 9 (Moderate) | AWS SOC 2 relied upon | 6 (Moderate) | Require sub-service provider due diligence documentation |

---

## 8. Audit Simulation Workpapers (Summary)

**Audit Objective**  
Independently verify operational effectiveness of access control and incident management controls through sample-based document inspection.

**Criteria**  
ISO/IEC 27001:2022 Control A.9 (Access Control) and NIST CSF 2.0 (PR.AC, RS.MA).

**Key Test Results**
- **Test 1 – MFA Sampling:** Of 10 sampled accounts, 8 had MFA enforced; 2 newly provisioned test accounts did not. → Control Exception Noted.
- **Test 2 – IRP Review:** Plan outlines internal escalation but contains no explicit client notification commitment within regulatory timeframes. → Control Deficiency Noted.

Detailed workpapers are available in `audit/audit-workpapers.md`.

---

## 9. Audit Findings Register

Findings are documented using the standard 5Cs structure (Condition, Criteria, Cause, Effect, Recommendation).

| Finding ID | Title | Risk Rating | Recommendation |
|------------|-------|-------------|----------------|
| FIND-01 | Absence of Universal User MFA | High | Enforce mandatory MFA globally via identity provider policies |
| FIND-02 | Deficient Incident Notification SLA | Moderate | Revise IRP to incorporate explicit 48–72 hour client breach notification SLAs |
| FIND-03 | Incomplete Contractor Vetting | Moderate | Update HR onboarding policy to mandate background checks for all workers with data access |

Full findings with Condition / Criteria / Cause / Effect details are recorded in `audit/findings-register.csv`.

---

## 10. Corrective Action Plan (CAP)

| Action ID | Finding Ref. | Corrective Action | Priority | Owner | Target Date | Required Evidence |
|-----------|--------------|-------------------|----------|-------|-------------|-------------------|
| CAP-01 | FIND-01 | Enable mandatory MFA for all user roles | High | PaySwift IT Security Lead | 15 Nov 2026 | Admin console screenshot showing 100% MFA enforcement |
| CAP-02 | FIND-02 | Update IRP with 48-hour client notification SLA | Moderate | PaySwift Compliance Officer | 30 Nov 2026 | Revised IRP document with updated clause |
| CAP-03 | FIND-03 | Implement mandatory background screening for all contract personnel | Moderate | PaySwift HR Manager | 15 Dec 2026 | Updated HR checklist + sample background check policy |

Upon verified closure of CAP items, residual risk for the three findings is expected to fall to Low.

---

## 11. Vendor Approval Recommendation

**It is recommended that Apex Microfinance Bank CONDITIONALLY APPROVE PaySwift Cloud Solutions** for the provision of cloud payroll processing services.

Full (unconditional) approval should be withheld until PaySwift provides satisfactory evidence that CAP-01, CAP-02 and CAP-03 have been implemented and verified by the Assessor / CRO designate.

**Required Contractual Safeguards**
1. Data Processing Agreement (DPA) fully compliant with the Nigeria Data Protection Act (NDPA) 2023.
2. Contractual obligation for annual SOC 2 Type II attestation report submission.
3. Right-to-audit clause and requirement to notify Apex of any material control changes or security incidents within defined timelines.

---

## 12. Conclusion

PaySwift Cloud Solutions demonstrates a solid foundational security program appropriate for a growing SaaS provider. The identified gaps are remediable within a short timeframe and do not, in the Assessor’s professional judgment, constitute grounds for outright rejection of the vendor — provided the Corrective Action Plan is executed and verified.

The Conditional Approval approach balances business need for efficient payroll outsourcing with appropriate risk management and regulatory due diligence.

---

**Document Control**

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | October 2026 | Adepoju Gbenga Festus | Initial formal assessment report |

*This document is part of a simulated GRC portfolio project. All vendor data, evidence, and findings are fictional and created solely for educational and professional demonstration purposes.*
