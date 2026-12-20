# Financial Risk Systems — Regulatory and Audit Control Requirements

Regulatory and supervisory reference for financial risk technology projects, covering model risk management, data quality, financial reconciliation, capital calculations, stress testing, regulatory reporting and the associated internal controls and audit evidence.

Companion to [OSFI Software Development & Technology Audit Compliance Requirements](./OSFI%20Software%20Development%20%26%20Technology%20Audit%20Compliance%20Requirements.md) and [OSFI-Aligned Operating Principles](./OSFI-Aligned%20Operating%20Principles.md), which address technology governance, secure software delivery, change management and operational resilience.

## Table of contents

- [1. Purpose and applicability](#1-purpose-and-applicability)
- [2. Regulatory landscape](#2-regulatory-landscape)
- [3. Internal control and audit governance](#3-internal-control-and-audit-governance)
- [4. Model risk management](#4-model-risk-management)
- [5. Risk data aggregation and data integrity](#5-risk-data-aggregation-and-data-integrity)
- [6. Financial reconciliation and instrument-level reporting](#6-financial-reconciliation-and-instrument-level-reporting)
- [7. Regulatory capital and risk-weighted assets](#7-regulatory-capital-and-risk-weighted-assets)
- [8. Stress testing and capital planning](#8-stress-testing-and-capital-planning)
- [9. Regulatory reporting](#9-regulatory-reporting)
- [10. Technology and operational controls](#10-technology-and-operational-controls)
- [11. Control assessment and audit evidence](#11-control-assessment-and-audit-evidence)
- [12. Cross-functional responsibilities](#12-cross-functional-responsibilities)
- [13. Summary control reference](#13-summary-control-reference)
- [14. Primary sources](#14-primary-sources)

## 1. Purpose and applicability

This document consolidates regulatory and supervisory expectations relevant to the end-to-end processing of financial risk information. It provides a common reference for Business, Finance, Risk, Model Risk Management, Data, Technology, Operations, Compliance and Internal Audit functions.

The central control objectives are to establish that:

- source data are accurate, complete, appropriately governed and traceable;
- approved financial methodologies and models are implemented faithfully;
- calculations, classifications, aggregations and reconciliations are correct;
- regulatory reporting is complete and consistent with applicable instructions;
- exceptions, system changes and operational failures are appropriately managed;
- control design and operating effectiveness are supported by reviewable evidence.

The references serve different purposes: domestic regulations establish binding obligations within their scope; supervisory guidelines describe supervisory expectations; international standards establish principles implemented through national frameworks; reporting instructions specify the requirements for particular returns. Their applicability depends on the regulated legal entity, reporting obligation, jurisdiction, portfolio, regulatory approach and effective date.

Project-specific control ownership, thresholds, frequency, approvals and escalation processes are established through the institution's approved policies, requirements and governance arrangements. The control and evidence examples in this document illustrate practical ways to support the cited expectations without prescribing a particular software implementation.

## 2. Regulatory landscape

| Authority | Status | Relevant references |
| --- | --- | --- |
| Office of the Superintendent of Financial Institutions (OSFI) | Canadian federal prudential supervisor | E-23, E-18, Capital Adequacy Requirements (CAR), IRB implementation notes, BCAR reporting instructions |
| Federal Reserve Board (FRB) | US federal banking supervisor and regulator | SR 26-2, SR 13-1 / CA 13-1, Regulation Q, Regulation Y, stress-testing regulations, FR Y-14 and FR Y-9C |
| Office of the Comptroller of the Currency (OCC) and Federal Deposit Insurance Corporation (FDIC) | US federal banking agencies | Interagency model risk management and internal audit guidance |
| Basel Committee on Banking Supervision (BCBS) | International prudential standard setter, publishing through the Bank for International Settlements (BIS) | Basel Core Principles, BCBS 239 / SRP36, credit risk capital standards (CRE), stress-testing principles (RMA30) |

*US regulatory references are relevant to metrics, calculations and reporting outputs subject to US regulatory requirements, including CCAR-related processes, where applicable.*

International Basel standards inform national capital and supervisory frameworks but should not be treated as a single domestic legal rule. Depending on the institution's structure, Canadian and US obligations may apply to different legal entities or outputs within the same project.

### Important edition dates

| Reference | Status at research date |
| --- | --- |
| OSFI E-23 (2017) | Applicable preceding edition for institutions within its scope |
| OSFI E-23 (2027) | Published 11 September 2025; effective 1 May 2027 |
| Federal Reserve SR 26-2 | Issued 17 April 2026; supersedes SR 11-7 and SR 21-8 |
| Federal Reserve SR 13-1 / CA 13-1 | Revised 1 October 2025 |
| OSFI CAR 2027 | Effective 1 November 2026 or 1 January 2027 depending on fiscal year-end |
| BCAR 2027 reporting changes | Q1 2027 changes identified by OSFI in its October 2026 annual update |

Apply the edition relevant to the reporting period or operational activity. Historical guidelines and consultation drafts should be distinguished from effective final rules.

## 3. Internal control and audit governance

### 3.1 Basel Core Principles — Internal control and audit

**Source:** [Basel Core Principles, BCP40, Principle 26 (40.59–60)](https://www.bis.org/committees/bcbs/basel-framework/standard/bcp/40/inforce/2024-04-25/published/2024-04-25).

The principle addresses the adequacy of banks' internal control environments, including delegated authority, separation of incompatible functions, reconciliation, safeguarding of assets and independent assurance. It also assigns responsibility for the control environment to the board and senior management.

### 3.2 Independent Internal Audit

**Sources:**

- [BCBS — The internal audit function in banks (2012)](https://www.bis.org/publications/201206-guidelines-internal-audit-function-banks)
- [Federal Reserve SR 13-1 / CA 13-1 — Supplemental Policy Statement on the Internal Audit Function and Its Outsourcing](https://www.federalreserve.gov/supervisionreg/srletters/sr1301.htm), revised October 2025
- [Interagency Policy Statement on the Internal Audit Function and Its Outsourcing (2003)](https://www.federalreserve.gov/frrs/guidance/internal-audit-function-and-its-outsourcing-interagency-policy-statement.htm)

The BCBS guidance emphasises Internal Audit's independence, authority, competence and appropriate resources. The Federal Reserve's supplemental guidance addresses risk-based audit practices, governance and effectiveness of critical risk management functions. SR 13-1 excludes community banking organisations as defined in the letter.

The project team's responsibility for implementing and monitoring controls is distinct from the independent assessment of those controls. Internal Audit evaluates whether the institution's control environment is effective; it does not assume responsibility for developing and operating the controls it assesses.

### Project implications

- Identify control owners, approvers, operators and independent reviewers.
- Define the risk addressed by each control and the required response when it fails.
- Document the control's coverage, criteria, frequency and evidence.
- Maintain investigation, remediation and exception-approval processes.
- Preserve independence between control operation and independent assurance where required.

### Examples of audit evidence

- Approved governance and accountability documents.
- Risk and control inventories, including control design and operational procedures.
- Control execution records and exception reports.
- Evidence of review, escalation and remediation.
- Independent assurance findings and documented follow-up.

## 4. Model risk management

### 4.1 OSFI E-23 — Enterprise-Wide Model Risk Management (2017)

**Source:** [OSFI E-23 (2017)](https://www.osfi-bsif.gc.ca/en/guidance/guidance-library/enterprise-wide-model-risk-management-deposit-taking-institutions-guideline-2017), §§5.2–5.5.

Section 5.3 addresses independent review of model inputs, computation and reporting processes. Reviewing the computational component can involve assessing programming correctness and the underlying methodology. The guideline also discusses benchmarking and sensitivity analysis where appropriate.

The model documentation, approved intended use, assumptions, limitations, parameters and validation findings are important components of model governance.

### 4.2 OSFI E-23 — Model Risk Management (2027)

**Sources:** [Revised E-23](https://www.osfi-bsif.gc.ca/en/guidance/guidance-library/guideline-e-23-model-risk-management-2027) and [issuance letter](https://www.osfi-bsif.gc.ca/en/guidance/guidance-library/guideline-e-23-model-risk-management-2027-letter).

Published 11 September 2025; effective 1 May 2027. The revised framework applies on a risk-proportionate basis to federally regulated financial institutions within its defined scope.

| Principle | Supervisory expectation | Project relevance |
| --- | --- | --- |
| 2.1 | Model identification and inventory | Model identity, ownership, versions and lifecycle status |
| 3.1 | Model lifecycle policies and controls | Approved procedures and traceable controls |
| 3.2 | Suitability of model data | Data definitions and quality |
| 3.3 | Model development and documentation | Methodology, assumptions and implementation specifications |
| 3.4 | Independent model review | Assessment of conceptual soundness and performance |
| 3.5 | Model deployment | Quality-controlled configuration, testing, production deployment and change management |
| 3.6 | Monitoring and decommissioning | Monitoring standards and withdrawal of unsuitable models |

Principle 3.5 is particularly relevant to the implementation of previously fitted statistical or machine learning models. Model deployment should preserve model integrity and use appropriate testing to establish that the model behaves as expected in production.

### 4.3 US interagency model risk management guidance

**Sources:** [Federal Reserve SR 26-2, 17 April 2026](https://www.federalreserve.gov/supervisionreg/srletters/sr2602.htm) and the [full revised interagency guidance](https://www.federalreserve.gov/frrs/guidance/supervisory-guidance-on-model-risk-management.htm).

The Federal Reserve, OCC and FDIC issued revised guidance superseding SR 11-7 and SR 21-8. The Federal Reserve letter indicates particular relevance to its supervised organisations with total assets exceeding USD 30 billion. Model governance is proportionate to model and institutional risk.

| Section | Subject |
| --- | --- |
| IV | Model development and use |
| V | Model validation and monitoring |
| VI | Governance and controls |
| VII | Vendor and third-party products |

Section V distinguishes assessment of model design and assumptions, analysis of observed outcomes and ongoing monitoring. Section VI addresses accountability and the separation of responsibilities. Internal Audit generally evaluates the effectiveness of model risk management practices rather than duplicating model development or validation.

### 4.4 Model implementation control considerations

- Verify that the implemented model corresponds to the approved version, methodology and intended population.
- Verify model selection, segmentation, input transformations and assigned model parameters.
- Assess the implementation of decision conditions, thresholds, coefficients, terminal values, overrides and missing-value behaviour.
- Establish appropriate independent test results for ordinary cases, boundary conditions and exceptional inputs.
- Verify that model outputs are correctly attributed, transformed and propagated to downstream processes.
- Maintain traceability between approved specifications, deployment artefacts, test results, changes and production outputs.

### 4.5 Verification, validation and assurance

| Activity | Fundamental question |
| --- | --- |
| Implementation verification | Does the application reproduce the approved mathematical or financial specification? |
| Model validation | Is the model conceptually appropriate, reliable and fit for its intended use? |
| Ongoing monitoring | Does the model remain suitable as data, portfolios and conditions change? |
| Control testing | Does a specified control operate correctly for the tested cases? |
| Independent assurance | Are governance, control design and operating effectiveness adequate within the assessed scope? |

A successful implementation test is not a substitute for statistical model validation. A successful model validation does not independently establish correctness of every production deployment.

### Examples of audit evidence

- Model inventory and model approval records.
- Approved technical specifications, model configurations and parameter files.
- Implementation design and source-to-model mappings.
- Test cases, expected results, actual results and findings.
- Independent review or validation reports, limitations and approval conditions.
- Deployment verification and monitoring reports.
- Model-change histories and dependency version records.

## 5. Risk data aggregation and data integrity

### Supervisory reference

**Source:** [BCBS 239 / Basel Framework SRP36 — Risk data aggregation and risk reporting](https://www.bis.org/committees/bcbs/basel-framework/standard/srp/36/inforce/2019-12-15/published/2019-12-15).

SRP36 applies to systemically important banks under its defined scope and concerns internal risk management data and reporting. Its principles also provide a useful basis for wider financial and supervisory reporting processes.

| Principle | Reference | Control objective |
| --- | --- | --- |
| 1 — Governance | 36.19–23 | Accountable oversight and independent assessment |
| 2 — Data architecture and IT infrastructure | 36.24–26 | Consistent identifiers, metadata, data responsibilities and resilience |
| 3 — Accuracy and integrity | 36.27–31 | Reliable data, appropriate reconciliation and remediation |
| 4 — Completeness | 36.32–34 | Coverage of material exposures and explanation of exceptions |
| 5 — Timeliness | 36.35–38 | Availability of risk information at the necessary frequency |
| 6 — Adaptability | 36.39–41 | Flexible responses to changing requirements and scenarios |
| 7 — Accuracy of risk reports | 36.42 onward | Reliable information for risk decision-making |

### Project implications

Data quality should be controlled throughout the application lifecycle rather than assessed only at final reporting.

| Control area | Illustrative controls |
| --- | --- |
| Source data | Approved source systems, data contracts, required fields, reporting dates and snapshot completeness |
| Data definitions | Consistent nomenclature, precision, units, currency, effective dates and dataset grain |
| Referential integrity | Valid entity, instrument, counterparty, account and lookup relationships |
| Transformations | Correct filters, mappings, calculations, joins, date operations and permitted exclusions |
| Population completeness | Expected versus actual populations, partitions and material exposures |
| Duplicate detection | Uniqueness at the defined dataset grain and detection of unintended record multiplication |
| Aggregation | Consistent group dimensions, quantities and totals |
| Lineage | Traceability from authoritative sources through intermediate datasets to reported results |
| Exception management | Identification, classification, escalation and resolution of data-quality deficiencies |

### Examples of audit evidence

- Source-to-target mappings, data dictionaries and ownership records.
- Data lineage diagrams and approved transformation specifications.
- Input and output population counts, key integrity reports and partition manifests.
- Data-quality results, reconciliation records and exceptions.
- Versioned snapshots and run identifiers.
- Approved manual adjustments and workarounds, including associated mitigating controls.

## 6. Financial reconciliation and instrument-level reporting

### 6.1 General ledger reconciliation

**Sources:**

- [BCBS 239 / SRP36.27–31](https://www.bis.org/committees/bcbs/basel-framework/standard/srp/36/inforce/2019-12-15/published/2019-12-15)
- [Basel Core Principles, Principle 27 (40.61–62)](https://www.bis.org/committees/bcbs/basel-framework/standard/bcp/40/inforce/2024-04-25/published/2024-04-25)

SRP36.27(3) identifies reconciliation with authoritative bank data, including appropriate accounting balances, as a component of risk data accuracy. Core Principle 27 concerns the reliability of financial records and financial reporting, including governance of external audit.

### Project implications

Reconciliation should be based on approved accounting and risk data definitions. Relevant dimensions may include legal entity, GL account, reporting period, currency, portfolio and instrument.

| Control | Purpose |
| --- | --- |
| Population and scope | Establish the records and financial quantities subject to reconciliation. |
| Classification and mapping | Validate mappings between operational records, accounts and reporting categories. |
| Balance comparison | Compare equivalent quantities at the prescribed reconciliation grain. |
| Adjustment integrity | Identify authorised timing, currency, scope, accounting and consolidation adjustments. |
| Residual difference | Identify unresolved differences after applicable approved adjustments. |
| Exception review | Evaluate discrepancies according to approved criteria and escalation procedures. |

Reconciliation does not imply that all operational, risk and accounting values must be identical. Differences resulting from legitimate accounting treatment or differing reporting scopes should be documented and supported by evidence.

### 6.2 Instrument Fact Report (IFR)

An Instrument Fact Report's exact definition, required grain and downstream function are institution-specific. Its control requirements should be derived from the approved report specification and any regulatory reporting obligations it supports.

Relevant controls include:

- completeness and uniqueness at the defined instrument-level grain;
- accuracy of instrument attributes and classifications;
- consistency of risk parameters and model-output attribution;
- correct reporting dates, currency, units and value definitions;
- referential integrity with portfolio, entity, counterparty and accounting dimensions;
- reconciliation of instrument-level results with applicable downstream aggregations.

### Examples of audit evidence

- Approved reconciliation scope, mapping tables, reporting grain and tolerances.
- Source and GL snapshots, reconciled amounts and approved adjustments.
- Exception reports identifying gross and residual differences.
- Explanations, ownership, approval and closure records.
- Instrument population reconciliations and field-mapping validation.

Aggregate agreement should be supplemented with more granular checks where appropriate because offsetting errors may conceal individual discrepancies.

## 7. Regulatory capital and risk-weighted assets

### 7.1 International credit risk capital framework

**Source:** [Basel Framework — Calculation of RWA for credit risk (CRE)](https://www.bis.org/committees/bcbs/basel-framework/standard/cre?chapter=99).

| Chapter | Subject |
| --- | --- |
| CRE20–22 | Standardised credit risk calculations, ratings and credit risk mitigation |
| [CRE30](https://www.bis.org/committees/bcbs/basel-framework/standard/cre/30/inforce/2023-01-01/published/2020-03-27) | Internal Ratings-Based (IRB) approach and asset classes |
| [CRE31](https://www.bis.org/committees/bcbs/basel-framework/standard/cre/31/inforce/2023-01-01/published/2020-03-27) | IRB risk-weight functions |
| [CRE32](https://www.bis.org/committees/bcbs/basel-framework/standard/cre/32/inforce/2023-01-01/published/2020-03-27) | Risk components |
| CRE35 | Expected loss and provisions |
| [CRE36](https://www.bis.org/committees/bcbs/basel-framework/standard/cre/36/inforce/2023-01-01/published/2020-03-27) | IRB minimum requirements and validation |

CRE36.122–124 addresses the accuracy and consistency of rating and risk-estimation systems, comparisons of estimates with observed outcomes, and complementary quantitative validation.

### 7.2 Canadian regulatory capital

**Sources:**

- [OSFI CAR 2027 — issuance letter](https://www.osfi-bsif.gc.ca/en/guidance/guidance-library/capital-adequacy-requirements-guideline-2027-letter)
- [CAR 2027 — Chapter 4: Credit Risk — Standardized Approach](https://www.osfi-bsif.gc.ca/en/guidance/guidance-library/capital-adequacy-requirements-car-2027-chapter-4-credit-risk-standardized-approach)
- [CAR 2027 — Chapter 5: Credit Risk — Internal Ratings-Based Approach](https://www.osfi-bsif.gc.ca/en/guidance/guidance-library/capital-adequacy-requirements-car-2027-chapter-5-credit-risk-internal-ratings-based-approach)
- [Minimum requirements for internal ratings-based approaches — OSFI implementation note](https://www.osfi-bsif.gc.ca/en/guidance/guidance-library/minimum-requirements-internal-ratings-based-approaches)
- [Assessment of Regulatory Capital Models for Deposit-Taking Institutions (2027)](https://www.osfi-bsif.gc.ca/en/guidance/guidance-library/assessment-regulatory-capital-models-deposit-taking-institutions-2027)

CAR governs the applicable Canadian risk-based capital methodology. Select the effective rule edition and approved approach for the institution and portfolio. The 2027 issuance specifies 1 November 2026 and 1 January 2027 effective dates according to fiscal year-end.

The consolidated IRB note is particularly relevant to risk technology: §4 addresses data maintenance and §7 addresses rating-system validation. Section 7.6 includes the consistency of theoretical models and implemented applications among the matters to be examined.

### 7.3 US regulatory capital

**Source:** [12 CFR §217.31 — Mechanics for calculating risk-weighted assets for general credit risk](https://www.federalreserve.gov/frrs/regulations/section-21731-mechanics-for-calculating-risk-weighted-assets-for-general-credit-risk.htm), Regulation Q.

This section provides the US standardised treatment for general credit risk within its scope: the applicable exposure amount is multiplied by the applicable risk weight, and the qualifying exposure-level amounts are aggregated.

This is not a universal RWA formula. IRB and specialised exposure treatments require their separate applicable methodology.

### Project implications

| Control area | Verification objective |
| --- | --- |
| Regulatory approach | Correct jurisdiction, rule edition, permitted methodology and exposure classification |
| Risk inputs | Accuracy and lineage of PD, LGD, EAD, maturity and other applicable inputs |
| Regulatory treatment | Appropriate risk weights, credit risk mitigation, conversion factors, floors, caps and exceptions |
| Formula implementation | Fidelity to the applicable approved financial calculation, including rounding and sequencing |
| Aggregation | Accurate totals by exposure class, entity, portfolio and report |
| Reporting | Correct field mappings and reconciliation to the applicable return |

### Examples of audit evidence

- Applicable regulatory rule and approved interpretation.
- Model approvals and calculation specifications.
- Exposure classification and risk parameter lineage.
- Test results for formulas, adjustments, thresholds and exceptional cases.
- Instrument-level and aggregate calculation evidence.
- Reporting reconciliation and material discrepancy records.

## 8. Stress testing and capital planning

### 8.1 International and Canadian framework

**Sources:**

- [Basel Consolidated Guidelines RMA30 — Stress testing](https://www.bis.org/committees/bcbs/basel-consolidated-guidelines/module/rma/30)
- [OSFI E-18 — Stress Testing (2009)](https://www.osfi-bsif.gc.ca/en/guidance/guidance-library/stress-testing-guideline-2009), §§D–E

RMA30 Principle 6 addresses the data quality, granularity and infrastructure underpinning stress tests. OSFI E-18 covers programme evaluation, assumptions, data quality, system implementation, scenario selection and internal oversight.

### 8.2 Federal Reserve — Capital planning, supervisory stress tests and CCAR

**Sources:**

- [Federal Reserve — Stress Tests and historical CCAR exercises](https://www.federalreserve.gov/supervisionreg/stress-tests-capital-planning.htm)
- [12 CFR §225.8 — Capital Planning and Stress Capital Buffer Requirement](https://www.federalreserve.gov/frrs/regulations/section-2258-capital-planning-and-stress-capital-buffer-requirement.htm)
- [2026 Dodd-Frank Act Stress Tests](https://www.federalreserve.gov/supervisionreg/dfa-stress-tests-2026.htm)

Comprehensive Capital Analysis and Review (CCAR) historically included quantitative and qualitative assessments of capital adequacy. The Federal Reserve incorporated qualitative review into its confidential supervisory process in 2019 and replaced the separate quantitative CCAR evaluation with the stress capital buffer in 2020. The term may continue to be used internally, but current requirements should be drawn from applicable stress-testing, reporting and capital-planning rules.

Section 225.8(e) addresses the capital planning process and its required elements, including projected financial results and capital under relevant scenarios.

The Federal Reserve's stress-test exercise pages publish final scenarios, data definitions, methodology and aggregate/bank-level results. These are useful authoritative references for interpreting supervisory scenario data, not automatically expected results for an institution's internally developed models.

### Project implications

- Establish the correct approved scenarios, scenario data versions and economic variables.
- Verify scenario-to-model mapping, temporal alignment, units and transformations.
- Establish completeness of the applicable projection horizons and reporting populations.
- Verify that scenario-dependent risk and financial computations use approved methodologies.
- Reconcile scenario-, portfolio-, period- and entity-level outputs.
- Document any overlays, limitations and approved exceptions.
- Maintain traceability of inputs, methodology, run versions and reported projections.

### Examples of audit evidence

- Scenario specifications, source files, version records and data definitions.
- Approved projection methodology, assumptions and model mappings.
- Scenario completeness checks and computational test results.
- Output reconciliations and authorised adjustments.
- Run histories, review records and supporting reporting documentation.

## 9. Regulatory reporting

### 9.1 US Federal Reserve reporting

**Source:** [FR Y-14 Information Collection — Q&As](https://www.federalreserve.gov/publications/fr-y-14-qas/y-14-qas.htm).

| Report | Purpose | Official reference |
| --- | --- | --- |
| FR Y-14A | Annual capital assessments and projections across economic scenarios | [Forms and instructions](https://www.federalreserve.gov/apps/reportingforms/Report/Index/FR_Y-14A) |
| FR Y-14Q | Quarterly asset, capital, risk and revenue information | [Forms and instructions](https://www.federalreserve.gov/apps/reportingforms/Report/Index/FR_Y-14Q) |
| FR Y-14M | Monthly detailed loan-portfolio information for specified collections | [Forms and instructions](https://www.federalreserve.gov/apps/reportingforms/Report/Index/FR_Y-14M) |
| FR Y-9C | Consolidated financial statements for holding companies | [Forms and instructions](https://www.federalreserve.gov/apps/reportingforms/Report/Index/FR_Y-9C) |

The applicable reporting instructions govern each schedule's field definitions, reporting population, materiality, exceptions, dimensions and format. Historical editions are available through the official reporting-form pages.

Where reporting-review, certification or attestation requirements apply, the responsible functions require evidence that supports the relevant assertions. An application control result is one component of that evidence.

### 9.2 Canadian OSFI reporting — BCAR

**Sources:**

- [2026 Basel Capital Adequacy Reporting (BCAR)](https://www.osfi-bsif.gc.ca/en/data-forms/reporting-returns/filing-financial-returns/financial-reporting-instructions/2026-basel-capital-adequacy-reporting-bcar)
- [BCAR FAQ — Technical Specification](https://www.osfi-bsif.gc.ca/en/data-forms/reporting-returns/filing-financial-returns/financial-reporting-instructions/basel-capital-adequacy-reporting-bcar-faq-technical-specification)
- [OSFI 2026 annual update to the Manual of Reporting Forms and Instructions](https://www.osfi-bsif.gc.ca/en/guidance/guidance-library/2026-annual-update-manual-reporting-forms-instructions-deposit-taking-institutions)

BCAR provides the information supporting Canadian risk-based capital ratios. The relevant return instructions correspond to CAR calculation methodologies and include supplementary explanations, schedule definitions, sample returns and technical artefacts.

The October 2026 annual update identifies Q1 2027 changes. Select the forms, instructions, validation rules and technical specifications for the actual reporting period.

### Project implications

| Control area | Objective |
| --- | --- |
| Reporting eligibility | Correct reporting entity, population and applicable schedules |
| Definitions | Correct interpretation of field definitions, period, grain, units and prescribed treatment |
| Data mapping | Traceable source-to-report mappings and documented derivations |
| Completeness | All required populations, fields, dimensions and periods represented |
| Accuracy | Values derived from approved data and calculation methodologies |
| Reconciliation | Compatible fields reconciled to appropriate accounting, risk and regulatory reports |
| Format | Conformity to required file and submission specifications |
| Change control | Appropriate handling of revised forms, rules and instructions |
| Publication and review | Required approvals, submission controls and correction processes |

Technical format validation (for example, XML schema validation) establishes structural conformity. Financial accuracy, population completeness and regulatory interpretation require additional controls.

### Examples of audit evidence

- Effective forms and reporting instructions.
- Field mappings, rule definitions, change histories and applicability decisions.
- Validation and reconciliation results.
- Exception explanations and remediation evidence.
- Final reviewed and submitted report versions, receipt records and attestations where required.

## 10. Technology and operational controls

The companion OSFI technology-audit research covers the detailed requirements of B-13, E-21 and supporting guidelines. Their relevance continues throughout the financial risk processing lifecycle.

| Control area | Project consideration |
| --- | --- |
| Requirements and change management | Trace changes to authorised financial or technical requirements and retain approved testing and deployment evidence. |
| Configuration and model versions | Maintain approved versions of software, model artefacts, parameters and data mappings. |
| Execution dependencies | Verify required inputs, processing order and stage completion. |
| Retry and recovery | Prevent unintended duplicate or inconsistent results following retries and recoveries. |
| Output publication | Prevent or identify incomplete or invalid outputs according to approved failure procedures. |
| Security and access | Limit access to sensitive financial and customer data, production configuration and publication privileges. |
| Logging and traceability | Retain sufficient operational evidence, including run identity, data versions, outcomes and exceptions. |
| Operational resilience | Maintain dependencies, recovery procedures and continuity arrangements appropriate to application criticality. |

A successful orchestration job is evidence that the job completed according to its execution status. It does not, by itself, establish the accuracy or completeness of the financial information produced.

## 11. Control assessment and audit evidence

### 11.1 Control design and operating effectiveness

**Basis:** Basel Core Principle 26, BCBS internal audit guidance, Federal Reserve SR 13-1 and the institution's approved control assessment methodology.

| Assessment | Question |
| --- | --- |
| Risk assessment | What failure or adverse outcome is the control intended to address? |
| Control design | Is the control capable of addressing the stated risk? |
| Implementation | Is the control established at the required process or application stage? |
| Operating effectiveness | Did the control operate as designed over the assessed scope and period? |
| Exception management | Were identified failures reviewed, escalated and resolved appropriately? |

A control may be preventive or detective, automated or manual, or a combination. Its appropriate location, method and frequency depend on the risk, workflow and approved policy.

### 11.2 Evidence requirements

A structured control inventory can establish traceability between the requirement, the implemented control and the resulting assessment.

| Field | Description |
| --- | --- |
| Control identity | Unique reference, domain and risk addressed |
| Requirement reference | Applicable external source, approved internal requirement and effective version |
| Scope | Legal entity, data population, period, processing stage and relevant exclusions |
| Ownership | Control owner, operator, reviewer and escalation route |
| Control design | Check, acceptance criteria, timing, response and dependencies |
| Implementation reference | Application component, reconciliation, workflow or manual procedure |
| Execution evidence | Run identity, evaluated population, results, exceptions and applicable versions |
| Assessment | Design and operating findings, evidence limitations and review status |
| Remediation | Action, owner, due date, retest and closure evidence |

Evidence should be sufficient for an authorised reviewer to evaluate the conclusion, with controls over confidentiality, integrity and retention.

### 11.3 Exceptions and materiality

Distinguish:

- the numerical tolerance used for a computational or reconciliation comparison;
- the materiality of an identified issue or reporting discrepancy;
- the required escalation, correction and approval action.

A small numerical deviation may be evidence of a systematic implementation defect. Multiple small discrepancies may accumulate to a material aggregate impact. Thresholds and exception-treatment policies should be established by the appropriate responsible functions.

Controls that cannot be assessed due to unavailable data or evidence should be identified as such rather than treated as effective.

## 12. Cross-functional responsibilities

The following table illustrates typical responsibilities. Actual role assignments follow institutional governance and approved ownership records.

| Function | Typical responsibility |
| --- | --- |
| Business / Product | Intended business outcome, requirements and applicability of business rules |
| Finance / Accounting | Accounting treatment, GL mapping, reconciliation rules and financial reporting |
| Risk / Regulatory Capital | Risk methodology, credit-risk treatment, capital calculations and risk reporting |
| Model owner / developer | Approved model methodology, configuration, intended use, limitations and monitoring |
| Independent Model Risk / Validation | Independent challenge and assessment of model risk, suitability and performance |
| Data owner / steward | Authoritative definitions, source-data quality and authorised data access |
| Technology / Engineering | Accurate implementation, technical controls, testing, change management and operational support |
| Operations / Reporting | Execution, reconciliation, exception management and report production within assigned scope |
| Compliance | Interpretation and oversight of applicable regulatory obligations |
| Internal Audit | Independent assurance regarding the design and effectiveness of governance and controls |

Control responsibilities can be shared across these functions. Ownership of an underlying model, financial definition, source system or regulatory interpretation remains distinct from ownership of its technology implementation.

## 13. Summary control reference

| Control domain | Principal regulatory or supervisory reference | Core evidence |
| --- | --- | --- |
| Governance and control effectiveness | BCP40 Principle 26; BCBS internal audit guidance; SR 13-1 | Risk and control inventory, ownership, assessment and remediation |
| Model implementation | OSFI E-23 2017 §5.3; 2027 §D and Principle 3.5; SR 26-2 §§IV–VI | Approved artefacts, implementation test results and deployment evidence |
| Data integrity and transformations | BCBS SRP36.25–34; OSFI IRB note §4 | Data contracts, mappings, lineage and quality results |
| GL reconciliation | BCBS SRP36.27(3); BCP40 Principle 27 | Reconciled balances, adjustments and exceptions |
| Instrument-level report | BCBS SRP36 Principles 2–4 and 7; approved report specification | Population, attribution, field and aggregation checks |
| Credit risk and RWA | Basel CRE; OSFI CAR Chapters 4–5; Regulation Q where applicable | Classification, parameter, formula and aggregation verification |
| Stress testing and CCAR | RMA30; OSFI E-18; Regulation Y §225.8 | Approved scenarios, completeness, calculation and reporting evidence |
| Regulatory reporting | FR Y-14 and FR Y-9C; BCAR reporting instructions as applicable | Effective instructions, mappings, reconciliations and final reporting records |
| Execution and change | OSFI B-13, E-21 and E-23 | Versioned deployment, run histories, failure and control records |

## 14. Primary sources

### International

- Basel Committee on Banking Supervision. [Core Principles and assessment criteria — BCP40](https://www.bis.org/committees/bcbs/basel-framework/standard/bcp/40/inforce/2024-04-25/published/2024-04-25), Principles 26–27.
- Basel Committee on Banking Supervision. [Risk data aggregation and risk reporting — SRP36](https://www.bis.org/committees/bcbs/basel-framework/standard/srp/36/inforce/2019-12-15/published/2019-12-15) (BCBS 239).
- Basel Committee on Banking Supervision. [The internal audit function in banks](https://www.bis.org/publications/201206-guidelines-internal-audit-function-banks), June 2012.
- Basel Committee on Banking Supervision. [Calculation of RWA for credit risk — CRE](https://www.bis.org/committees/bcbs/basel-framework/standard/cre?chapter=99).
- Basel Committee on Banking Supervision. [Stress testing — RMA30](https://www.bis.org/committees/bcbs/basel-consolidated-guidelines/module/rma/30).

### Canada

- OSFI. [Enterprise-Wide Model Risk Management — E-23 (2017)](https://www.osfi-bsif.gc.ca/en/guidance/guidance-library/enterprise-wide-model-risk-management-deposit-taking-institutions-guideline-2017).
- OSFI. [Model Risk Management — E-23 (2027)](https://www.osfi-bsif.gc.ca/en/guidance/guidance-library/guideline-e-23-model-risk-management-2027), effective 1 May 2027.
- OSFI. [Stress Testing — E-18 (2009)](https://www.osfi-bsif.gc.ca/en/guidance/guidance-library/stress-testing-guideline-2009).
- OSFI. [Capital Adequacy Requirements Guideline (2027) — Letter](https://www.osfi-bsif.gc.ca/en/guidance/guidance-library/capital-adequacy-requirements-guideline-2027-letter).
- OSFI. [Minimum requirements for internal ratings-based approaches](https://www.osfi-bsif.gc.ca/en/guidance/guidance-library/minimum-requirements-internal-ratings-based-approaches), including §§4 and 7.
- OSFI. [Assessment of Regulatory Capital Models for Deposit-Taking Institutions (2027)](https://www.osfi-bsif.gc.ca/en/guidance/guidance-library/assessment-regulatory-capital-models-deposit-taking-institutions-2027).
- OSFI. [2026 Basel Capital Adequacy Reporting (BCAR)](https://www.osfi-bsif.gc.ca/en/data-forms/reporting-returns/filing-financial-returns/financial-reporting-instructions/2026-basel-capital-adequacy-reporting-bcar).
- OSFI. [2026 Annual Update to the Manual of Reporting Forms and Instructions](https://www.osfi-bsif.gc.ca/en/guidance/guidance-library/2026-annual-update-manual-reporting-forms-instructions-deposit-taking-institutions).

### United States

- Federal Reserve, OCC and FDIC. [Revised Guidance on Model Risk Management (SR 26-2)](https://www.federalreserve.gov/supervisionreg/srletters/sr2602.htm), April 2026.
- Federal Reserve. [Supplemental Policy Statement on the Internal Audit Function and Its Outsourcing (SR 13-1 / CA 13-1)](https://www.federalreserve.gov/supervisionreg/srletters/sr1301.htm), revised October 2025.
- Federal Reserve. [Interagency Policy Statement on the Internal Audit Function and Its Outsourcing](https://www.federalreserve.gov/frrs/guidance/internal-audit-function-and-its-outsourcing-interagency-policy-statement.htm), 2003.
- Federal Reserve. [Regulation Q — 12 CFR §217.31](https://www.federalreserve.gov/frrs/regulations/section-21731-mechanics-for-calculating-risk-weighted-assets-for-general-credit-risk.htm).
- Federal Reserve. [Regulation Y — 12 CFR §225.8](https://www.federalreserve.gov/frrs/regulations/section-2258-capital-planning-and-stress-capital-buffer-requirement.htm).
- Federal Reserve. [Stress Tests](https://www.federalreserve.gov/supervisionreg/stress-tests-capital-planning.htm).
- Federal Reserve. [FR Y-14 Information Collection Q&As](https://www.federalreserve.gov/publications/fr-y-14-qas/y-14-qas.htm).
- Federal Reserve. [FR Y-9C Reporting Forms and Instructions](https://www.federalreserve.gov/apps/reportingforms/Report/Index/FR_Y-9C).

The applicable editions, reporting instructions and institutional policies should be reviewed as regulatory requirements and project scope evolve. The references provide a shared foundation for identifying appropriate controls, responsibilities and audit evidence across the financial risk project.
