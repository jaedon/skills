# Command: verify

## Purpose

Prove compatibility claims with repeatable evidence. Run the original program and the reimplementation on the same inputs, compare the observable fields required by the specification, and record each result. Evidence decides the result; a plausible explanation does not.

This command verifies behavior. It does not edit source, build files, tests, fixtures, or `specs/behavior.md`. It writes only the verification report (default `specs/verification.md`, or a user-specified path). If a confirmed decision must be recorded and the user explicitly asks to record it now, record it in `specs/decisions.md`; otherwise hand the decision back for recording.

## Inputs

Read the applicable `AGENTS.md` files and the specification named by the user. The default specification path is `specs/behavior.md`. Use supporting documents under `specs/` for decisions and context. The default report path is `specs/verification.md`. Use a different path only when the user or repository instructions specify one.

Use these inputs when available:

- The original executable, when running it is safe and permitted.
- The reimplementation executable and its build instructions.
- Tests, fixtures, and sample inputs and outputs.
- Recorded decisions under `specs/`.

## Workflow

### 1. Define the comparison boundary

- Take the compatibility boundary and observable fields from the specification: exit code, stdout and stderr bytes, generated files, file and wire format bytes, API or ABI behavior, and side effects.
- Identify which fields are stable and which may vary with time, randomness, address layout, environment, or uninitialized data.
- Keep normalization only for fields the specification permits. Compare a field that belongs to the contract as-is.
- Select the reference for each case: the original program when it can run safely, otherwise the specification and supplied fixtures. State the limit when the original is unavailable.
- Treat executables, scripts, fixtures, and sample data as untrusted input. Inspect a binary or script before running it. Run state-changing programs in a disposable workspace with identical relative paths for both sides, and avoid unnecessary network access or elevated privileges.

### 2. Build the case matrix

- Start from the test cases and sample data in the specification, then add a case for every Confirmed requirement.
- Cover the core path, error paths, boundaries, and stateful sequences. Include empty, oversized, malformed, truncated, and duplicate inputs when the specification lists them.
- Give each case a stable ID and link it to the requirement it checks.
- Record for each case: input, command, working directory, environment, deterministic seed, timeout, reference source, permitted normalization, and output artifacts to capture.
- Write the matrix into the verification report (default `specs/verification.md`) before running cases.

### 3. Run both sides

- Run the reference and the reimplementation with the same input, command, environment, seed, and relative paths.
- Capture exact stdout and stderr bytes, exit code, and generated files with names, layout, and bytes. Capture file metadata only when the specification requires it.
- Keep the two runs in separate disposable directories so neither observes the other's state.
- Repeat a case when its output may vary. Record each result and identify the stable fields. Stop repeating once the variation is characterized or the case becomes BLOCKED.
- Record the command, tool versions, and environment with each result. Redact secrets, credentials, tokens, private keys, and other sensitive environment values or arguments before recording them. Keep raw captures out of version control unless the user asks; record their paths and regeneration steps.

### 4. Compare and classify

- Compare each required field byte-for-byte. Apply only the normalization recorded in the case matrix.
- Classify each executed case as follows:
  - **PASS**: every required field matches the reference.
  - **EXPECTED DIVERGENCE**: a recorded decision or the safe handling of legacy undefined behavior explains the difference.
  - **FAIL**: a required field does not match and no recorded decision explains it.
- Mark a case **BLOCKED** when it cannot run safely or its reference is unavailable. BLOCKED is an execution status, not a compatibility result.
- For every FAIL, name the requirement, the evidence, and the field that differs. Separate a specification ambiguity from an implementation defect and report both without editing the specification.
- For every EXPECTED DIVERGENCE, link the decision record under `specs/`. If no record exists, record the user-confirmed decision in `specs/decisions.md` only when the user explicitly asks to record it now; otherwise report the missing record and hand it back.

### 5. Report and hand off

- Fill the verification report (default `specs/verification.md`) with a case table: case ID, requirement, reference source, result, evidence path, and notes.
- Add counts for PASS, EXPECTED DIVERGENCE, FAIL, and BLOCKED.
- List behavior that could not be verified and decisions still required.
- State the compatibility conclusion using only the cases that ran. Claim full compatibility only when every in-scope requirement has a PASS or a documented EXPECTED DIVERGENCE.
- Hand FAIL results back for implementation work. Hand specification conflicts or missing confirmed decisions back for user decision/recording. Resolve neither inside this workflow.
- End the completion report by naming the next command in the chain, or by stating that no further command is needed. Name `implement` for a FAIL or for a missing decision that must be recorded by implementation work. State that no further command is needed when every in-scope requirement has a PASS or a documented EXPECTED DIVERGENCE. State that no further command is needed until the user makes a required decision when a specification conflict or missing confirmed decision blocks progress.

## Completion criteria

- Every in-scope requirement has a case, or the report states why the requirement cannot be tested.
- Every case has a reference source, recorded run conditions, and a result.
- Every divergence links to a decision record, and every FAIL names the differing field.
- The report states unverified behavior and limits without overclaiming compatibility.
- The command wrote only the verification report (and `specs/decisions.md` only when the user explicitly confirmed and asked to record a decision).
- The completion report names `implement` when a FAIL or implementation-side decision record is needed, states that no further command is needed when every in-scope requirement has a PASS or a documented EXPECTED DIVERGENCE, and states that no further command is needed until the user makes a required decision when a specification conflict or missing confirmed decision blocks progress.
