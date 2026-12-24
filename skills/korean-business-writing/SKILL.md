---
name: korean-business-writing
description: Copy-edit existing Korean business and technical prose (윤문). Use when the user asks to polish Korean text, fix awkward phrasing, or improve clarity and tone. Trigger terms are 윤문, 다듬기, 문장 교정. Do not use for translation, summarization, analysis, or drafting new text from scratch.
---

# Korean Business Writing

한국어 기술 및 비즈니스 문서를 윤문합니다. 원문의 의미와 사실을 보존하면서 문법, 명확성, 문체를 개선합니다.

Use this skill only to revise existing Korean prose. Follow the user's requested tone, length, and format.

## Workflow

1. Identify the source's purpose, audience, facts, terminology, and level of certainty.
2. Correct grammar, spelling, spacing, awkward phrasing, and unnecessary repetition.
3. Improve sentence structure and choose precise verbs without adding claims or changing the source's meaning or emphasis.
4. Compare the revision with the source to confirm that facts, numbers, terms, causality, certainty, and claim strength are preserved.

For short text, apply only the steps it needs. If purpose or audience is unclear, retain the source's register and make only the changes needed for clarity and correctness.

## Editing rules

### Preserve meaning and terminology

- Preserve the source's meaning, facts, numbers, causal relationships, judgments, uncertainty, and claim strength. Do not add outcomes, emphasis, or certainty that the source does not support.
- If meaning is unclear, preserve the ambiguity instead of guessing. If the requested tone would require a stronger claim, keep the supported claim and briefly explain the limit in the correction notes.
- Preserve technical terms, product names, standards, acronyms, and English capitalization. Keep code, commands, identifiers, URLs, paths, inline code, and fixed UI labels unchanged.
- Use consistent terms for the same concept. Correct ordinary spelling and spacing.

### Improve clarity and flow

- Remove translation-like wording, repetition, filler, and unnecessary nominalizations when meaning remains clear.
- Use specific verbs that match the action and evidence. For example, use `검증했다` only when the source describes verification; do not replace `개선했다` with `최적화했다` without performance evidence.
- Keep strong verbs such as `주도했다`, `견인했다`, and `혁신했다` only when the source supports that level of contribution.
- Fix subject–predicate agreement, untangle nested modifiers, and split long sentences at meaningful boundaries.
- Preserve the source's structure, including headings, item count, numbering, and table layout. Sentences may be split or combined when this improves readability.
- Keep a natural source register. In bullet lists or short records, make endings consistent within the relevant section (for example, `~함`, `~완료`, `~필요`, or `~예정`).
- Keep suitable technical or conventional wording when simpler wording would reduce precision.

Common edits include removing unnecessary `~에 있어서`, clarifying what `~를 통해` refers to, deleting redundant `~의 경우`, replacing vague `~관련하여`, and correcting `~되어지다` to the appropriate voice.

## Output

Return one revised version in the source's structure. By default, use:

**수정문**

[수정한 텍스트]

**주요 교정 포인트**

- Summarize the main wording or structure changes in one or two concise points.

For a short input, return only the revised text when headings and notes would add clutter. If no change is needed, keep the source unchanged and say so briefly in the correction notes. Do not add a preamble, self-review, or multiple alternative versions unless the user asks.

If the user explicitly asks for translation, summary, analysis, or new drafting, follow the relevant task instead of applying this editing workflow.
