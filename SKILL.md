---
name: annotate-english-speech-groups
description: Annotate English prose, especially documents of roughly 2,000 words, for oral reading and shadowing practice. Use when Codex needs to preserve an English text while dividing it into sense groups, marking stressed syllables, marking true cross-word linking with ⏜, and marking other connected-speech changes with ⏝.
---

# Annotate English Speech Groups

## Goal

Transform English prose into a pronunciation-practice version without rewriting it. Preserve every original word, punctuation mark, paragraph, and paragraph break while adding only:

- ` / ` between sense groups
- `**...**` around stressed syllables
- `⏜` between words that undergo true cross-word linking
- `⏝` between words that undergo another connected-speech change

Read [references/annotation-rules.md](references/annotation-rules.md) before annotating.

## Workflow

1. Determine the requested accent. Use General American when the user does not specify one.
2. Preserve the original paragraph structure exactly. Do not turn sentences or sense groups into separate paragraphs.
3. Process the complete document paragraph by paragraph. For a long document, work in manageable internal chunks, then reunite them without changing paragraph breaks.
4. Divide each sentence into meaningful, naturally speakable sense groups.
5. Identify the information focus and mark the naturally stressed syllables in each group.
6. Inspect every word boundary inside each sense group:
   - Mark true consonant-to-vowel or vowel-to-vowel linking with `⏜`.
   - Mark unreleased stops, elision, gemination, assimilation, coalescence, or weak `/h/` deletion with `⏝`.
   - Add no boundary marker when neither phenomenon clearly applies.
7. Run the final checks and return only the annotated text.

## Hard Output Requirements

- Preserve all original wording, spelling, capitalization, punctuation, paragraph order, and paragraph breaks.
- Do not insert a paragraph break merely because a sentence or sense group ends.
- Put one space on each side of `/`: `word / word`.
- Put no spaces around `⏜` or `⏝`: `word⏜word`, `word⏝word`.
- Never place `⏜` or `⏝` across a sense-group boundary.
- Mark only the stressed syllable, not automatically the whole multisyllabic word: `im**por**tant`.
- Mark the whole word when a stressed word has one syllable: `**work**`.
- Do not output IPA, pronunciation explanations, headings, bullets, translations, numbering, or commentary unless the user explicitly asks for them.

## Final Checks

Before returning the result, verify:

1. Removing ` / `, `⏜`, `⏝`, and Markdown bold markers would reproduce the original text and paragraph structure.
2. Every sense group is meaningful and speakable, and no tightly bound grammatical unit was split.
3. Each sense group has a plausible nucleus stress, without mechanically stressing every content word.
4. Every `⏜` represents genuine linking, not merely weak speech, assimilation, elision, gemination, or an unreleased stop.
5. Every `⏝` represents a plausible connected-speech change and is not used merely because two consonants are adjacent.
6. The final answer contains no IPA or explanatory text.

## Output Example

```text
I⏜am **go**ing⏜**out** / to pick⏜**up** the **black**⏝**cat**.
```
