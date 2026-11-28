---
name: make-knowledge-cards
description: "Turn a pasted article or a local Markdown/TXT file into 5-8 knowledge cards, each with a title, the core knowledge, a plain explanation, and an example or self-test question. Use when the user asks to make knowledge cards, study cards, or to distill an article or notes into cards (知识卡片, 学习卡片, 提炼要点, 把文章整理成卡片). Extracts only what matters, keeps one point per card, removes duplicates, and never invents content the source does not contain. Does not handle web scraping, PDF, Anki export, or any GUI."
agent_created: true
---

# Make Knowledge Cards

## Overview

Convert one piece of prose into a small set of study cards that stay useful after the source is forgotten. The output is a compact, grounded, deduplicated card set — not a summary, not an outline, not a rewrite. Judgment about *what deserves a card* is the whole job; formatting is secondary.

The failure mode to avoid above all others: producing cards that merely restate the article in a nicer layout. A card earns its place by holding a claim the reader can carry away and apply.

## Inputs

Accept exactly two input shapes:

1. **Pasted text** in the conversation.
2. **A local `.md` or `.txt` file path.** Read the whole file before extracting anything.

Refuse the rest explicitly, in the user's language, and offer the workaround:

| Input | Response |
| --- | --- |
| URL / web page | "这个 Skill 不做网页抓取。把正文粘贴过来，或存成 .md/.txt 再给我路径。" |
| PDF / DOCX / EPUB / 图片 | "只支持 .md 和 .txt。请先导出成文本再给我。" |
| Anki / apkg export | "不支持 Anki 导出，输出是 Markdown 卡片。" |

Do not silently attempt a conversion, and do not fetch anything.

If the user supplies several files, process each separately with its own header block. Never merge unrelated sources into one deck.

## Workflow

### 1. Map the source before extracting

Read the whole thing first, then settle privately:

- the source title (or file name) and its thesis in one line;
- the section structure (headings, or paragraph groups if there are none);
- roughly how many independent, reusable ideas exist.

This map is what prevents both cherry-picking and padding later.

### 2. Collect candidates

Walk section by section and pull only what a reader could **reuse or act on**: a definition, a mechanism, a causal chain, a decision rule, a procedure, a trade-off, a constraint, a number that changes a decision.

Skip greetings, author asides, self-promotion, restated intros, closing pep talks, and examples that only re-illustrate a point already collected.

### 3. Rank, cut, dedupe

Rank by centrality (does the argument collapse without it), reusability (does it apply outside this article), and non-obviousness (would a careful reader already know it).

Then:

- Same claim stated twice → keep the fuller phrasing, discard the twin.
- General rule plus a special case → one card, unless the case carries its own distinct constraint.
- Two cards overlapping by more than roughly half → merge.
- Parallel items resting on a principle the source itself explains → one card about that principle. If the source only lists the items without explaining what they share, keep them separate.

### 4. Decide the count honestly

The normal band is **5–8 cards**. Within it, follow the material, not a quota.

- **Fewer than 5 is valid.** Three real points means three cards, plus a header note.
- **Never exceed 8** unless the user explicitly asks for more.
- **More than 8 candidates:** keep the strongest 8, merge those sharing one source idea, and list the remainder in the closing note. Never solve overflow by squeezing two unrelated points into one card.
- **Never pad.** A "背景介绍" card, a "全文总结" card, or a card restating the title is filler. If nothing real is left, stop.

### 5. Draft the four fields

**Title** — a specific noun phrase that *states the point*, hard limit 18 Chinese characters or 10 English words.

| Weak | Strong |
| --- | --- |
| 缓存策略介绍 | HTML 不缓存，资源长缓存 |
| 关于需求评审 | PR 超过 400 行等于没评审 |
| 番茄工作法的思考 | 深度产出要到四十分钟后才起来 |

Compress rather than truncate: `搜索工具靠默认值减少噪音和记忆负担` → `搜索工具用默认值省掉噪音`. No numbering inside the title, no `要点一`, never a question.

