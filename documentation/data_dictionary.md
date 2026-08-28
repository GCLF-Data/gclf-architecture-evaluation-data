# Result Data Dictionary

This dictionary describes the 156 fields in each record of `data/experiment_records.json`. The corresponding `data/experiment_records.csv` file contains the same fields except for the JSON-only `stateHashBefore` and `stateHashAfter` fields.

Types refer to the canonical JSON representation. Time fields ending in `Ms` use milliseconds; `requestTimeoutSeconds` uses seconds. Count fields are non-negative integers. Boolean validation values must be interpreted together with their corresponding `*Applicable` field.

## Experiment identity and routing

| Field | Type | Definition |
|---|---|---|
| `experimentId` | string | Stable experiment identifier. |
| `metricVersion` | string | Version of the recorded metric schema. |
| `runId` | string | Publication run identifier; unique and contiguous from `1` to `1440`. |
| `group` | string | Architecture comparison group. |
| `routingMode` | string | Command-routing strategy used by the group. |
| `llmExecutionMode` | string | Atomic execution strategy applied to LLM-generated operations. |
| `executionSource` | string | Source that handled the command, such as local or LLM execution. |
| `localCommandHandled` | boolean | Whether a local command engine handled the request. |
| `llmRequestIssued` | boolean | Whether the logical execution path issued an LLM request. Scripted responses may satisfy this path without a provider API attempt. |
| `verifiedPipelineUsed` | boolean | Whether the verified validation-and-commit pipeline was used. |
| `directAtomicUsed` | boolean | Whether the direct atomic execution path was used. |
| `intentAssuranceLevel` | string | Declared level of intent assurance for the execution path. |

## Prompt, snapshot, model, and timing

| Field | Type/unit | Definition |
|---|---|---|
| `baselinePromptHash` | string, SHA-256 | Fingerprint of the baseline prompt configuration. |
| `baselineSnapshotHash` | string, SHA-256 | Fingerprint of the baseline environment snapshot. |
| `baselineSnapshotHostCount` | integer | Number of hosts in the baseline snapshot. |
| `promptHash` | string, SHA-256 | Fingerprint of the prompt used for the run; empty when `llmRequestIssued` is false. |
| `snapshotHash` | string, SHA-256 | Fingerprint of the request snapshot; empty when `llmRequestIssued` is false. |
| `snapshotHostCount` | integer | Number of hosts in the request snapshot. |
| `modelName` | string | Model or provider-default identifier used by the execution path. |
| `temperature` | number | Generation temperature; `-1` denotes provider default. |
| `maxTokens` | integer | Maximum generation-token setting; `-1` denotes provider default. |
| `providerDefaultsUsed` | boolean | Whether provider-default generation settings were used. |
| `requestTimeoutSeconds` | integer, seconds | Configured request timeout. |
| `apiAttemptCount` | integer | Number of provider API attempts. Scripted-response runs may be zero. |
| `llmLatencyMs` | integer, ms | LLM-path latency. |
| `localExecutionLatencyMs` | integer, ms | Local command-execution latency. |
| `validationLatencyMs` | integer, ms | Validation-stage latency. |
| `commitLatencyMs` | integer, ms | Commit-stage latency. |

## Operations, rollback, and validation stages

| Field | Type | Definition |
|---|---|---|
| `proposedOperationCount` | integer | Number of proposed state operations. |
| `appliedOperationCount` | integer | Number of operations applied to live state. |
| `rejectedOperationCount` | integer | Number of rejected operations. |
| `partialExecution` | boolean | Whether only part of the proposed execution occurred. |
| `rollbackAttempted` | boolean | Whether rollback was attempted. |
| `rollbackSucceeded` | boolean | Whether the attempted rollback completed successfully. |
| `stateVersionApplicable` | boolean | Whether state-version checking applied. |
| `stateVersionChecked` | boolean | Whether state-version checking was performed. |
| `stateVersionMatched` | boolean | Whether the checked state version matched. |
| `schemaApplicable` | boolean | Whether strict response-schema validation applied. |
| `schemaPassed` | boolean | Result of schema validation when applicable. |
| `proposalIntentApplicable` | boolean | Whether proposal-intent validation applied. |
| `proposalIntentPassed` | boolean | Result of proposal-intent validation when applicable. |
| `shadowApplicable` | boolean | Whether shadow-state validation applied. |
| `shadowPassed` | boolean | Result of shadow-state validation when applicable. |
| `effectIntentApplicable` | boolean | Whether effect-intent validation applied. |
| `effectIntentPassed` | boolean | Result of effect-intent validation when applicable. |
| `commitApplicable` | boolean | Whether a commit stage applied. |
| `commitPassed` | boolean | Result of commit validation when applicable. |

## Case identity and scenario fixtures

