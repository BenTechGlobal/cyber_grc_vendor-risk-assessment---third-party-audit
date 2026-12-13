# Third-Party Audit Simulation Workpapers  
**PaySwift Cloud Solutions**

## 1. Audit Objective

To independently verify the operational effectiveness of PaySwift’s access control and incident management controls through sample-based document inspection and evidence review.

## 2. Scope & Criteria

**Scope**  
- Access control configurations and user authentication mechanisms  
- Incident Response Plan (IRP) content and notification provisions  

**Criteria**  
- ISO/IEC 27001:2022 – Control A.9 (Access Control)  
- NIST Cybersecurity Framework 2.0 – Protect (PR.AC) and Respond (RS.MA)  
- Nigeria Data Protection Act (NDPA) 2023 – breach notification expectations  

## 3. Audit Procedures & Test Results

### Test 1 – Access Control (MFA Sampling)

**Procedure**  
Requested a sample configuration export for 10 active user accounts with access to the payroll application and associated PII.

**Observation**  
- 8 of 10 accounts had MFA enforced.  
- 2 newly provisioned test accounts lacked active MFA enforcement at the time of review.

**Result**  
**Control Exception Noted** – MFA is not universally enforced for all users with access to sensitive payroll data.

**Related Finding**  
FIND-01 (Absence of Universal User MFA) – High risk rating.

---

### Test 2 – Incident Response Plan Review

**Procedure**  
Inspected `PaySwift-IR-Procedure-v2.1.pdf` specifically for client / customer notification SLAs and regulatory breach reporting commitments.

**Observation**  
The document outlines internal escalation steps and roles. However, it contains no explicit clause committing to notify client organizations within regulatory timeframes (e.g., 72 hours under NDPA expectations or contractual 48-hour targets).

**Result**  
**Control Deficiency Noted**.

**Related Finding**  
FIND-02 (Deficient Incident Notification SLA) – Moderate risk rating.

---

## 4. Additional Observations

- Background screening practices (reviewed via HR policy extracts) are applied consistently to core engineering staff but are optional or omitted for temporary / contract support personnel. This observation supports FIND-03.

## 5. Conclusion of Testing

The two formal tests performed identified control exceptions / deficiencies that have been escalated into the formal Findings Register and Corrective Action Plan. No evidence of intentional misrepresentation was observed; the gaps appear to stem from incomplete process maturity rather than willful non-compliance.

---

*These workpapers form part of a simulated GRC portfolio project. All evidence artifacts referenced are fictional.*