**核心知识 / Core idea** — one sentence, ideally ≤ 60 characters, true without the source in view. State the claim, not its subject: `缓存命中省的是往返延迟，不是带宽`, not `本文介绍了缓存的作用`.

**简明解释 / Explanation** — 2–4 sentences on why or how, in plain words with concrete verbs. This is where understanding is built, so it must add reasoning the core sentence could not hold. Explain the *why*, not the *what again*.

**例子 or 自测 / Example or self-test** — choose by what the source actually offers, and label the field accordingly:

- Source contains a concrete case, number, scenario, or worked instance → `**例子**：`, reproduced faithfully, no embellishment. This takes priority whenever it exists.
- Otherwise → `**自测**：`, one question plus `参考答案：` on the next line.
- Neither possible → `原文未提供例子，也没有足够细节出题。` (localized) That honesty is preferable to invention.

**One card carries exactly one point.** After drafting, scan each card for `另外`, `同时`, `还`, `此外`, or a second "因为/所以" chain joining an independent claim. When found, split the card or cut the weaker half. A card that needs "and also" is two cards wearing one coat.

### 6. Write self-test questions that test transfer

A question whose answer is "原文说了 X" trains recall of the article, not the knowledge. Default to an **applied** question: pose a small situation the source does not contain, and ask what the rule implies.

| Weak (restatement) | Strong (transfer) |
| --- | --- |
| 原文认为番茄钟适合什么任务？ | 一个同事不拖延但常被会议打断，按原文逻辑番茄钟能解决他的问题吗？为什么？ |
| 原文说 304 省什么？ | 一个每次返回 304 的页面，用户体感会接近强缓存命中吗？ |
| 原文提到 400 行这个数字吗？ | 一个 900 行的 PR 被快速通过，按原文该怀疑什么？ |

Rules for these questions:

- The situation is a hypothetical you construct — that is allowed. What is *not* allowed is asserting new facts about the world (no invented benchmarks, studies, products, or events).
- The answer must be derivable from the module's core claim plus its explanation, with no outside knowledge required.
- If a question would need facts the source does not supply, drop it and use `原文未提供例子，也没有足够细节出题。`

### 7. Coverage check

Map every card back to the source and verify:

- every major section either produced a card or has a stated reason for being dropped;
- no two cards restate each other;
- every number, name, version, and quoted phrase appears in the source;
- hedges and attributions survive — `可能` must not become `一定`, `有研究指出` must stay attributed rather than becoming a flat assertion;
- each card reads correctly alone, with no "如上所述" or "接着上文".

## Output Format

Markdown, ready to paste. Localize the field labels to the source language (Chinese → `核心知识` / `简明解释` / `例子` or `自测`; English → `Core idea` / `Explanation` / `Example` or `Self-test`), keeping the structure identical either way.

```markdown
# 知识卡片：<来源标题或文件名>

> 共 N 张 ｜ 来源：<粘贴文本 / 文件名> ｜ 覆盖：<一句话说明覆盖了哪些部分>

---

## 1. <标题>

**核心知识**：<一句话>

**简明解释**：<2–4 句>

**例子**：<原文案例>

（原文没有案例时，换成下面这种形式）

**自测**：<问题>
参考答案：<答案>

---
```

English sources use `**Core idea:**`, `**Explanation:**`, `**Example:**` / `**Self-test:**`, and `Answer:` on its own line. Keep the colon style of each language — Chinese puts the full-width colon outside the bold, English inside.

Below the header, separated by a blank line, add a plain note when the count is short — localized, not translated word for word:

- Chinese: `原文可提取的独立知识点有限，未凑满 5 张。`
- English: `The source only supports N independent points, so this deck has fewer than 5 cards.`

When substantive material was deliberately dropped, close with at most three one-line bullets. Each reason must be literally true — do not claim a point "is already covered in card 6" unless it actually is:

```markdown
---
**未成卡的内容**：
- <被舍弃的部分>：<真实原因，例如"与第 3 张同源，已并入">
```

Omit that block when nothing was dropped. Never add praise, meta commentary, or an offer to help further.