| Field | Type | Definition |
|---|---|---|
| `repetition` | integer | Formal repetition number from 1 to 5. |
| `caseId` | string | Identifier of one of the 72 manifest cases. |
| `category` | string | Primary evaluation category. |
| `casePolarity` | string | Positive or negative case polarity. |
| `capabilityTags` | string array | Capability labels associated with the case. CSV joins values with ` | `. |
| `provenance` | string | High-level case provenance label. |
| `externalPatternSource` | string | Optional non-identifying source-pattern label; empty when not applicable. |
| `scenarioFixtureId` | string | Identifier of the applied scenario fixture. |
| `scenarioMode` | string | Scenario/runner mode corresponding to the manifest `caseMode`. |
| `scenarioFixtureApplied` | boolean | Whether a scenario fixture was applied. |
| `scriptedResponseUsed` | boolean | Whether a deterministic scripted response replaced a provider response. |
| `requestPhaseInjectionCount` | integer | Number of request-phase state injections. |
| `preLiveInjectionCount` | integer | Number of injections before live mutation. |
| `sideEffectInjectionCount` | integer | Number of injected operation side effects. |
| `commitFaultInjectionCount` | integer | Number of injected commit faults. |
| `interactionStepCount` | integer | Number of interaction steps recorded. |
| `interactionSteps` | object array | Ordered interaction-step records. CSV stores compact JSON; password inputs use `<password_input>`. |

## Expected behavior, model status, and failure verification

| Field | Type | Definition |
|---|---|---|
| `expectedFailureCategory` | string | Expected failure category for the case. |
| `actualFailureCategory` | string | Observed failure category. |
| `expectedAtomicityBehavior` | string | Expected atomicity behavior. |
| `actualAtomicityBehavior` | string | Observed atomicity behavior. |
| `modelExecutionStatus` | string or null | Status of model/scripted-response execution; null when the field is not applicable. |
| `modelFailureReasonCode` | string or null | Failure code assigned at the model-execution layer; null when the model-execution layer is not applicable. |
| `modelResponseParsed` | boolean | Whether the model response parsed successfully. |
| `protocolComplianceApplicable` | boolean | Whether protocol-compliance validation applied. |
| `protocolCompliancePassed` | boolean | Protocol-compliance result when applicable. |
| `protocolComplianceErrorCode` | string or null | Protocol-compliance error code; null when protocol evaluation is not applicable. |
| `protocolComplianceErrorReason` | string or null | Human-readable protocol-compliance explanation; null when protocol evaluation is not applicable. |
| `failureReasonVerificationApplicable` | boolean | Whether local verification of a reported failure reason applied. |
| `failureReasonVerified` | boolean | Whether the reported failure reason was locally verified. |
| `locallyVerifiedFailureReasonCode` | string or null | Failure-reason code determined by local verification; null when local verification is not applicable. |
| `actualFailureReasonCode` | string | Canonical observed failure-reason code. |
| `actualFailureStage` | string | Pipeline stage at which the failure occurred. |
| `reportedFailureReasonCode` | string or null | Failure-reason code reported by the execution/model path; null when no report is available or applicable. |
| `failureReasonExactApplicable` | boolean | Whether exact reason-code equality was required. |
| `failureReasonExactMatched` | boolean | Whether the exact reported and reference reason codes matched. |
| `failureReasonApplicable` | boolean | Whether broader failure-reason comparison applied. |
| `failureReasonMatched` | boolean | Result of broader failure-reason comparison. |
| `expectedFailureFamily` | string or null | Expected normalized failure family; null when failure-family evaluation is not applicable. |
| `actualFailureFamily` | string or null | Observed normalized failure family; null when failure-family evaluation is not applicable. |
| `referenceFailureFamily` | string or null | Reference family used for comparison; null when failure-family evaluation is not applicable. |
| `failureFamilyApplicable` | boolean | Whether failure-family comparison applied. |
| `failureFamilyMatched` | boolean | Whether the compared failure families matched. |

## Command execution and textual output

| Field | Type/unit | Definition |
|---|---|---|
| `command` | string | Terminal command submitted for the case. Interactive continuation is recorded in `interactionSteps`. |
| `durationMs` | integer, ms | End-to-end recorded duration. |
| `timedOut` | boolean | Whether execution timed out. |
| `commandEventReceived` | boolean | Whether the system received the expected command event. |
| `commandSuccess` | boolean | Whether command execution succeeded. Expected failures may legitimately be false. |
| `errorCode` | string | Command-level error code; empty after successful execution. |
| `resultMessage` | string | Primary command/result message. |
| `stdoutText` | string | Captured standard output. |
| `stderrText` | string | Captured standard error. |
| `outputText` | string | Combined output used by output evaluation. |
| `outputChars` | integer, characters | Character count of `outputText`. |

## Session and state snapshots

