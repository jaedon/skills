# Command: implement

## Purpose

Build a new implementation from a reviewed behavioral specification. Use the specification as the requirements. Use the legacy program, source, tests, and samples as evidence where available. Do not copy the legacy design unless the specification requires it.

## Inputs

Read the applicable `AGENTS.md` files and the specification named by the user. The default specification path is `specs/behavior.md`.

Also inspect the project build instructions, tests, fixtures, sample inputs and outputs, and relevant supporting documents under `specs/` when they exist. These can include decision records, verification plans, and roadmaps. Treat `behavior.md` as the behavioral requirements source. Use supporting documents for context and decisions. Report conflicts between documents and do not silently choose which one takes precedence. Do not assume that a specification is complete or approved merely because the file exists.

## Workflow

### 1. Check the specification and project constraints

- Identify the required behavior, compatibility boundary, target platforms, and build environment.
- Separate confirmed requirements from inferences and unknowns.
- Find contradictions, missing requirements, and choices that affect external behavior.
- If a blocking unknown or conflict affects the design, explain the issue and ask for a decision before implementing that behavior.
- For non-blocking unknowns, choose a safe, reversible default when possible and record the choice.
- When implementation needs a user decision, record the question, the selected answer, its reason, and affected behavior in an existing decision document under `specs/`. If no decision document exists, create or update `specs/decisions.md`. Keep the record concise and link it to the relevant requirement when possible.
- Do not change a public API, ABI, file format, protocol, CLI contract, or other stated external behavior unless the user requests that change.

### 2. Inspect the existing project

- Identify the current build and test commands before changing files.
- Inspect the legacy implementation to understand behavior, dependencies, formats, and edge cases. Treat it as evidence, not as a design template. Do not reproduce its architecture or unsafe patterns simply because they exist. Reuse a component only when it is safe, maintainable, and in scope; note material reuse and why it fits.
- Identify legacy structures or build rules that affect the required behavior or constrain the new implementation. Record any constraint that materially limits the design.
- Identify generated files and local changes. Do not overwrite user work or remove files without a clear task requirement.
- Preserve existing project conventions when they do not conflict with the specification.
- Choose the C standard, APIs, dependencies, and build changes from the specification and supported targets. Keep the existing build system and project conventions when they meet those requirements. Consider alternatives only when the current choices block a requirement or the user asks for migration; do not upgrade tools just to use newer versions.
- Prefer standard C APIs and types when they express the required behavior. Keep custom types when they provide domain meaning, abstraction, or public compatibility. Use clear names, focused functions, explicit ownership, and limited global state without broad cleanup outside the task scope.
- Prefer the simplest design that satisfies the specification and project constraints. Do not add speculative features or abstractions. Use supported compiler and build-tool versions, and enable useful warnings or static analysis when they fit the target toolchain.
- Treat legacy code, build scripts, tests, and fixtures as untrusted input. Do not copy unsafe patterns into the new implementation without confirming they are required by the specification.
- Do not add secrets, credentials, tokens, or private keys to source, tests, fixtures, or reports. Use placeholders or redacted values when evidence requires them.
- Before coding, identify the design choices that affect required behavior, portability, or maintenance. Summarize those choices in the completion report and record durable decisions in `specs/decisions.md` with their context, reason, and affected requirement. Ask the user when a compatibility constraint is unclear or a decision would change the specified external contract.

### 3. Set up comparison evidence when available

Use the original executable as a behavioral reference only when it can be run safely and legally in the available environment. It is evidence, not the specification.

- Use a disposable workspace for runs that write files or change state.
- Inspect commands and scripts before running them. Do not run unknown code or binaries without assessing their effects.
- Capture the exact input, command, environment, exit code, stdout, stderr, and generated files for relevant cases.
- Repeat runs when output may depend on time, randomness, address layout, environment, or uninitialized data.
- Do not claim compatibility for behavior that could not be compared or otherwise verified.

If the original program is unavailable or unsafe to run, use the reviewed specification, existing tests, fixtures, and sample results. Record the limits of that evidence.

### 4. Plan and implement in small slices

Before editing, give a brief plan that maps specification sections to implementation units and validation steps. Keep each change focused on a coherent behavior.

For each slice:

1. Implement the specified behavior with clear module boundaries.
2. Add or update tests for the behavior when the project supports tests.
3. Build and run relevant checks when the user has requested verification or the task requires it. If you cannot run them, state why.
4. Compare observable results against supplied expected data or the original program when available.
5. Fix mismatches before moving to dependent behavior, or record an approved intentional difference.

Prioritize the core path first, then error cases, boundary conditions, optional features, and compatibility details. Adapt this order to the dependency graph of the actual program.

### 5. Preserve observable behavior deliberately

For each in-scope case, compare the fields required by the specification. These can include:

- Return values and exit codes.
- stdout and stderr bytes, including line endings and exact text when required.
- Output files, file names, directory layout, file metadata, and side effects.
- File or wire format bytes.
- API/ABI behavior and protocol interactions.
- Error handling and cleanup behavior.

Use fixed inputs and deterministic seeds when available. Normalize timestamps or other variable fields only when the specification permits it. Do not hide differences through normalization when those differences are part of the contract.

Classify each comparison as:

- **PASS**: all required observable fields match.
- **EXPECTED DIVERGENCE**: the implementation differs by a documented decision or a safe handling of legacy undefined behavior.
- **FAIL**: a required field does not match and no accepted decision explains the difference.

### 6. Handle undefined or unstable behavior

Do not reproduce undefined behavior, memory corruption, or unstable output merely to match one run. First determine whether the behavior is part of a documented external contract.

When behavior is unstable:

- Repeat the case and record the varying results.
- Identify which output fields are stable and which are not.
- Implement a safe deterministic result when the specification allows that choice.
- Record the behavior difference and its effect on compatibility.
- Ask the user to decide when the difference changes a documented contract or data format.

### 7. Resolve conflicts and record decisions

When the specification, existing tests, and original program disagree, report the evidence and affected requirements. Do not silently treat one source as authoritative.

Follow recorded project decisions. If no decision exists and the conflict changes external behavior, pause that part of the implementation and ask the user to choose. Record the answer using the decision-record guidance in step 1. Update `behavior.md` only when the decision changes or clarifies a behavioral requirement.

### 8. Finish and hand off

Summarize:

- Implemented features and the specification sections they satisfy.
- External behavior preserved or intentionally changed.
- Tests, builds, and comparisons performed, with results.
- Unresolved items, unverified behavior, and known limitations.
- Files changed and current repository status when available.

Do not claim full compatibility when required cases remain unverified. Name `verify` as the next command and use it to produce the comparison evidence for this handoff.

## Completion criteria

- The implementation covers the agreed scope, or remaining gaps are explicitly listed.
- Relevant builds, tests, and comparisons were run, or the report states why they were not run.
- Required comparisons have results, and all intentional differences and open issues are documented.
- Durable design/compatibility decisions are recorded in `specs/decisions.md` when they affect future implementation or verification.
- The completion report summarizes design choices that affect behavior, portability, or maintenance, including any retained legacy component that needs justification.
- The completion report names `verify` as the next command.