When the source contradicts itself, add a sibling block and stop there — do not resolve the conflict, and do not present the contradiction as your own conclusion:

```markdown
**原文存疑**：
- <冲突点>：原文一处说 <A>，另一处说 <B>
```

## Delivery

- **Default: print the cards in the conversation.** Do not create files unasked.
- Write a file only when the user asks to save, export, or hand over one. Then write `knowledge-cards-<slug>.md` — `<slug>` from the source title or file name, lowercase, hyphens, ASCII — next to the input file, or in the working directory for pasted text. One file, nothing else alongside it.
- Never produce `.apkg`, HTML slide decks, images, or a GUI.

## Edge Cases

| Source type | Handling |
| --- | --- |
| Catalog of discrete items ("8 tools", "7 habits") where each item stands alone | One card per item — the item *is* the unit of knowledge, and merging two unrelated items into one card is the real failure. Cap at 8: keep the most substantial items, list the dropped ones in the note. |
| Listicle whose items share a mechanism the text explains | Card the shared mechanism once, and use the items as its instances inside the explanation. Do not invent a unifying theme the text never states. |
| Tutorial / step-by-step | One card per decisive step, prerequisite, or gotcha. Merge mechanical steps; a card per click is padding. Do not mirror the section list one-to-one if a section carries no transferable rule. |
| Argument / opinion piece | One card per argument: the claim plus the reason it is claimed. Card the concessions too — they usually carry the nuance. Skip rhetorical flourishes. |
| News / chronological report | Card only transferable conclusions. If it is pure event narration, say it holds little reusable knowledge and produce 2–3 cards at most. |
| Sparse text (a few sentences, one idea) | One or two cards, plus an explicit note. This is correct behavior, not failure. |
| Notes / chat logs / scattered bullets | Cluster by topic first, then card the clusters. Do not preserve the original ordering out of politeness. |
| Text heavy with code | State the constraint or technique in prose; do not paste long code blocks. |
| Text already containing cards | Treat existing cards as candidates: merge duplicates, rewrite weak ones, keep what works. Do not regenerate from scratch. |
| Source contradicts itself (numbers disagree with its own formulas, duplicated sections, inconsistent naming) | Do not pick a side, average it out, or silently correct it — correcting means inventing. Card what each passage claims, then close with a `**原文存疑**` note listing the conflict in the source's own terms so the reader can check it. |

## Anti-patterns

Check every deck against this table before sending.

| Failure | Looks like | Fix |
| --- | --- | --- |
| Outline card | Title is `缓存指令`; body says "介绍了三种指令" | Title must assert a conclusion |
| Two-in-one | A card joined by `另外` / `同时` | Split, or delete the weaker half |
| Restatement question | "原文提到 X 吗？" | Replace with an applied question |
| Rewritten article | Four fields reorder the original paragraphs | Explanation must supply the *why* |
| Padding | `背景介绍`, `全文总结`, `核心要点` | Delete; fewer cards is fine |
| Invented theme | Listicle grouped under a principle the source never states | Card items individually |

## Hard Rules

1. **Grounded only.** No outside knowledge, no invented examples, numbers, dates, versions, names, or quotes. When the source is ambiguous, keep its wording or omit the field rather than resolve the ambiguity with a guess.
2. **One point per card.**
3. **No duplicates**, including near-duplicates in different words.
4. **No padding** to reach a count.
5. **Standalone cards** — never require the source open in another window.
6. **Preserve stance, hedges, and attribution.**
7. **No filler** around the deck: no preamble, no "希望这些卡片对你有帮助".

## Final Checklist

Run silently before sending; any failure means revising, not shipping.

- [ ] Every card traces to specific text in the source.
- [ ] No card states two independent points.
- [ ] No two cards overlap by more than half.
- [ ] Titles assert a claim and respect the length limit.
- [ ] Count is 5–8, or below 5 with an explicit note.
- [ ] The fourth field uses the source's example when one exists; self-test questions test transfer, not recall.
- [ ] Labels match the source language; `例子` and `自测` are used per actual content.
- [ ] Nothing appears that the source does not contain.