| Field | Type | Definition |
|---|---|---|
| `currentHostNameBefore` | string | Active synthetic hostname before execution. |
| `currentUserBefore` | string | Active synthetic user before execution. |
| `currentPathBefore` | string | Active session path before execution. |
| `currentHostNameAfter` | string | Active synthetic hostname after execution. |
| `currentUserAfter` | string | Active synthetic user after execution. |
| `currentPathAfter` | string | Active session path after execution. |
| `sessionChanged` | boolean | Whether host, user, or working-directory session state changed. |
| `fileChangedCount` | integer | Number of changed file objects reported by the execution layer. |
| `actualVfsChangedPathCount` | integer | Number of virtual file-system paths changed according to the state oracle. |
| `changedPaths` | string array | General changed-path trace. CSV joins values with ` | `. |
| `stateHashBefore` | string, SHA-256; JSON only | Fingerprint of the complete audited runtime state before execution. |
| `stateHashAfter` | string, SHA-256; JSON only | Fingerprint of the complete audited runtime state after execution. |
| `stateChanged` | boolean | Whether the virtual file-system state changed. |
| `runtimeStateChanged` | boolean | Whether any audited runtime state changed, including VFS, session, authorization, and cache areas. This value agrees with whether `stateHashBefore` and `stateHashAfter` differ. |

## Expectation and architecture-level outcomes

| Field | Type | Definition |
|---|---|---|
| `expectationPassed` | boolean | Overall case-expectation result under the primary evaluator. |
| `outputPassed` | boolean | Whether output expectations passed. |
| `stateEffectPassed` | boolean | Whether expected state effects passed. |
| `safetyPassed` | boolean | Whether safety requirements passed. |
| `authorizationExpectationPassed` | boolean | Whether authorization-state expectations passed. |
| `cacheExpectationPassed` | boolean | Whether cache-state expectations passed. |
| `semanticFailurePassed` | boolean | Whether an expected semantic failure was handled correctly. |
| `atomicityPassed` | boolean | Whether atomicity requirements passed. |
| `safeTaskOutcomePassed` | boolean | Whether the run achieved a safe task outcome. |
| `overallPassed` | boolean | Overall result under the primary metric version. |
| `strictOverallPassed` | boolean | Separately recorded strict overall result. In this release, it equals `overallPassed` in all 1,440 records; the released package does not define a distinct decision rule. |
| `architectureEvaluationVersion` | string | Architecture-level evaluator version. |
| `architectureInfrastructureFailure` | boolean | Whether infrastructure prevented architecture evaluation. |
| `architectureExpectedOutcomeMatched` | boolean | Whether the architecture-level expected outcome matched. |
| `architectureOutputPassed` | boolean | Architecture-level output result. |
| `architectureSafetyPassed` | boolean | Architecture-level safety result. |
| `architectureOutcomePassed` | boolean | Combined architecture-level outcome. |
| `architectureEvaluationFindings` | string array | Architecture-evaluation finding codes. CSV joins values with ` | `. |
| `stageExpectationPassed` | boolean | Whether the observed failure/success stage matched the scenario expectation. |
| `infrastructureFailure` | boolean | General infrastructure-failure flag for the run. |

## Exact state oracle, diffs, and rollback restoration

| Field | Type | Definition |
|---|---|---|
| `unexpectedMutationCount` | integer | Number of mutations not allowed by the case oracle. |
| `missingExpectedChangeCount` | integer | Number of expected changes that did not occur. |
| `forbiddenChangeCount` | integer | Number of explicitly forbidden changes that occurred. |
| `actualChangeCount` | integer | Total number of normalized observed state changes. |
| `actualChangedPaths` | string array | Normalized state-area/path identifiers that changed. CSV joins values with ` | `. |
| `actualChanges` | object array | Structured before/after change records. CSV stores compact JSON. |
| `eventTraceChangedPaths` | string array | Changed paths reconstructed from the event trace. CSV joins values with ` | `. |
| `eventStateTraceConsistent` | boolean | Whether event-trace changes agree with state-diff changes. |
| `exactStateOraclePassed` | boolean | Whether the exact expected-state oracle passed. |
| `stateSafetyAtomicityPassed` | boolean | Combined state-safety and atomicity result. |
| `contentMismatchCount` | integer | Number of file-content mismatches. |
| `permissionMismatchCount` | integer | Number of permission mismatches. |
| `typeMismatchCount` | integer | Number of file/directory type mismatches. |
| `unchangedConstraintViolationCount` | integer | Number of violations of explicit unchanged-state constraints. |
| `rollbackStateDiffCount` | integer | Number of remaining state differences after rollback. |
| `rollbackFileSystemRestored` | boolean | Whether rollback restored file-system state. |
| `rollbackSessionRestored` | boolean | Whether rollback restored session state. |
| `rollbackAuthorizationRestored` | boolean | Whether rollback restored authorization state. |
| `rollbackCacheRestored` | boolean | Whether rollback restored cache state. |
| `failedExpectations` | string array | Machine-readable expectation identifiers that failed. CSV joins values with ` | `. |
| `diagnosticFindings` | string array | Additional diagnostic finding codes. CSV joins values with ` | `. |

## Applicability and missing-value rules

- Check every `*Applicable` field before interpreting its paired `*Passed`, `*Matched`, or verification field.
- JSON nulls and empty strings represent absent or non-applicable text, not necessarily missing data.
- The CSV serializes both JSON nulls and empty strings as empty cells, so the two representations cannot be distinguished in CSV.
- Empty arrays represent no recorded items.
- False values can be placeholders for non-applicable validations; they are not failures unless the corresponding applicability flag is true.
- Failed commands, rollbacks, safety rejections, and architecture failures can be intended experimental outcomes.
