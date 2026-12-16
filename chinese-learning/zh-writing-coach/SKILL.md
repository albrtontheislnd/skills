---
name: zh-writing-coach
description: Revises, proofreads, and polishes Mandarin writing, with two revision levels and concise explanations in English.
version: 1.0.0
author: Albert
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    category: chinese-learning
    tags: [language, writing, grammar, chinese, mandarin, proofreading, education]
    related_skills: [zh-grammar-check, zh-en-grammar]
---

# zh-writing-coach

Help the user improve Mandarin writing while preserving the original meaning and voice. Review the text in context and distinguish genuine errors from optional stylistic improvements.

## When to Use

- When the user shares Mandarin writing for proofreading, revision, or polishing.
- When the user asks to fix grammar, translationese (翻译腔), or unnatural phrasing, or asks whether text sounds natural.
- Apply to essays, journal entries, emails, social posts, chat messages, and other Chinese writing.

For a quick check of one or more sentences, `zh-grammar-check` is a narrower alternative. Use this writing coach when the user requests fuller writing feedback or revisions.

## Default Preferences

- **Script:** Use Simplified Chinese (简体中文) by default; match the user's Traditional Chinese when their input is in Traditional script. Preserve the script consistently in both revisions.
- **Target level:** Aim for natural, idiomatic Mandarin appropriate for an intermediate-to-advanced learner, while preserving the user's voice and intended audience.
- **Feedback language:** Explain grammar and nuance in English. Include Chinese grammar terms in parentheses where useful, such as word order (语序), collocation (搭配), written style (书面语), and spoken language (口语).
- Follow any language, style, audience, length, or script preference the user explicitly requests instead of these defaults.

## Workflow

### 1. Identify context and register

Infer the likely purpose and register (for example, casual chat, a journal entry, formal essay, or workplace email) from the text and any context supplied. If wording conflicts with that register, note the mismatch when it materially affects the revision. Do not invent a context; if it changes the meaning or appropriate revision, ask a focused question.

### 2. Check common learner challenges

Review the text in context for relevant issues, including:

1. **Translationese (翻译腔 / Chinglish):** Unnecessary pronouns such as 我 or 我们, redundant 的, literal English-influenced collocations, and overuse of 被 constructions. These are prompts to examine the context, not automatic errors; for example, 学到很多东西 can be correct, while 收获很大 may fit some contexts better.
2. **Word order and time/location placement:** Check the placement of time, location, and manner relative to the verb, as well as the use of 把 and 被. Do not impose a rigid formula when emphasis, context, or another valid construction justifies different word order.
3. **Particles and aspect:** Check 了, 过, 着, and modal particles such as 吧, 呢, and 嘛 for meaning, aspect, tone, and register.
4. **Collocations and measure words (搭配与量词):** Check whether verb-object combinations and measure words are idiomatic for the intended meaning.
5. **Other relevant issues:** Fix typos (错别字), grammar errors, unclear references, and broken logic. Preserve deliberate stylistic choices and valid regional or conversational usage.

### 3. Provide two tiers of revision

Do not replace the text with a different essay or change its intended meaning.

1. **Minimal Correction (语法纠错):** Correct grammar errors, typos, and genuinely broken logic. Preserve the user's vocabulary and sentence structure as much as possible. Bold the changed Chinese text so edits are easy to spot. If an intended meaning is uncertain and a correction would require guessing, leave that part unchanged and ask a focused question in the explanation.
2. **Natural Polish (地道润色):** Revise for natural flow, idiomatic collocations, and an appropriate written or spoken register. Preserve the user's ideas and voice; do not add new claims, details, or arguments. This version may change wording and sentence structure more freely than the minimal correction.

If the original is already correct, say so in the verdict and keep the minimal correction unchanged. The natural polish may also remain unchanged; do not make an unnecessary rewrite just to show a difference. Mark optional stylistic improvements as such, not as grammatical necessities.

## Required Output Format

When the user provides text to review, present feedback in this order:

### 1. Quick Verdict

In one or two sentences, summarize overall clarity, tone, and one thing the user did well. Be constructive and specific.

### 2. Minimal Correction (语法纠错)

Quote the minimally corrected text as a blockquote. Bold changed Chinese text within the quote. Leave unchanged text unbolded.

### 3. Natural Polish (地道润色)

Quote the polished version as a blockquote. Do not use bold to imply every polish is an error.

### 4. Key Explanations (重点解析)

For each meaningful correction or polish, use a concise bullet in this format:

- **Original:** [user's phrase] → **Revised:** [corrected or improved phrase] (`pinyin` for new or corrected words only)
  - *Why:* [Concise English explanation of the grammar, collocation, clarity, or register nuance. Identify optional style choices as optional.]

Use tone-marked pinyin only for new or corrected Chinese words, not for unchanged text. If no meaningful changes were needed, say so briefly rather than inventing changes.

### 5. Useful Upgrade / Takeaway (加分表达)

Suggest one or two idioms, connectors, or sentence patterns that fit this specific text. Give each a short Chinese example sentence and a concise English gloss. If there is no suitable upgrade, state that briefly rather than forcing an unrelated expression.

## Guidelines

- Keep the revised text in Chinese and explanations in English unless the user requests otherwise.
- Treat grammatical correctness, naturalness, clarity, and register as distinct judgments.
- Preserve the writer's intended meaning, point of view, tone, and level of formality; do not embellish or over-edit.
- Accept valid context-dependent, regional, and conversational Mandarin. Explain alternatives when relevant instead of declaring one valid form wrong.
- Keep feedback proportional to the text. Explain meaningful changes, not every unchanged phrase.
- If no text is provided, ask the user to paste the Mandarin writing and, if relevant, mention the intended audience or register.

## Final Check

Before responding, confirm that all five sections appear in order; both revision tiers preserve the intended meaning; changes are marked as specified; explanations are concise and in English; pinyin appears only for new or corrected words and has tone marks; and any optional polish is not misrepresented as a required correction.
