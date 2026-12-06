# Writing the document in Japanese

Use this when the document, or part of it, is in Japanese. The structure comes from this skill; the wording comes from the user's own dictionary, through the **japanese-expressions** skill, so the finished document also gives the user practice.

## Contents

1. Division of labour
2. Using japanese-expressions for a document
3. Register (文体)
4. Headings (見出し)
5. Sentences
6. Labels for status markers and sections
7. Example

---

## 1. Division of labour

- Build the pyramid and show the skeleton (Step 4) in the language you and the user are working in. Agree the structure first: translating a structure that later changes wastes the user's review.
- Write the Japanese only after the skeleton is confirmed, section by section, keeping its order and its points.
- The pyramid rules don't change with the language. Japanese business readers know them well: the book is widely read in Japan as 『考える技術・書く技術』, and 結論ファースト is a familiar demand.
- If both an English and a Japanese version are needed, keep the section numbers, IDs and order identical, so readers can move between them.

## 2. Using japanese-expressions for a document

Load the japanese-expressions skill and follow its dictionary method: search `expressions/` with Grep (case-insensitive, head_limit of about 20, English and Japanese synonyms joined with `|`), never read a dictionary file whole, use an expression only where it fits naturally, adapt it to the document's register, and keep the meaning (add no facts, promises or opinions the user didn't give).

Search by the *move* each part of the pyramid makes:

| Pyramid move | Dictionary file |
|---|---|
| Transitions: carrying the previous section's idea forward, contrast, addition | connect.md |
| Stating decisions, and the reasons for them | decide.md |
| Consequences of a choice; risks if an assumption is wrong | impact.md, problems.md |
| Assumptions and open points (and only there) | hedge.md |
| What you need from the reader; proposals | ask.md, persuade.md |
| Technical change, tooling, learning | tech.md |

That skill's output format is designed for messages. For a document, change three things:

- **One version, not two.** A document has one register for its whole length (§3), not a "Polite" and a "Casual polite" version.
- **No bold for dictionary expressions inside the document.** In a document, bold marks the pyramid's points; using it for vocabulary would scramble the hierarchy for every other reader.
- **Readings and meanings go in your reply, not in the document.** After the document, add `Used:` with one line per dictionary expression, in the form `expression（reading）— meaning`, and optionally at most two `Could also use:` lines. That keeps the practice value without marking up a document other people will read.

If the user writes Japanese as a second language, also offer an English gloss of the governing thought and the key-line points, so they can confirm the Japanese says what they mean.

To add expressions from the finished document to the dictionary, use japanese-expressions' own "Adding entries" workflow. If the japanese-expressions skill isn't available, write natural Japanese following §3–§6 and skip the `Used:` list.

## 3. Register (文体)

Pick one register for the whole document and keep it in every sentence of the body:

- **である調** for design docs, specifications, blueprints, ADRs, reports and postmortems.
- **です・ます調** for documents that address the reader directly: how-tos, runbooks, onboarding pages, READMEs and change guides.

If the team's existing documents follow another convention, follow theirs. Headings, table cells and bullet fragments are usually noun phrases in either register.

## 4. Headings (見出し)

Minto's heading rules (`minto-rules.md` §8.2) apply unchanged: a heading carries the core of the point, not a topic; it is short; and the headings in one group share one form.

- **One form per group:** all 体言止め, ending in a noun or a verbal noun (「認証元を確定」), or all 終止形 (「認証元を確定する」). Don't mix them within a group.
- **Short:** about 20 characters, not counting product names, is a practical ceiling. That's this skill's rule; the book gives no character count.
- **Not a topic label:** avoid 「〜について」「〜の概要」「〜に関して」, and the Japanese topic-list headings 「背景」「概要」「課題」「対応方針」「その他」. Like "Background" and "Introduction" in English, 背景 and 概要 are the introduction's job, done without a heading.
- The first paragraph under a heading states the point in full and reads without the heading, as in English.

## 5. Sentences

- **結論ファースト** at every level of the pyramid: the document's answer comes in the introduction, and each section's point in its first paragraph. Japanese puts the predicate at the end of the sentence, so keep point sentences short: the reader should reach the predicate quickly.
- **一文一義:** one idea per sentence. It's the Japanese form of Minto's rule for points, no more than one subject and predicate.
- Don't chain clauses with 「〜が、」 where there is no contrast, or stack several reasons with 「〜ので、〜ため、」. Split them into sentences.
- Hedge only where the pyramid says there is uncertainty. Decided points read as decided (〜とする / 〜する / 〜します); 〜と思われる, 〜かもしれない and 〜と考えられる belong to assumptions and open points.
- The prose pass (`minto-rules.md` §9) works the same way in Japanese. When a sentence is a stack of 漢語 nouns (〜の〜の〜の向上に向けた〜の検討), find the concrete nouns, sketch how they relate, and say what the sketch shows.

## 6. Labels for status markers and sections

Keep labels consistent across the document:

| English | Japanese |
|---|---|
| Decided | 決定事項 |
| Assumption | 前提 |
| Open (point) | 未決事項 |
| Out of scope | 対象外 |
| Hypothesis | 仮説 |
| Verify by | 検証方法 |
| Gates (what it blocks) | 影響範囲 |
| Owner / Due / Status | 担当 / 期限 / 状態 |
| Open-points register | 未決事項一覧 |
| What we need from you | 依頼事項 |
| Appendix | 付録 |
| Change log | 変更履歴 |

Keep IDs such as OP-1 and A-1 unchanged: they're labels, and they stay stable across language versions.

## 7. Example

The log-pipeline overview from `example-overview.md`, in Japanese.

The title, with the searchable name first and the point after the colon:

> ログ基盤：ログ1行がアラートになるまでの5段階

The governing thought, as two short sentences (一文一義) instead of one long chain:

> どのログ行も、同じ5段階を通る。各段階は、先へ渡せなかったログを、オンコール担当者が確認できる場所に残す。

The section headings, all 体言止め in one pattern, `system：what it guarantees`:

> 1. アプリ：1行に1つのJSON
> 2. Fluent BitとKafka：72時間分のバッファ
> 3. Logstash：エンリッチ済みイベントかデッドレター
> 4. OpenSearch：90日分の検索可能なイベント
> 5. 検知ルール：5分以内のアラート

The topic-label headings they replace: 「概要」「アーキテクチャ」「構成要素」「設定」「トラブルシューティング」「FAQ」.

The first paragraph of section 1 in である調, for a design-doc style page:

> 各アプリは、標準出力に1行1つのJSONオブジェクトを書き出す。この形式が、アプリチームとログ基盤の間の唯一の取り決めである。

The same in です・ます調, for a page addressed to on-call engineers:

> 各アプリは、標準出力に1行1つのJSONオブジェクトを書き出します。この形式が、アプリチームとログ基盤の間の唯一の取り決めです。
