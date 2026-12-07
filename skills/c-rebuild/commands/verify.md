# Command: verify

## Purpose

Prove compatibility claims with repeatable evidence. Run the original program and the reimplementation on the same inputs, compare the observable fields required by the specification, and record each result. Evidence decides the result; a plausible explanation does not.

This command verifies behavior. It stays read-only toward the specification, the implementation, and the fixtures. Record a needed change and hand it back instead.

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
- Inspect a binary or script before running it. Run state-changing programs in a disposable workspace with identical relative paths for both sides.

### 2. Build the case matrix

- Start from the test cases and sample data in the specification, then add a case for every Confirmed requirement.
- Cover the core path, error paths, boundaries, and stateful sequences. Include empty, oversized, malformed, truncated, and duplicate inputs when the specification lists them.
- Give each case a stable ID and link it to the requirement it checks.
- Record for each case: input, command, working directory, environment, deterministic seed, timeout, reference source, permitted normalization, and output artifacts to capture.
- Write the matrix into `specs/verification.md` before running cases.

### 3. Run both sides

- Run the reference and the reimplementation with the same input, command, environment, seed, and relative paths.
- Capture exact stdout and stderr bytes, exit code, and generated files with names, layout, and bytes. Capture file metadata only when the specification requires it.
- Keep the two runs in separate disposable directories so neither observes the other's state.
- Repeat a case when its output may vary. Record each result and identify the stable fields. Stop repeating once the variation is characterized or the case becomes BLOCKED.
- Record the command, tool versions, and environment with each result. Keep raw captures out of version control unless the user asks; record their paths and regeneration steps.

### 4. Compare and classify

- Compare each required field byte-for-byte. Apply only the normalization recorded in the case matrix.
- Classify each executed case as follows:
  - **PASS**: every required field matches the reference.
  - **EXPECTED DIVERGENCE**: a recorded decision or the safe handling of legacy undefined behavior explains the difference.
  - **FAIL**: a required field does not match and no recorded decision explains it.
- Mark a case **BLOCKED** when it cannot run safely or its reference is unavailable. BLOCKED is an execution status, not a compatibility result.
- For every FAIL, name the requirement, the evidence, and the field that differs. Separate a specification ambiguity from an implementation defect and report both without editing the specification.
- For every EXPECTED DIVERGENCE, link the decision record under `specs/`. Create or update `specs/decisions.md` only after the user confirms the decision.

### 5. Report and hand off

- Fill `specs/verification.md` with a case table: case ID, requirement, reference source, result, evidence path, and notes.
- Add counts for PASS, EXPECTED DIVERGENCE, FAIL, and BLOCKED.
- List behavior that could not be verified and decisions still required.
- State the compatibility conclusion using only the cases that ran. Claim full compatibility only when every in-scope requirement has a PASS or a documented EXPECTED DIVERGENCE.
- Hand FAIL results back for implementation work. Hand specification conflicts back for a decision. Resolve neither inside this workflow.
- End the completion report by naming the command needed for the handback: `implement` for a FAIL, or no further command when every in-scope requirement has a PASS or a documented EXPECTED DIVERGENCE.

## Completion criteria

- Every in-scope requirement has a case, or the report states why the requirement cannot be tested.
- Every case has a reference source, recorded run conditions, and a result.
- Every divergence links to a decision record, and every FAIL names the differing field.
- The report states unverified behavior and limits without overclaiming compatibility.
