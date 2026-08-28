# Terminal Architecture Formal 72-Case Dataset and Five-Round Results

## Summary

This public data package contains a 72-case synthetic terminal-command dataset and the corresponding formal results from four architecture groups over five repetitions. The result set contains 1,440 records (`72 cases × 4 groups × 5 repetitions`).

The environment is fully synthetic. Hostnames, users, private IP addresses, virtual file-system paths, file contents, authorization identifiers, and test scenarios do not identify real people or production systems. No real-world credentials are included.

## Files

- `data/frozen_cases.json`: frozen publication dataset containing the 72 case definitions, synthetic host/account descriptions, case-scoped virtual file-system fixtures, case modes, expected behavior, and the declared reproduction boundary.
- `data/experiment_records.json`: canonical and complete record-level result representation with 1,440 records and all 156 record fields.
- `data/experiment_records.csv`: analysis-oriented representation with the same 1,440 records and 154 fields. It omits only `stateHashBefore` and `stateHashAfter`.
- `documentation/data_dictionary.md`: definitions, types, units, applicability rules, and serialization notes for the result fields.

## Repository structure

```text
.
|-- README.md
|-- data/
|   |-- frozen_cases.json
|   |-- experiment_records.json
|   `-- experiment_records.csv
`-- documentation/
    `-- data_dictionary.md
