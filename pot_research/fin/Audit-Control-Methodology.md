# Audit Control Methodology

Independent computational verification framework implemented as a Python library for specification-driven model verification, financial risk computation, data reconciliation, downstream reporting validation and audit evidence generation.

> The framework is designed to answer the following questions:
>
> - Does the implementation faithfully reproduce the specified mathematical mechanisms?
> - Are model parameters interpreted and applied correctly?
> - Are boundary conditions and missing-value semantics consistent with the specifications?
> - Are downstream financial calculations, reconciliations and reporting outputs correct and complete?
> - Does the system produce consistent and reproducible results?
> - Do existing application controls effectively prevent or detect discrepancies?

## Table of Contents

- [1. Purpose](#1-purpose)
- [2. Scope of Verification](#2-scope-of-verification)
- [3. Verification Architecture](#3-verification-architecture)
    - [3.1 Independent Computational Verification](#31-independent-computational-verification)
    - [3.2 Verification Layers](#32-verification-layers)
    - [3.3 Independence and Reference Quality](#33-independence-and-reference-quality)
- [4. Verification Methodologies](#4-verification-methodologies)
- [5. Control Catalogue](#5-control-catalogue)
    - [5.1 Input Data Validation](#51-input-data-validation)
    - [5.2 Data Transformation Verification](#52-data-transformation-verification)
    - [5.3 Model Implementation Verification](#53-model-implementation-verification)
         - [5.3.1 Native Decision Tree Reconstruction and Model Inference Verification](#531-native-decision-tree-reconstruction-and-model-inference-verification)
    - [5.4 Financial Calculation Verification](#54-financial-calculation-verification)
    - [5.5 General Ledger Reconciliation](#55-general-ledger-reconciliation)
    - [5.6 Instrument Fact Report (IFR)](#56-instrument-fact-report-ifr)
    - [5.7 Risk-Weighted Assets (RWA)](#57-risk-weighted-assets-rwa)
    - [5.8 Comprehensive Capital Analysis and Review (CCAR)](#58-comprehensive-capital-analysis-and-review-ccar)
    - [5.9 Pipeline Execution Integrity](#59-pipeline-execution-integrity)
    - [5.10 Data Lineage and Reproducibility](#510-data-lineage-and-reproducibility)
- [6. Computational Verification Framework](#6-computational-verification-framework)
    - [6.1 Library Architecture](#61-library-architecture)
    - [6.2 Key Alignment and Comparison](#62-key-alignment-and-comparison)
    - [6.3 Acceptance Criteria and Tolerances](#63-acceptance-criteria-and-tolerances)
    - [6.4 Execution and Integration Strategy](#64-execution-and-integration-strategy)
- [7. Assessment of Existing Application Controls](#7-assessment-of-existing-application-controls)
    - [7.1 Control Identification and Design Assessment](#71-control-identification-and-design-assessment)
    - [7.2 Operating Effectiveness Testing](#72-operating-effectiveness-testing)
- [8. Control Inventory and Traceability](#8-control-inventory-and-traceability)
    - [Initial Inventory Template](#initial-inventory-template)
- [9. Evidence and Discrepancy Management](#9-evidence-and-discrepancy-management)
    - [9.1 Verification Result](#91-verification-result)
    - [9.2 Result Interpretation](#92-result-interpretation)
    - [9.3 Investigation and Remediation](#93-investigation-and-remediation)
    - [9.4 Evidence Management](#94-evidence-management)
- [10. Implementation Roadmap](#10-implementation-roadmap)
- [11. Implementation Considerations](#11-implementation-considerations)
- [12. Reference Frameworks](#12-reference-frameworks)

## 1. Purpose

Establish a systematic, specification-driven approach to assess the correctness, completeness, consistency and traceability of the application's financial risk computations and reporting processes.

The methodology has two complementary objectives:

1. **Computational verification:** Establish whether the application produces the expected results in accordance with approved technical specifications, model parameters and financial calculation rules.
2. **Control assessment:** Establish whether existing application controls are appropriately designed, implemented and operating effectively to prevent or detect errors.

The methodology prioritises independently reproducible evidence over subjective inspection of implementation code. Source code inspection remains necessary to identify existing controls, understand exception handling and establish traceability between requirements and implementation.

The framework provides reusable computational components for independent reference implementations, automated verification, financial reconciliation, discrepancy analysis and audit evidence generation.

## 2. Scope of Verification

The framework encompasses the following verification domains, with processing dependencies and control boundaries defined by the application architecture and approved technical specifications.

| Domain | Control objective |
| --- | --- |
| Input data validation | Establish the accuracy, completeness and suitability of source data. |
| Data transformation verification | Establish the correctness of filtering, joins, mappings, feature derivation and temporal transformations. |
| Model implementation verification | Establish that the production implementation faithfully reproduces the approved model. |
| Financial calculation verification | Establish the correctness of post-model computations and financial quantities. |
| General Ledger (GL) reconciliation | Identify and explain differences between in-scope financial data and authoritative accounting records. |
| Instrument Fact Report (IFR) | Establish the completeness, granularity and accuracy of instrument-level reporting data. |
| Risk-Weighted Assets (RWA) | Establish the correctness of applicable regulatory capital calculations and aggregations. |
| Comprehensive Capital Analysis and Review (CCAR) | Establish the integrity of in-scope stress-testing calculations, scenario processing and reporting outputs. |
| Pipeline execution integrity | Establish that all required processing stages execute completely and consistently. |
| Data lineage and reproducibility | Establish that outputs can be traced to their inputs, logic, configuration and execution context. |

## 3. Verification Architecture

### 3.1 Independent Computational Verification

The production implementation and an independently developed reference implementation are evaluated against the same approved requirements and equivalent input data. Their outputs are aligned and compared using defined verification criteria.

```mermaid
flowchart TD
    S["Approved Technical Specifications"] --> P["Production Implementation"]
    S --> R["Reference Implementation"]
    I["Identical Input Data"] --> P
    I --> R
    P --> A["Production Outputs"]
    R --> E["Expected Outputs"]
    A --> V["Verification Engine"]
    E --> V
    V --> D["Discrepancy Analysis"]
    V --> X["Audit Evidence"]

    class S,I slate
    class P,A lavender
    class R,E purple
    class V magenta
    class D amber
    class X pink

    classDef amber fill:#715d47,stroke:#fca875,color:#ffdbb9,stroke-width:1px
    classDef lavender fill:#504861,stroke:#d5c4ef,color:#ede5fa,stroke-width:1px
    classDef magenta fill:#78456e,stroke:#d98ac7,color:#f5c6eb,stroke-width:1px
    classDef pink fill:#6e4963,stroke:#f0a6ca,color:#ffd4eb,stroke-width:1px
    classDef purple fill:#564072,stroke:#c3a5ff,color:#e4d6ff,stroke-width:1px
    classDef slate fill:#242d38,stroke:#94bfff,color:#d2e4fa,stroke-width:1px
```

The reference implementation serves as an independent computational benchmark, not a replica of the production code. It should be derived from approved technical specifications, model artefacts, authoritative data definitions and applicable financial rules.

Where identical source inputs cannot be supplied directly, differences in input snapshots, effective dates, configuration versions, precision and preprocessing must be reconciled before drawing conclusions.

### 3.2 Verification Layers

Verification should be performed at multiple levels to isolate the origin of discrepancies.

| Layer | Verification target | Evidence |
| --- | --- | --- |
| Component | Individual calculations, predicates, mappings or transformations | Expected-versus-actual values and targeted test cases |
| Stage | Intermediate datasets and model outputs | Key-aligned comparisons, population checks and statistics |
| End-to-end | Complete source-to-output processing | Reconciled report outputs and traceable processing history |
| Application controls | Mechanisms intended to detect or prevent defects | Implementation references, execution records and controlled test results |

A successful pipeline execution does not, by itself, establish computational correctness. Similarly, agreement at an aggregate level does not establish the correctness of individual records, because offsetting errors may conceal discrepancies.

### 3.3 Independence and Reference Quality

- Develop the reference logic from the requirements rather than by translating or importing production calculation functions.
- Establish the authority and effective version of specifications, parameter files, mappings and reporting instructions.
- Validate the reference implementation using hand-calculated examples, approved model outputs, golden datasets or other independently established expectations.
- Review ambiguous requirements with their owners; do not silently resolve ambiguities through assumptions.
- Document any shared dependencies between implementations and the resulting limitations.
- Treat discrepancies as investigation findings until their root causes are established; the reference implementation may itself contain errors.

Computational independence refers to the separation of reference and production calculation logic. The methodology provides verification evidence to support the institution’s established model validation, internal audit and regulatory compliance functions, with organisational independence governed by the applicable policies.

## 4. Verification Methodologies

| Methodology | Application |
| --- | --- |
| Independent replication | Recompute expected results from approved specifications, parameters and source data. |
| Differential testing | Compare production and independently calculated values at the appropriate reporting grain. |
| Boundary-value testing | Test thresholds, date transitions, rounding boundaries and minimum or maximum supported values. |
| Property-based testing | Generate inputs to verify specified logical or mathematical invariants over a broad range of cases. |
| Metamorphic testing | Verify defined relationships between outputs after controlled input transformations, where such relationships are valid. |
| Reconciliation testing | Compare populations, balances, quantities and classifications between datasets or systems. |
| Regression testing | Detect unintended changes in results following software, configuration or model changes. |
| Negative testing and fault injection | Introduce controlled defects to test detection, rejection, quarantine, escalation or other required control behaviour. |

These techniques are complementary. No single technique establishes correctness for every input, and mathematical properties must be supported by the relevant specification.

## 5. Control Catalogue

The control catalogue defines verification objectives and procedures across the application’s computational and reporting domains. For each applicable control, the control inventory records the corresponding requirements, ownership, implementation and supporting evidence as these are established.

### 5.1 Input Data Validation

| ID | Control | Verification procedure |
| --- | --- | --- |
| DQ-01 | Schema conformity | Compare actual columns, data types, precision and required fields against the source data contract. |
| DQ-02 | Population completeness | Compare eligible source keys and expected partitions against received records; account for authorised exclusions. |
| DQ-03 | Key integrity | Detect duplicates and missing key components at the defined dataset grain. |
| DQ-04 | Domain validity | Check permissible categorical values, numerical ranges and required missing-value treatment. |
| DQ-05 | Referential integrity | Identify records without valid references to required instruments, accounts, counterparties or lookup tables. |
| DQ-06 | Temporal consistency | Verify reporting dates, effective dates, snapshot alignment and data freshness. |

### 5.2 Data Transformation Verification

| ID | Control | Verification procedure |
| --- | --- | --- |
| TRN-01 | Feature derivation | Independently derive transformed variables and compare them with production values. |
| TRN-02 | Join cardinality | Compare key multiplicity before and after joins; detect unintended record multiplication, dropped records and ambiguous matches. |
| TRN-03 | Filtering and eligibility | Independently derive the eligible population and identify unexpected inclusions or exclusions. |
| TRN-04 | Mapping accuracy | Verify categorical, account and model mappings against approved mapping versions. |
| TRN-05 | Temporal transformations | Test lookback windows, month offsets, reporting cut-offs and date boundary conditions. |
| TRN-06 | Numerical and missing-value consistency | Verify conversions, precision, rounding, null handling and default values at the specified stages. |

### 5.3 Model Implementation Verification

The primary objective is to establish implementation fidelity: given the specified inputs and approved model parameters, does production reproduce the intended inference result?

This is distinct from assessing the model's statistical validity, predictive performance or conceptual soundness.

| ID | Control | Verification procedure |
| --- | --- | --- |
| MDL-01 | Model and parameter fidelity | Reconcile deployed model versions, coefficients, thresholds, intercepts and score mappings with approved artefacts. |
| MDL-02 | Model assignment | Independently verify model selection, segment assignment and fallback rules for eligible instruments. |
| MDL-03 | Decision structure fidelity | Verify branching, condition order, rule precedence and terminal outputs against the approved structure. |
| MDL-04 | Threshold correctness | Test observations immediately below, at and above each split boundary using the applicable input precision. |
| MDL-05 | Missing and exceptional inputs | Test nulls, unrecognised categories, invalid values and unmatched rules against specified behaviour. |
| MDL-06 | Decision-path coverage | Generate cases covering each feasible terminal path; document unreachable or untested paths. |
| MDL-07 | Independent inference | Compare production outputs with independently calculated scores, probabilities or other risk parameters. |
| MDL-08 | Post-model adjustments | Verify prescribed transformations, overrides, calibrations, floors and caps, where applicable. |

### 5.3.1 Native Decision Tree Reconstruction and Model Inference Verification

>**Design Philosophy:**<br>
> Model reconstruction without model training.

When a fitted decision tree, originally represented using native node
structures with C-level pointer-based traversal in [`sklearn/tree/_tree.pyx`](https://github.com/scikit-learn/scikit-learn/blob/main/sklearn/tree/_tree.pyx)'s
Cython implementation, is exported into a flattened configuration table,
its decision rules may be preserved without its native computational
structure. Reconstruct its decision hierarchy and restore its native
tree representation to enable independent inference through **native tree
traversal**, rather than performing repeated row-wise `DataFrame` iterations.
and nested conditional rule evaluations during inference; with worst-case time complexities of $O(nh)$ versus $O(nfm)$,
respectively, where $n$ is the number of observations, $h$ is the
tree depth, $f$ is the number of features evaluated per observation,
and $m$ is the number of candidate operators.

Where the reconstructed hierarchy is compatible with `scikit-learn`'s tree representation, directly instantiate its internal [`sklearn.tree._tree.Tree`](https://github.com/scikit-learn/scikit-learn/blob/main/sklearn/tree/_tree.pyx#L691-L1533) class. This enables native tree traversal without model retraining, reproducing its mathematical mechanisms rather than duplicating the production implementation logic.

#### Reconstruction Architecture

```mermaid
flowchart TD
    A["Flattened CSV Configuration"] --> B["Configuration Deserialisation"]
    B --> C["Decision Hierarchy Reconstruction"]
    C --> D["Structured Node Array"]
    D --> E["sklearn.tree._tree.Tree"]
    E --> F["Native Tree Traversal"]
    F --> G["Reference Inference Outputs"]

    class A slate
    class B,C,D lavender
    class E,F purple
    class G lightPink

    classDef lavender fill:#504861,stroke:#d5c4ef,color:#ede5fa,stroke-width:1px
    classDef lightPink fill:#47343e,stroke:#ffb2da,color:#ffe5f8,stroke-width:1px
    classDef purple fill:#564072,stroke:#c3a5ff,color:#e4d6ff,stroke-width:1px
    classDef slate fill:#242d38,stroke:#94bfff,color:#d2e4fa,stroke-width:1px
```

The reconstruction process comprises:

1. Deserialise the model configuration.
2. Reconstruct the decision hierarchy from the flattened conditions.
3. Resolve feature indices, comparison thresholds, branch relationships, missing-value semantics and terminal values.
4. Validate the structural integrity and semantic equivalence of the reconstructed tree.
5. Construct the internal tree representation and instantiate the `Tree` object.
6. Perform independent inference using `scikit-learn`'s native tree traversal mechanism.

#### Internal Tree Representation

`Scikit-learn` represents a fitted decision tree through indexed node structures and associated prediction values. Its internal tree object exposes the following attributes:

| Attribute | Responsibility |
| --- | --- |
| `children_left` | Left child node index |
| `children_right` | Right child node index |
| `feature` | Feature index associated with each decision node |
| `threshold` | Numerical split threshold |
| `value` | Node prediction values |
| `node_count` | Total number of nodes |
| `max_depth` | Maximum tree depth |
| `n_features` | Number of input features |
| `n_outputs` | Number of model outputs |
| `n_classes` | Number of classes per output |

The indexed node representation encodes the topology and computational structure of the fitted model, enabling selective traversal from the root node to a terminal node.

#### Native Tree Instantiation

The reconstructed hierarchy can be converted into the internal state required by `scikit-learn`'s [`Tree`]((https://github.com/scikit-learn/scikit-learn/blob/main/sklearn/tree/_tree.pyx#L691-L1533)) class.

*Conceptually:*

```python
from sklearn.tree._tree import Tree

tree = Tree(
    n_features,
    n_classes,
    n_outputs,
)

tree.__setstate__(reconstructed_state)
```

The reconstructed state must conform to the internal schema of the installed `scikit-learn` version, including the required structured node array, prediction values and tree metadata.

No call to `fit()` is required when the complete and valid inference state can be reconstructed. The process restores an existing fitted model rather than learning its structure or parameters from training data.

#### Implementation Considerations

As `Tree` is an internal `scikit-learn` class, its version, state representation and numerical conventions must be controlled to ensure compatibility and reproducibility; therefore the minor release (`==X.Y.*`) in `pyproject.toml` must be pinned and the exact resolved patch version in the dependency lockfile retained.

Where the configuration does not preserve sufficient structural information, or its decision semantics cannot be faithfully represented by `scikit-learn`'s internal tree structure, implement and validate the specified decision-table semantics directly.

#### Model Verification

1. Select the corresponding model and configuration versions.
2. Construct test inputs covering decision paths, threshold boundaries, missing values and exceptional conditions.
3. Execute identical inputs through the reference library and production implementation.
4. Compare outputs and record discrepancies.

Representative historical observations may supplement synthetic test inputs where available.
Where thresholds are represented in floating-point form, boundary inputs must respect the specified input precision and rounding conventions. Where variables are discrete, adjacent valid values should be used.

### 5.4 Financial Calculation Verification

| ID | Control | Verification procedure |
| --- | --- | --- |
| FIN-01 | Formula fidelity | Independently implement approved post-model formulas and compare results at the calculation grain. |
| FIN-02 | Units and conventions | Verify currency, sign, scaling, precision, rounding and date conventions. |
| FIN-03 | Conditional adjustments | Verify specified exceptions, adjustments, floors, caps and precedence. |
| FIN-04 | Aggregation integrity | Independently aggregate eligible components and identify offsetting errors or omitted amounts. |

### 5.5 General Ledger Reconciliation

The objective is to reconcile the appropriate financial quantities with authoritative GL records at an agreed reporting grain, without assuming that all operational and accounting datasets must match without adjustments.

| ID | Control | Verification procedure |
| --- | --- | --- |
| GL-01 | Reconciliation population | Independently establish the accounts, legal entities, instruments, reporting periods and currencies subject to reconciliation. |
| GL-02 | Account and dimension mapping | Validate mappings, identify unmapped records and examine ambiguous mappings. |
| GL-03 | Balance reconciliation | Compare independently aggregated in-scope financial amounts to authoritative GL balances. |
| GL-04 | Adjustment integrity | Verify documented reconciliation adjustments, sign conventions, exchange rates and timing differences. |
| GL-05 | Exception management | Identify unexplained differences, assess them against approved criteria and verify the required escalation and resolution process. |

A reconciliation result should retain the source amount, GL amount, authorised adjustments, gross and residual differences, comparison dimensions and supporting evidence.

### 5.6 Instrument Fact Report (IFR)

IFR verification addresses instrument-level reporting data at the grain and population defined by the approved report specification, using its authoritative field definitions.

| ID | Control | Verification procedure |
| --- | --- | --- |
| IFR-01 | Reporting grain | Verify the required composite key; identify unintended duplicates and missing keys. |
| IFR-02 | Population completeness | Compare report instruments with the independently established eligible population. |
| IFR-03 | Attribute integrity | Verify instrument characteristics, classifications and report field mappings. |
| IFR-04 | Model output attribution | Match risk parameters to their originating instrument, effective date, model and configuration. |
| IFR-05 | Referential integrity | Verify relationships to required account, counterparty and portfolio dimensions. |
| IFR-06 | Cross-report consistency | Reconcile relevant instrument-level amounts with aligned summary datasets and downstream aggregates. |

### 5.7 Risk-Weighted Assets (RWA)

Verification must follow the applicable regulatory approach, exposure class, approved calculation rules and effective reporting date. No single calculation formula is assumed to apply to every portfolio.

| ID | Control | Verification procedure |
| --- | --- | --- |
| RWA-01 | Eligibility and classification | Verify applicable exposure classification and calculation approach. |
| RWA-02 | Risk parameter integrity | Reconcile risk weights or applicable model-derived inputs, including PD, LGD and EAD where required. |
| RWA-03 | Regulatory calculation fidelity | Independently calculate RWA using the approved formula and applicable constants, rules and adjustments. |
| RWA-04 | Floors, caps and exceptions | Verify the applicability, calculation and sequencing of prescribed adjustments. |
| RWA-05 | Portfolio aggregation | Compare instrument-level or other specified calculation-grain results and portfolio aggregates. |
| RWA-06 | Reporting reconciliation | Verify the mapping and consistency of RWA results across related outputs at comparable population and reporting grain. |

### 5.8 Comprehensive Capital Analysis and Review (CCAR)

These controls concern the application's in-scope contributions to stress-testing and reporting, not the entire CCAR or capital planning process.

| ID | Control | Verification procedure |
| --- | --- | --- |
| CCAR-01 | Scenario integrity | Verify approved scenario identifiers, assumptions, versions and assignment to relevant computations. |
| CCAR-02 | Projection completeness | Compare expected reporting periods, portfolio populations and scenario combinations with produced outputs. |
| CCAR-03 | Scenario input mapping | Verify effective dates, macroeconomic inputs and scenario-dependent variable mappings where applicable. |
| CCAR-04 | Stress calculation fidelity | Independently replicate in-scope projections or stress-dependent financial calculations. |
| CCAR-05 | Reporting instructions | Map output fields, dimensions and units to the approved applicable reporting specifications. |
| CCAR-06 | Cross-report reconciliation | Reconcile values across compatible reports and document legitimate population, timing or methodology differences. |

### 5.9 Pipeline Execution Integrity

| ID | Control | Verification procedure |
| --- | --- | --- |
| EXE-01 | Dependency integrity | Compare the actual orchestration graph with required processing dependencies and completion conditions. |
| EXE-02 | Partition completeness | Compare expected data partitions with successfully processed partitions, not merely successful task counts. |
| EXE-03 | Retry and idempotency | Verify that a permitted rerun does not introduce unintended duplicates or inconsistent persisted outputs. |
| EXE-04 | Publication integrity | Test whether incomplete or invalid outputs are prevented from being published or clearly identified according to policy. |
| EXE-05 | Failure management | Verify failure propagation, alerts, exception records and required response procedures. |
| EXE-06 | Version consistency | Verify that dependent tasks use compatible sources, configurations, code versions and model artefacts. |
| EXE-07 | Execution traceability | Link run identifiers, task attempts, input and output snapshots, timestamps and processing manifests. |

### 5.10 Data Lineage and Reproducibility

| ID | Control | Verification procedure |
| --- | --- | --- |
| LIN-01 | Source-to-output lineage | Trace reported records and values to originating data, mappings and transformations. |
| LIN-02 | Artefact identity | Capture immutable identifiers, version references or checksums for relevant inputs and logic. |
| LIN-03 | Reproducibility | Re-execute selected computations using equivalent versioned inputs and compare results within approved criteria. |
| LIN-04 | Change traceability | Link changes in computation and control behaviour to approved changes, tests and execution evidence. |

## 6. Computational Verification Framework

The library is designed to separate financial and mathematical computation from data access, comparison, orchestration and evidence generation, enabling reusable and independently testable verification components.

### 6.1 Library Architecture

```mermaid
flowchart TD
    A["Versioned Inputs and Approved Configuration"] --> R["Reference Computational Kernels"]
    A --> Q["Data Integrity Controls"]
    R --> C["Comparison and Reconciliation Engine"]
    P["Production Output Snapshots"] --> C
    Q --> E["Structured Control Results"]
    C --> E
    E --> D["Discrepancy Records"]
    E --> S["Control Summary"]
    E --> T["Execution and Evidence Manifest"]

    class A slate
    class P lavender
    class R purple
    class Q,C magenta
    class E lightPink
    class D amber
    class S,T pink

    classDef amber fill:#715d47,stroke:#fca875,color:#ffdbb9,stroke-width:1px
    classDef lavender fill:#504861,stroke:#d5c4ef,color:#ede5fa,stroke-width:1px
    classDef lightPink fill:#47343e,stroke:#ffb2da,color:#ffe5f8,stroke-width:1px
    classDef magenta fill:#78456e,stroke:#d98ac7,color:#f5c6eb,stroke-width:1px
    classDef pink fill:#6e4963,stroke:#f0a6ca,color:#ffd4eb,stroke-width:1px
    classDef purple fill:#564072,stroke:#c3a5ff,color:#e4d6ff,stroke-width:1px
    classDef slate fill:#242d38,stroke:#94bfff,color:#d2e4fa,stroke-width:1px
```

Conceptual directory structure:

```text
repository_root/
├── library_name/
│   ├── models/           # Model reconstruction, inference and assignment
│   ├── calculations/     # Financial, regulatory capital and stress-testing computations
│   ├── reconciliation/   # Population, balance and cross-dataset reconciliation
│   ├── controls/         # Data quality, integrity and execution verification
│   ├── comparison/       # Record alignment, tolerance evaluation and discrepancy detection
│   ├── evidence/         # Structured verification results, reporting and provenance
│   └── interfaces/       # Integration with external data sources and execution environments
│
├── tests/                # Unit, integration and regression tests of the library itself
├── pyproject.toml
└── uv.lock

```

Computational kernels should be testable without production infrastructure. Columnar tools such as Polars may be suitable for processing Parquet datasets, but the verification method should remain independent of any particular execution platform.

Performance benchmarking may be conducted separately where useful; faster execution is not evidence of a correct financial computation.

### 6.2 Key Alignment and Comparison

1. Confirm the population, grain, comparison keys and units.
2. Check key validity and multiplicity independently on both datasets before joining.
3. Align the inputs and outputs using appropriate key matching; retain unmatched records on both sides.
4. Compare shared records using type-appropriate criteria.
5. Evaluate null mismatches, invalid numerical values and missing records separately from numerical deviations.
6. Produce discrepancy-level results and aggregate statistics without silently discarding failed or untested records.

A control must not pass solely because a comparison produced no rows.

### 6.3 Acceptance Criteria and Tolerances

| Value type | Comparison methodology |
| --- | --- |
| Identifiers, categories and decision labels | Exact equality under approved normalisation rules |
| Counts and reporting populations | Exact comparison and explicit reconciliation of permitted differences |
| Monetary quantities | Approved currency precision, rounding and reconciliation tolerances |
| Continuous model outputs | Approved numerical tolerances, with domain and null checks |
| Dates and reporting periods | Exact or explicitly defined temporal relationships |
| Aggregates | Reconciliation at the specified grain, with gross and net differences retained |

An absolute and relative comparison may be appropriate for numerical outputs where approved:

```text
absolute_error = abs(actual - expected)
allowed_error = absolute_tolerance + relative_tolerance * abs(expected)
```

A matched, valid numerical record passes this example criterion when the absolute error does not exceed the allowed error. The choice of rule, numerical precision and tolerances must be defined per control. This is an illustrative comparison policy, not a universal financial acceptance criterion.

Materiality and numerical tolerance are distinct concepts. A numerically small difference can still reveal a systematic defect, and individually small discrepancies may become material in aggregate.

### 6.4 Execution and Integration Strategy

The verification library defines what is verified and how evidence is produced. Where, when and how the library is executed are implementation decisions to be made according to control objectives, data availability, computational cost and organisational requirements.

| Execution context | Application |
| --- | --- |
| Continuous integration (CI) | Run deterministic unit, boundary, property-based and regression tests against synthetic or approved versioned reference datasets on relevant code, model or configuration changes. |
| Pre-release verification | Perform broader differential testing and independent replication before deploying a new application or model version. |
| Workflow orchestration | Execute selected data-integrity, reconciliation and completeness controls against persisted pipeline inputs, intermediate outputs or final results at approved control points. |
| Scheduled independent verification | Run periodic verification against authorised historical or operational snapshots, independently of the production workflow where appropriate. |
| On-demand execution | Reproduce discrepancies, investigate incidents, perform targeted assessments and support audit evidence requests. |

These execution contexts are complementary options, not mandatory architectural components. A control may be executed in more than one context when the respective objectives differ.

For CI integration, identify which tests are appropriate as automated quality gates, which require broader datasets or longer execution times, and how failures, missing evidence and skipped tests will be reported. CI results establish evidence for the tested artefacts and populations; passing CI does not establish that controls operated correctly on production data or throughout an assessment period.

The execution environment, triggers, frequency, access permissions, resource allocation, evidence retention and any release or publication gating should be determined per control. The same verification logic should be reusable across execution contexts, without requiring a particular CI provider, orchestration platform or deployment environment.

## 7. Assessment of Existing Application Controls

Verification of outputs and assessment of controls should remain separate.

A correct output does not prove that a production control exists. A documented or implemented control does not prove that it ran, detected a defect or triggered the required response.

```mermaid
flowchart TD
    A["Approved Requirement"] --> B["Identify Expected Control"]
    B --> C["Locate Existing Control"]
    C --> D{"Control identified?"}
    D -->|No| G["Document Potential Control Gap"]
    D -->|Yes| E["Assess Control Design"]
    E --> F["Test Control Operation"]
    F --> H["Review Evidence and Exceptions"]
    G --> I["Assessment and Remediation"]
    H --> I

    class A slate
    class B,C lavender
    class D violet
    class E,F magenta
    class G,I amber
    class H pink

    classDef amber fill:#715d47,stroke:#fca875,color:#ffdbb9,stroke-width:1px
    classDef lavender fill:#504861,stroke:#d5c4ef,color:#ede5fa,stroke-width:1px
    classDef magenta fill:#78456e,stroke:#d98ac7,color:#f5c6eb,stroke-width:1px
    classDef pink fill:#6e4963,stroke:#f0a6ca,color:#ffd4eb,stroke-width:1px
    classDef slate fill:#242d38,stroke:#94bfff,color:#d2e4fa,stroke-width:1px
    classDef violet fill:#352e50,stroke:#ad9afb,color:#d9d0ff,stroke-width:1px
```

### 7.1 Control Identification and Design Assessment

For each expected control:

- Identify whether the control is implemented in application code, orchestration, database checks, monitoring, reconciliation reports or an approved manual procedure.
- Identify its owner, execution stage, trigger and frequency.
- Determine the data population and failure conditions it evaluates.
- Determine whether its criteria address the stated risk.
- Verify the required action on failure: alert, reject, quarantine, block publication, escalate or another approved response.
- Determine whether the control produces sufficient retained evidence.

### 7.2 Operating Effectiveness Testing

Review relevant historical execution evidence across the agreed assessment period and select test cases covering both normal and exceptional conditions.

Where authorised, use controlled negative testing in a non-production environment to verify that controls detect and respond to defects as required.

| Injected defect | Expected response to verify |
| --- | --- |
| Duplicate instrument key | The applicable uniqueness control detects the duplicate and applies the specified action. |
| Missing configuration or unsupported operator | The configuration is rejected or managed according to the required exception process. |
| Invalid model input or risk parameter | The applicable domain or missing-value control identifies the invalid input. |
| Missing or incomplete partition | The pipeline detects the completeness failure before final publication where required. |
| Unexplained GL difference | The reconciliation control records the discrepancy and initiates the prescribed response. |
| Missing required scenario or reporting period | The reporting completeness control identifies the omission. |
| Task retry after partial failure | The resulting output satisfies the specified consistency and idempotency requirements. |

Do not inject faults into production or alter live financial outputs without explicit authorisation and approved procedures.

A successful negative test establishes behaviour for the tested case only; it does not establish operating effectiveness over an entire historical period.

## 8. Control Inventory and Traceability

The control inventory is the primary record connecting requirements, existing application controls, independent verification and evidence.

| Field | Description |
| --- | --- |
| Control ID and domain | Stable identifier and control category |
| Requirement reference | Technical specification section, internal policy or applicable reporting instruction |
| Risk and objective | Failure mode addressed and intended outcome |
| Expected control | Required check, frequency, criteria and response |
| Existing implementation | Repository, code location, task, data check or manual procedure |
| Control owner | Accountable owner and escalation route |
| Test methodology | Inspection, replication, reconciliation, historical evidence or controlled test |
| Population and coverage | Assessment period, eligible population, selection method and exclusions |
| Acceptance criteria | Approved tolerance, materiality and required behaviour |
| Design assessment | Adequate, deficient, not assessed or not applicable |
| Operating assessment | Effective for tested scope, ineffective, insufficient evidence, not assessed or not applicable |
| Evidence and findings | Run identifiers, results, discrepancies and supporting artefacts |
| Remediation | Issue reference, owner, target date and retest status |

### Initial Inventory Template

The example entries illustrate the structure; no existing implementation has been confirmed.

| Control ID | Expected control | Requirement reference | Existing implementation | Test evidence | Assessment |
| --- | --- | --- | --- | --- | --- |
| MDL-03 | Decision structure fidelity | TBD | To investigate | Pending | Not assessed |
| MDL-04 | Threshold correctness | TBD | To investigate | Pending | Not assessed |
| IFR-02 | Instrument population completeness | TBD | To investigate | Pending | Not assessed |
| GL-03 | Balance reconciliation | TBD | To investigate | Pending | Not assessed |
| RWA-03 | Regulatory calculation fidelity | TBD | To investigate | Pending | Not assessed |
| CCAR-02 | Projection completeness | TBD | To investigate | Pending | Not assessed |
| EXE-02 | Partition completeness | TBD | To investigate | Pending | Not assessed |

## 9. Evidence and Discrepancy Management

### 9.1 Verification Result

Each execution should generate a structured result containing, at minimum:

- Verification run ID, timestamps and control ID.
- Specification, model, configuration, reference and production code versions.
- Input and output snapshot identifiers and comparison grain.
- Expected, observed, matched, evaluated and excluded populations.
- Number of passed, failed, unmatched and untested records, as applicable.
- Approved acceptance criteria and numerical comparison statistics.
- Execution status, exception details and evidence references.
- Limitations, assumptions and review status.

Record-level details should retain the relevant key, expected and actual value, deviation or mismatch category, applicable tolerance and traceability references.

### 9.2 Result Interpretation

| Result | Interpretation |
| --- | --- |
| PASS | The defined criteria were satisfied for the evaluated population and declared coverage. |
| FAIL | One or more applicable acceptance criteria were not satisfied. |
| ERROR | The verification could not complete reliably due to execution or data-access failure. |
| NOT ASSESSED | Required inputs, criteria or supporting evidence were unavailable, or testing has not occurred. |
| NOT APPLICABLE | The control does not apply to the defined population, with the rationale recorded. |

Verification errors, unavailable evidence and excluded populations must not be converted into passing results.

These run-level statuses are separate from conclusions about control design and operating effectiveness.

### 9.3 Investigation and Remediation

```mermaid
flowchart TD
    A["Detected Discrepancy"] --> B["Confirm Population, Version and Alignment"]
    B --> C["Reproduce and Isolate"]
    C --> D["Establish Root Cause"]
    D --> E["Assess Impact and Materiality"]
    E --> F["Assign and Track Remediation"]
    F --> G["Retest and Review"]
    G --> H["Retain Evidence and Close Finding"]
    G -->|Unresolved| F

    class A,F amber
    class B,C,D lavender
    class E magenta
    class G purple
    class H pink

    classDef amber fill:#715d47,stroke:#fca875,color:#ffdbb9,stroke-width:1px
    classDef lavender fill:#504861,stroke:#d5c4ef,color:#ede5fa,stroke-width:1px
    classDef magenta fill:#78456e,stroke:#d98ac7,color:#f5c6eb,stroke-width:1px
    classDef pink fill:#6e4963,stroke:#f0a6ca,color:#ffd4eb,stroke-width:1px
    classDef purple fill:#564072,stroke:#c3a5ff,color:#e4d6ff,stroke-width:1px
```

Potential root causes include source-data defects, inconsistent input snapshots, transformation errors, model parameter discrepancies, incorrect application logic, reporting mappings, ambiguous requirements and reference implementation defects.

Retain both the original finding and subsequent investigation outcomes. A legitimate, approved reconciliation adjustment should remain distinguishable from an unexplained discrepancy.

### 9.4 Evidence Management

Store evidence in approved environments, subject to organisational access controls, retention requirements and data-classification policies. Minimise exposure of sensitive instrument, customer and financial data.

Where practical, retain immutable version references to authoritative artefacts instead of unnecessary copies of sensitive datasets. Evidence must remain sufficient for an authorised reviewer to reproduce or independently evaluate the relevant conclusion.

## 10. Implementation Roadmap

| Phase | Activities | Deliverable |
| --- | --- | --- |
| 1. Baseline | Confirm scope, review technical specifications and map processing stages, data grains and relevant requirements. | Scope and process/control map |
| 2. Existing control inventory | Locate controls, identify owners and evidence, and document gaps or unknowns without assuming ineffectiveness. | Initial risk and control matrix |
| 3. Verification proof of concept | Independently replicate one decision tree, test feasible paths and boundaries, and compare with production outputs. | Reference implementation and discrepancy report |
| 4. Reusable verification engine | Implement common alignment, comparison, tolerance, reporting and evidence mechanisms. | Verification library with tests |
| 5. Downstream extension | Add prioritised GL, IFR, RWA, CCAR, transformation and execution controls. | Expanded coverage and documented findings |
| 6. Control effectiveness | Review historical evidence and execute authorised negative tests for selected existing controls. | Design and operating assessment |
| 7. Review and integration | Agree remediation, retest findings and select the appropriate execution and integration strategy, including CI integration where suitable. | Reviewed control inventory, evidence process and execution strategy |

Prioritise controls by potential impact, applicability, existing evidence quality and feasibility. Implementation begins with establishing the verification scope and existing control coverage, followed by independent computational verification and incremental expansion across downstream processes.

## 11. Implementation Considerations

Implementation is governed by the following application-specific requirements and configuration decisions:

- Applicable systems, model versions, calculations, reports and assessment periods.
- Authoritative technical specifications, model artefacts, data sources and reporting instructions.
- Dataset grains, keys, currencies and reporting-period conventions.
- Available production output snapshots and authorised test environments.
- Control owners, reviewers and required approval or escalation processes.
- Approved tolerances, materiality thresholds and coverage targets.
- Execution context and integration strategy for each control, including CI, pre-release verification, workflow orchestration, scheduled or on-demand execution where appropriate.
- Execution triggers, frequency, quality gates, failure responses and evidence availability.
- Security, access, evidence retention and organisational independence requirements.

## 12. Reference Frameworks

The following public frameworks provide relevant context. Applicability depends on the regulated entity, jurisdiction, reporting obligation and effective date. Internal policies, approved model documentation and applicable reporting instructions govern the specific control requirements.

- [BCBS 239 / Basel Framework — Risk data aggregation and risk reporting](https://www.bis.org/committees/bcbs/basel-framework/standard/srp/36/inforce/2019-12-15/published/2019-12-15): context for data accuracy, completeness, integrity, governance and independent review.
- [OSFI E-23 — Enterprise-Wide Model Risk Management for Deposit-Taking Institutions (2017)](https://www.osfi-bsif.gc.ca/en/guidance/guidance-library/enterprise-wide-model-risk-management-deposit-taking-institutions-guideline-2017): model risk management context for applicable Canadian institutions.
- [OSFI E-23 — Model Risk Management (2027)](https://www.osfi-bsif.gc.ca/en/guidance/guidance-library/guideline-e-23-model-risk-management-2027): revised guidance effective 1 May 2027.
- [Federal Reserve — FR Y-14 Capital Assessments and Stress Testing Information Collection](https://www.federalreserve.gov/publications/fr-y-14-qas/FR-Y-14A.htm): context for applicable US capital assessment and stress-testing reports.

The methodology provides traceable verification evidence to support control assessment and inform the institution’s established regulatory compliance and review processes.