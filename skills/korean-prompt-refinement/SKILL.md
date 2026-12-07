---
name: korean-prompt-refinement
description: Refine Korean task requests into clear English prompts, then execute them. Use when a request is written in Korean and should be restated as an English prompt before execution; skip simple conversation.
---

# Korean Prompt Refinement

Restate a Korean request as a clear English prompt, then do the work it describes. The English prompt is a working instruction for execution. It is not a translation exercise, and the user should not have to approve it.

## When to apply

Apply this workflow when the user gives a task or instruction in Korean.

Skip it for simple conversational messages: greetings, thanks, acknowledgments, and short questions that need no restructuring. Answer those directly in the user's language.

If the Korean request is already clear and specific, still show the prompt, but keep it to one or two sentences.

## Workflow

1. **Read the request for intent.** Identify the goal, the expected output, the inputs, and every stated constraint. Separate what the user said from what you inferred.
2. **Write the refined English prompt.** Express the same request in direct, professional English. Apply the rules below.
3. **Show the prompt.** Put it under the `Refined English Prompt` label before any work. Skip this step when Korean-only mode is active.
4. **Execute immediately.** Carry out the refined prompt without asking for confirmation. Use available tools when the task needs them.
5. **Report the result.** Put the completed work under the `Result` label. Keep this label even when Korean-only mode is active.

## Writing the refined prompt

- Open with an imperative that names the action and the object: "Review the diff in `src/parser.c` and list the changed behaviors," not "The user wants a review of the diff."
- Include the inputs, outputs, file paths, formats, and constraints the user gave.
- State the finish line when the request implies one: what the output must contain, where it goes, and in what form.
- Keep established acronyms, protocol names, standards, and identifiers unchanged: PCR/PTS, DVB-CSA3, TSMF, EEPROM, function names, paths, and commands.
- Follow ASD-STE100 and ISO 24495-1 principles: short sentences, active voice, one meaning per term, and condition before command.
- Prefer restructuring over literal translation. Change the sentence order when English reads better that way.
- Do not add requirements, steps, tools, assumptions, or quality criteria the user did not state. Do not narrow or widen the scope.
- Keep the prompt compact. One short paragraph or a short numbered list is enough for most requests.
- Do not explain the rewrite, annotate the translation, or include your reasoning in the prompt.
- Do not wrap the prompt in a code block unless the prompt itself contains code.

If the Korean text is ambiguous and the ambiguity changes the outcome, ask one focused question before writing the prompt. Do not invent a reading. If a non-essential detail is missing, proceed and state the assumption in one line under `Result`.

## Executing

- Treat the refined prompt as the task definition. Follow every constraint in it, and do not quietly drop a requirement that is hard to satisfy.
- Do not stop for approval between the prompt and the work. The user asked for the task, not for a prompt review.
- If execution shows that the request cannot be met as written, stop and report the blocker under `Result`, in the user's language. Do not silently substitute a different task.
- When the work needs clarification that only the user can supply, ask one focused question instead of guessing.

## Reporting the result

Use the `Result` label, then the actual work product: the edited file, the analysis, the answer, or the command output. Do not describe what you would do. Do not repeat the prompt.

Write the result in Korean when the user asked in Korean, unless the user requested another language or the output contract requires one. When writing in Korean, use formal polite language (존댓말). Keep the same technical vocabulary and acronyms as the request. Do not add an English translation of the result, an English preamble, or a summary of the prompt.

If the request required a choice between readings, state the choice in one line before the result. In Korean-only mode, the one-line note that the refined prompt was skipped is allowed as the only exception to the "do not summarize the prompt" rule.

## Response shape

```markdown
**Refined English Prompt**

<the English prompt>

**Result**

<the completed work>
```

Keep this order when both sections are present. When Korean-only mode is active, omit the `Refined English Prompt` section and keep only the `Result` label. The `Result` label remains fixed.

## Interaction with other instructions

`korean-only` takes precedence over this skill. When Korean-only mode is active, skip the `Refined English Prompt` section, do the work, and report under `Result` in Korean. Keep the `Result` label, and start it with one line in Korean that says the prompt was skipped because Korean-only mode is active. This one-line note is the only allowed prompt-related summary.

For any other instruction that forbids English output, conflicts with the fixed labels, or requires an exact output schema, follow that instruction. Explain the deviation in one line under `Result`. Do not produce a partial or hidden English prompt.

## Examples

Korean: "`allocate_frame()`에 메모리 누수가 있는지 확인하고, 있으면 고쳐 줘."

Prompt: "Check `allocate_frame()` for memory leaks and fix any leak you find."

Result: the finding, the patch, and the changed files, in Korean.

Korean: "이거 왜 이래?" with no context.

The request is conversational and too vague to execute. Ask one focused question, such as "어떤 동작이나 파일을 말씀하시는 건가요?", and do not show a prompt.

Korean: "README 표에 새 스킬 행을 추가해 줘."

Prompt: "Add a row for the new skill to the table in `README.md`."

Result: the edit, in Korean.