```

The package contains the frozen case manifest and record-level experimental results. No separately derived aggregate result tables are included in this release. A `results/` directory should be added only if derived aggregate tables are later generated and documented.

## Dataset identifiers and versions

- Dataset identifier: `terminal_architecture_formal_72_v1`
- Experiment identifier: `terminal_architecture_formal_72`
- Metric version: `v3`
- Architecture evaluation version: `architecture-v1`
- Resource type: synthetic benchmark dataset and derived experimental results

## Experimental design

The experiment used a 2 × 2 factorial design with command-routing mode and LLM operation-execution mode as the two factors.

| Group | Command-routing mode | LLM operation-execution mode | Dataset value |
|---|---|---|---|
| G1 | Uniform LLM routing (`UniformLlm`) | Direct execution of proposed atomic operations (`DirectAtomic`) | `G1_UniformLlmDirectAtomic` |
| G2 | Uniform LLM routing (`UniformLlm`) | Verified transactional execution (`VerifiedAtomic`) | `G2_UniformLlmVerifiedAtomic` |
| G3 | local–LLM dual-engine routing (`DualEngine`) | Direct execution of proposed atomic operations (`DirectAtomic`) | `G3_DualEngineDirectAtomic` |
| G4 | local–LLM dual-engine routing (`DualEngine`) | Verified transactional execution (`VerifiedAtomic`) | `G4_DualEngineVerifiedAtomic` |

Each of the 72 frozen cases was evaluated in all four architecture groups over five repetitions, yielding 1,440 `case × repetition × architecture-group` records.

## Case-set composition

The dataset uses machine-readable category codes, whereas the associated manuscript uses publication-facing category labels. Their correspondence is:

| Manuscript category | Dataset category code | Number of cases |
|---|---|---:|
| Output-observation correctness | `output_observation_correctness` | 10 |
| Single-state-change correctness | `single_state_mutation_correctness` | 8 |
| Multi-step state-change correctness | `multi_step_state_mutation_correctness` | 8 |
| Failure handling with no state modification | `failure_handling_no_mutation` | 20 |
| Partial execution and atomicity | `partial_execution_atomicity` | 14 |
| State, session, and authorization consistency | `state_consistency_session_authorization` | 12 |
| **Total** |  | **72** |

## Record order and identifiers

Records are ordered by repetition, then group, then the 72-case order in the manifest:

1. repetition 1: G1, G2, G3, G4;
2. repetition 2: G1, G2, G3, G4;
3. repetition 3: G1, G2, G3, G4;
4. repetition 4: G1, G2, G3, G4;
5. repetition 5: G1, G2, G3, G4.

`runId` is a publication identifier and is unique and contiguous from `1` to `1440`. Each `caseId × group × repetition` combination occurs exactly once.

## Relationship to the manuscript

The released record-level fields map to the principal Experiment 2 measures reported in the associated manuscript as follows:

| Manuscript measure | Dataset field / calculation |
|---|---|
| Main architecture outcome | `architectureOutcomePassed` |
| State effect | `stateEffectPassed` |
| Architecture safety | `architectureSafetyPassed` |
| Atomicity | `atomicityPassed` |
| LLM processing path | `llmRequestIssued` |
| Number of actual external API attempts | sum of `apiAttemptCount` |
| End-to-end response time | `durationMs` |

The manuscript's **main architecture outcome** is represented by `architectureOutcomePassed`. The separate field `overallPassed` belongs to the recorded metric-v3 evaluation and must not be interpreted as the manuscript's main architecture outcome.

For reference, summing `architectureOutcomePassed` across the 360 records in each group yields:

| Group | Main architecture outcome |
|---|---:|
| G1 | 239/360 |
| G2 | 346/360 |
| G3 | 243/360 |
| G4 | 355/360 |

These values correspond to the group-level main architecture outcome reported in the manuscript.

## Canonical representation and CSV serialization

The JSON result file is canonical. The CSV file is a convenience representation for statistical tools and contains the same 154 common fields. JSON nulls and empty strings are both represented as empty CSV cells and therefore cannot be distinguished in the CSV.

- Boolean values are serialized as `True` or `False` in CSV.
- In JSON, nulls and empty strings both indicate an unavailable or non-applicable textual value unless a field-specific rule says otherwise.
- `temperature = -1` and `maxTokens = -1` indicate that no explicit generation override was recorded. These settings are not applicable to local-execution rows.
- Simple string arrays are joined with ` | ` in CSV.
- `actualChanges` and `interactionSteps` are JSON arrays serialized as compact JSON strings in CSV.
- `promptHash` and `snapshotHash` are empty when `llmRequestIssued` is false. A scripted response can still have non-empty hashes when it exercises the logical LLM-request path without a provider API attempt.
- The CSV contains quoted fields with embedded line breaks. Use an RFC 4180-compatible parser.
- Some state-path values begin with `@` and some shell messages begin with `-`. When opening the CSV in spreadsheet software, import all columns as text to prevent formula-like interpretation. Do not alter these raw values.

## Synthetic credentials and sensitive information

- Account metadata for enabled password-login accounts uses the literal placeholder `<test_password>`.
- Interactive result steps use `<password_input>` and do not contain entered password values.
- The synthetic virtual file-system fixtures include artificial credential-like strings used only within the test environment, including reversible test strings in synthetic `/etc/shadow` fixture content. These values do not correspond to real accounts, people, institutions, or production systems.
- `TerminalExperiment.net`, `server.local`, `zero`, `analyst`, `root`, `10.0.0.10`, and `10.0.0.20` are synthetic environment identifiers.
- Authorization and cache identifiers are synthetic runtime-state identifiers, not reusable access credentials.
- Hash fields are one-way integrity fingerprints and do not contain the underlying prompt, file, or state content.
- Experiment start, end, and export timestamps are not included.
- The numeric suffix in `doubao-seed-1-8-251228` is part of the model identifier and is retained for reproducibility; it is not an experiment timestamp.

## Reproduction scope

The manifest is a publication data manifest, not an executable Unity resource. It describes synthetic host additions, virtual file-system nodes, absent-path constraints, case modes, and expected behavior.

Base simulator resources, executable Unity assets, runner extensions, scripted-response providers, and fault/injection hooks are outside this data-only release. Cases that require those mechanisms are identified by `caseMode` and `notes`; the result files contain their observed executions.

Accordingly, this repository should not be described as a complete executable reproduction environment unless the corresponding code and runtime assets are deposited separately.

## Quality-control checks completed

- Both JSON files parse successfully.
- The CSV contains 1,440 data rows and 154 columns, with a consistent width for every record.
- The result JSON contains 1,440 records and a uniform 156-field schema.
- The CSV and JSON have no differences across their 154 common fields.
- All 72 case identifiers are unique and occur in both the manifest and results.
- Manifest commands match the result commands for all 72 cases.
- The manifest's declared `modeCounts` match the actual case-mode counts.
- All `existingNodes` references resolve to a global or case-scoped fixture node.
- `runId` values are unique and contiguous from `1` to `1440`.
- There are no duplicate or missing `caseId × group × repetition` combinations.
- The six case-category counts are 10, 8, 8, 20, 14, and 12, totaling 72 cases.
- Readable experiment dates, UTC timestamp fields, and identifying external source-document references are absent.
- No real-world credentials are included; credential-like fixture values are synthetic test data.

## Missing values and interpretation

Applicability flags must be checked before interpreting a corresponding validation result. For example, interpret `schemaPassed` only when `schemaApplicable` is true. A false value in a non-applicable check is not automatically a failure.

Failed commands and false outcome fields are experimental observations and must not be treated as corrupt rows. Use the expectation, safety, atomicity, architecture-evaluation, and diagnostic fields together.

## Review-stage anonymization

This repository is prepared for double-blind peer review. Author names, affiliations, email addresses, ORCID identifiers, and other author-identifying metadata are therefore not included in this review-stage release. Publication-specific citation metadata may be added after the review process.

## License

The research data and accompanying documentation in this repository are licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0).

For this anonymized review-stage release, attribution may be given to "The Authors" together with a link to this repository.

## Integrity checksums

SHA-256 checksums for the three data files:

| File | Bytes | SHA-256 |
|---|---:|---|
| `data/frozen_cases.json` | 87,232 | `735E51939A3DC178EDEC5C5CF6435EA816B94CC8903ECEE3155595D28CBB9676` |
| `data/experiment_records.json` | 16,398,580 | `36AB937E44E4A215D54D2F09E0C29589441119D8E053DFEEE215C2780DBD1B79` |
| `data/experiment_records.csv` | 3,029,478 | `51834F64B706EE3DD76F75F998F12337B30865F71610B1DCD408A4230F2B3BC7` |

Recalculate the corresponding checksum if any of the three data files is modified.
