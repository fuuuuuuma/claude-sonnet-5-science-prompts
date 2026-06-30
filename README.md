# Sonnet 5 ＆ Claude Science プロンプト100選 — そのままコピペで使える実践集

> Anthropic 公式のプロンプトエンジニアリングガイドと Claude Science の発表内容をもとに、**そのままコピペで動く実用プロンプトを100本**まとめた撮影用リサーチ資料です。前半50本は「Sonnet 5 の新しいクセを前提にしたプロンプト」、後半50本は「研究現場の Claude Science で使うプロンプト」。初心者がそのまま貼って試せることを最優先にしています。

📊 [スライド資料を見る](./slides.html) ｜ 📄 [1枚まとめ資料を見る](./onepager.html)

## TL;DR（3行）

- Sonnet 5 はプロンプトの「書き方の前提」が変わった ✅。`temperature` は使えず、深さは **effort パラメータ**で指示、指示は**文字どおり**読み、**自分で道具（ツール）を取りに行く**。だから50本も「この3点を踏まえた頼み方」で作っている。
- Claude Science は 2026年6月30日に登場した研究用の Claude ✅。60以上のスキルと専門エージェントを束ね、ゲノム・タンパク質・化合物・文献を扱う。50本はその実ワークフローに直結させた。
- 全100本は英語プロンプト＋日本語のひと言解説つき。末尾の `prompts.json` に一括コピー用でまとめてある。コピペ元はこの1ファイルで完結。

## 目次

1. [このプロンプト集の使い方（まず1分で）](#1-このプロンプト集の使い方まず1分で)
2. [Sonnet 5 でプロンプトが「変わった」3つのこと](#2-sonnet-5-でプロンプトが変わった3つのこと)
3. [【Part A】Sonnet 5 プロンプト50選](#3part-asonnet-5-プロンプト50選)
   - [A-1. コーディング & エージェント（1–12）](#a-1-コーディング--エージェント112)
   - [A-2. リサーチ & 分析（13–20）](#a-2-リサーチ--分析1320)
   - [A-3. ライティング & トーン制御（21–28）](#a-3-ライティング--トーン制御2128)
   - [A-4. フロントエンド & デザイン（29–36）](#a-4-フロントエンド--デザイン2936)
   - [A-5. effort・thinking・出力量の制御（37–44）](#a-5-effortthinking出力量の制御3744)
   - [A-6. 構造化抽出 & 日常の自動化（45–50）](#a-6-構造化抽出--日常の自動化4550)
4. [【Part B】Claude Science プロンプト50選](#4part-bclaude-science-プロンプト50選)
   - [B-1. Claude Science とは（30秒で）](#b-1-claude-science-とは30秒で)
   - [B-2. 文献レビュー & メタ分析（51–58）](#b-2-文献レビュー--メタ分析5158)
   - [B-3. ゲノミクス & single-cell（59–66）](#b-3-ゲノミクス--single-cell5966)
   - [B-4. タンパク質 & 構造生物学（67–73）](#b-4-タンパク質--構造生物学6773)
   - [B-5. ケモインフォマティクス & 創薬（74–80）](#b-5-ケモインフォマティクス--創薬7480)
   - [B-6. データ解析・統計・再現性（81–88）](#b-6-データ解析統計再現性8188)
   - [B-7. 図表・原稿・ラボ運用の自動化（89–100）](#b-7-図表原稿ラボ運用の自動化89100)
5. [もう一歩：プロンプトを“束ねる”（multi-agent / advisor / skills）](#5-もう一歩プロンプトを束ねるmulti-agent--advisor--skills)
6. [prompts.json（一括コピー用）](#6-promptsjson一括コピー用)
7. [出典](#7-出典)
8. [未確認・注意事項](#8-未確認注意事項)

確度マークの意味：✅公式で確認済み ／ 🔶一次情報はあるが流動的（ベータ等）／ ⚠️未確認・推測。

---

## 1. このプロンプト集の使い方（まず1分で）

**プロンプトは「呪文」ではなく「頼み方のテンプレ」です。** 下の100本は、コピーして自分の素材（ファイル名・テーマ・データ）に置き換えるだけで使えます。貼る場所はあなたの環境に合わせて選んでください。

- **Claude のチャット（claude.ai / デスクトップアプリ）** … いちばん手軽。文章をそのまま貼って、自分の素材を足すだけ。
- **Claude Code（ターミナル / デスクトップアプリ）** … コーディングやファイル操作系（Part A の前半）はここが本領。
- **Claude Science（研究用デスクトップアプリ・Mac / Linux のベータ）** 🔶 … Part B の多くは、データやデータベースにつながったこの環境でこそ真価が出る。
- **API（自分のアプリに組み込む）** … `effort` などの細かい指定（Part A-5）はここで効く。

初心者向けの3つのコツ（むずかしい用語は使いません）：

1. **「あなたは○○です」と役を渡す。** 最初に立場を決めると答えがブレない（例：「あなたは慎重なコードレビュー担当です」）。
2. **「どこまでやるか」を最後まで書く。** Sonnet 5 は言われたとおりに動くので、ゴールと止め所を1文足すだけで結果が安定する。
3. **迷ったら例を1つ見せる。** 「こういう形で出して」と良い例を見せるのが、長い禁止リストより効く（公式も「肯定例のほうが効果的」と明言 ✅）。

---

## 2. Sonnet 5 でプロンプトが「変わった」3つのこと

Sonnet 5（モデルID `claude-sonnet-5`、2026年6月30日リリース ✅）は、これまでの Sonnet 4.6 向けプロンプトでもそのまま良く動きます ✅。ただし「チューニングが要る所」が3つあり、ここを押さえると50本の意図がスッと入ります。

### ① 深さは「effort」で指示する（temperature は使えない）

- Sonnet 5 では `temperature` / `top_p` / `top_k` を既定値以外にすると **400 エラー**になります ✅。文体や多様性は**システムプロンプトの言葉で**指示する時代に変わりました。
- 代わりに **`effort` パラメータ**で「賢さ↔速度・コスト」を調整します。既定は `high` ✅。難しいコーディング/エージェントは `xhigh`、極限は `max`、軽い作業は `medium`/`low` ✅。
- さらに **adaptive thinking（必要に応じた熟考）が既定でオン** ✅。手動の extended thinking（`budget_tokens` 指定）は廃止され、指定すると 400 エラー ✅。

### ② 指示を「文字どおり」読む（スコープを明示する）

- Sonnet 5 は**より字義どおり**に解釈し、頼んでいないことを勝手に一般化しません ✅。これは構造化抽出やパイプラインでは「予測どおりに動く」という強み。
- 反面、「全部にやって」を期待しても1つ目だけに適用されることがある。公式の対処は**スコープを明示**すること（例：`Apply this formatting to every section, not just the first one.` ✅）。

### ③ 自分で「道具」を取りに行く（エージェント化が進んだ）

- Sonnet 5 は 4.6 より**エージェント的**で、ツール利用や自己検証ループに自分から入ります ✅。「最もエージェント的な Sonnet」と公式が表現 ✅。
- 長い作業中の**進捗報告の質も上がった**ので、「3回ごとに要約して」のような足場は外してよい ✅。
- 逆に thinking をオフにするとツールに手を伸ばしにくくなる。ツールを使ってほしいなら**いつ・どう使うかを明示**する ✅。

> 補足：新トークナイザで同じ文章でも**トークンが約1.0〜1.35倍**に増えるため ✅、`max_tokens` は旧来の値だと途中で切れることがある。長い出力は上限に余裕を持たせる。

---

## 3.【Part A】Sonnet 5 プロンプト50選

各プロンプトは英語のまま貼れます（Claude は日本語入力でも英語プロンプトを正しく解釈します）。引用符の `[...]` は自分の素材に置き換えてください。

### A-1. コーディング & エージェント（1–12）

**1. 自律実装（仕様を先出しして任せる）** ✅

```text
You are a senior engineer. Implement [feature] in this repo.
First, state your plan in 3-5 bullets. Then implement it end to end.
Constraints: keep changes minimal, match existing style, do not touch unrelated files.
Stop when all tests pass; if blocked, list exactly what you need from me.
```
> 公式は「最初のターンでタスク・意図・制約を先出しすると自律性とトークン効率が上がる」と明言 ✅。ゴールと止め所を必ず書くのがコツ。

**2. xhigh で難所を割らせる** ✅

```text
This is a hard, multi-step refactor. Use maximum care and thoroughness.
Trace every caller before changing the signature, then update all call sites.
Apply the change to every affected file, not just the first one you find.
```
> 難しいコーディングは effort を `xhigh` に上げるのが公式推奨 ✅。プロンプト側でも「全ファイルに適用」とスコープを明示（字義解釈対策）。

**3. バグ修正（最小diff）**

```text
Fix this bug with the smallest possible change.
Show me the root cause in one sentence, then the diff. Do not refactor anything else.
```
> 「最小の変更で」と「他はいじるな」をセットに。字義どおり読む Sonnet 5 では、こう書くと余計な改変が止まる。

**4. コードレビュー（取りこぼし防止＝カバレッジ優先）** ✅

```text
Review this diff. Report every issue you find, including low-severity ones and ones you are
unsure about. Do not filter for importance yet — a later step will rank them.
For each finding, give: file/line, the problem, confidence (low/med/high), and severity.
```
> Sonnet 5 は「重要なものだけ」と言うと素直に絞り込み、recall が下がって見えることがある ✅。**発見段階は網羅、選別は別工程**にするのが公式の推奨文面 ✅。

**5. テスト生成（境界値まで）**

```text
Write tests for [function]. Cover happy path, empty input, boundary values, and error cases.
List the cases first as a table, then implement them. Use the repo's existing test framework.
```
> 「先に表で列挙→実装」の二段にすると抜けが減る。フレームワークは「既存に合わせて」と書くと勝手な導入を防げる。

**6. 既存コードの理解（読む順を指定）**

```text
Explain how [module] works. Start from the entry point, trace the main execution path,
then list the key data structures and external dependencies. Keep it under 200 words.
```
> 読む順番（入口→主経路→依存）を指定すると、ふわっとした説明になりにくい。語数上限で冗長化も抑制。

**7. 移行・モダナイズ**

```text
Migrate this code from [old] to [new]. Preserve behavior exactly.
Make a checklist of every change type first, then apply them file by file.
Flag anything that can't be migrated mechanically and explain why.
```
> 公式の挙げる用途「コード近代化」に直結 ✅。「先にチェックリスト→ファイル単位」で字義解釈の取りこぼしを防ぐ。

**8. パフォーマンス改善**

```text
Profile-minded review: find the top 3 performance bottlenecks in this code.
For each, give the cause, the expected impact, and a concrete fix. Rank by impact/effort.
Do not micro-optimize anything outside the top 3.
```
> 「上位3つだけ」と絞ると、字義どおり読む Sonnet 5 が脱線せずに核心へ向かう。

**9. CLAUDE.md / プロジェクト規約の作成**

```text
Read this repo and draft a CLAUDE.md: build/test commands, code style, directory map,
and "do not touch" areas. Keep it under 50 lines and only include rules you can verify
from the actual files.
```
> 「実ファイルから確認できる規則だけ」と縛ると、推測の混入を防げる（Sonnet 5 は勝手に推測しないので相性が良い）。

**10. エラーログから原因特定**

```text
Here is a stack trace and the relevant files. Find the root cause.
Walk me through your reasoning step by step, then propose the fix and how to verify it.
```
> `systematic-debugging` 的な頼み方。Sonnet 5 は自己検証ループに自分から入るので「検証手順も出して」が効く ✅。

**11. ツールを必ず使わせる（検索・実行を促す）** ✅

```text
Use your tools proactively. Before answering, search the codebase to confirm the current
behavior instead of guessing. If a fact isn't in the files, say so rather than inventing it.
```
> thinking オフ時はツールに手を伸ばしにくい。**いつ・なぜ使うかを明示**するのが公式の対処 ✅。

**12. 自動モード（人の介入を減らす）** ✅

```text
Work autonomously in "auto mode": complete the whole task without asking me to confirm
intermediate steps. Specify all assumptions up front, proceed, and only stop if a decision
is truly irreversible or you lack required access.
```
> インタラクティブなコーディングでは「自動モード＋人の往復を減らす」が公式の効率化策 ✅。

### A-2. リサーチ & 分析（13–20）

**13. 構造化リサーチ（出典必須）**

```text
Research [topic]. Return: (1) a 3-line summary, (2) key findings as bullets, each with a
source URL, (3) open questions. Mark anything you can't verify as "unverified". Be concise.
```
> 「裏が取れないものは unverified」と書くと、それっぽい穴埋めを抑えられる。Sonnet 5 の字義解釈と相性が良い。

**14. 賛否の両論整理**

```text
Give the strongest case FOR and AGAINST [proposal], in two columns. 3 points each.
Then state which side the current evidence favors and why, in 2 sentences.
```
> 対立軸を先に立てると、片寄りが減る。最後に「どちらに傾くか」を必ず1文で言わせるのがコツ。

**15. 長文の要約（粒度指定）**

```text
Summarize this document at three levels: a one-line takeaway, a 5-bullet summary,
and a 150-word executive summary. Keep numbers and named entities exact.
```
> Sonnet 5 は長さをタスクに合わせて調整する ✅。3粒度を明示すると、用途別に使い回せる。

**16. データから示唆を出す**

```text
Here is a dataset (pasted/attached). Find the 3 most decision-relevant patterns.
For each: what it is, why it matters, and one action it implies. Don't list trivia.
```
> 「意思決定に効く3つ」と用途で縛ると、当たり前の集計羅列を避けられる。

**17. 競合・比較表を作る**

```text
Compare [A], [B], [C] across: price, key features, best-fit user, and one weakness each.
Output as a markdown table. Cite a source for every price and number.
```
> 価格・数値は出典必須にするのが安全。比較表は表で出させると後工程（スライド化）が楽。

**18. 仮説出し（発散）**

```text
Brainstorm 10 hypotheses that could explain [observation]. Range from obvious to
unconventional. For each, note one cheap way to test it. Don't evaluate yet — just generate.
```
> 「評価はまだしない・生成だけ」と分けると、発散の質が上がる。Sonnet 5 は指示を分けて守る。

**19. 事実確認（ファクトチェック）**

```text
Fact-check the following claims one by one. For each: verdict (true/false/unclear),
the evidence, and a source. If you cannot find a source, say "no source found" — do not guess.
```
> 「見つからなければ no source found」と逃げ道を塞ぐ。AI 収益化ラボの誇張禁止と同じ規律。

**20. 議事録→意思決定リスト**

```text
From these meeting notes, extract: decisions made, open questions, and action items
(owner + due date). If an owner or date is missing, mark it "TBD". Output as three lists.
```
> 抜けは「TBD」と明示させると、勝手に埋めない。実務でそのまま使える定番。

### A-3. ライティング & トーン制御（21–28）

**21. トーンを温かくする** ✅

```text
Use a warm, collaborative tone. Acknowledge the user's framing before answering.
Keep it natural — no corporate filler, no over-apologizing.
```
> 公式が挙げる「温かい声」のスニペットそのまま ✅。temperature が使えない今、声はこうして言葉で指定する。

**22. 冗長さを削る** ✅

```text
Provide concise, focused responses. Skip non-essential context, and keep examples minimal.
```
> 公式の冗長対策スニペット ✅。Sonnet 5 は簡潔寄りだが、用途で固定したいときに効く。

**23. 説明しすぎを止める（肯定例で示す）** ✅

```text
Answer directly first, then add at most one short paragraph of context only if needed.
Good example: "Yes — because X. (Optional: one line of nuance.)"
```
> 「○○するな」より**良い例を見せる**ほうが効く、と公式が明言 ✅。

**24. SNS投稿の下書き（媒体トーン指定）**

```text
Draft 3 versions of a post about [topic] for [X / Instagram / LinkedIn].
Hook in the first line, no hashtags-spam, no hype words like "guaranteed" or "shocking".
Match each platform's native rhythm. Keep each under [N] characters.
```
> 誇張語を名指しで禁止（媒体規約と同じ）。長さ上限を数で指定すると守られやすい。

**25. メール返信（立場と着地を指定）**

```text
You are me replying to this email. Goal: [decline politely / push the deadline / confirm].
Keep it 4 sentences, friendly but firm. Give me two variants: shorter and warmer.
```
> ゴールと文量と「2案」を最初に固定。Sonnet 5 は指定どおり2案を分けて返す。

**26. タイトル設計（具体性・メリット）**

```text
Write 8 title options for [content]. Each must be specific (a number or concrete noun),
state a clear benefit, and avoid clickbait. Then mark your top 2 and say why in one line.
```
> 具体性・メリット明示はタイトル設計の王道。最後に「自己採点」を足すと選びやすい。

**27. 文章の校正（変更点を見せる）**

```text
Proofread this text for grammar, clarity, and flow. Keep my voice.
Show changes as a short list (before → after) plus the clean final version. Don't rewrite wholesale.
```
> 「丸ごと書き換えるな」を明示。字義どおり読むので原文の声が残る。

**28. 構成だけ先に作る（アウトライン）**

```text
Before writing, propose an outline for [piece]: sections with one-line purpose each.
Wait for my OK, then write only the approved sections.
```
> 「OK が出てから書く」で手戻りを防ぐ。design 系で公式が薦める「提案→選択→実装」の文章版。

### A-4. フロントエンド & デザイン（29–36）

**29. まず方向性を4案出させる（“AIっぽさ”回避）** ✅

```text
Before building, propose 4 distinct visual directions tailored to this brief
(each as: bg hex / accent hex / typeface, plus a one-line rationale).
Ask me to pick one, then implement only that direction.
```
> 公式の推奨そのまま ✅。temperature が無い Sonnet 5 で**毎回違う案**を出す正攻法。

**30. デフォルトの“量産型”を避ける** ✅

```text
<frontend_aesthetics>
NEVER use generic AI-generated aesthetics: overused fonts (Inter, Roboto, Arial, system),
cliched color schemes (purple gradients on white/dark), predictable layouts.
Use unique fonts, cohesive colors, and tasteful micro-interactions.
</frontend_aesthetics>
```
> 公式が示す “AI slop” 回避ディレクティブ ✅。システムプロンプトに入れて使う。

**31. 具体スペックで作らせる** ✅

```text
Design a desktop landing page for [brand].
Visual direction: [cold monochrome / warm editorial / ...]. Use a 4px corner radius
consistently. Generous margins. Headline large and uppercase, supporting copy short.
Palette stays within: [#hex, #hex, #hex]. Build with clear horizontal sections and a
centered max-width container.
```
> 「色・角丸・余白・タイポ」を具体指定すると、Sonnet 5 は precisely 従う ✅。曖昧な「クリーンに」より効く。

**32. レスポンシブ対応**

```text
Make this layout responsive. Define breakpoints for mobile (<640), tablet, and desktop.
Show me the grid behavior at each. Don't change the color system or typography.
```
> 変えてよい範囲（レイアウト）と触らない範囲（色・字）を分けて指定。

**33. コンポーネント化**

```text
Refactor this UI into reusable components. List the component tree first, name each prop
with its type, then implement. Keep accessibility (labels, roles, focus) intact.
```
> 「先にツリー→props→実装」の順で。アクセシビリティを名指しで守らせる。

**34. デザインの言語化（レビュー）**

```text
Critique this design like a senior product designer. Cover hierarchy, contrast,
spacing rhythm, and one thing that feels "off". Give 3 concrete fixes, ranked.
```
> 観点を列挙して縛ると、感想ではなく実行可能な指摘になる。

**35. マイクロインタラクション**

```text
Add subtle hover/active states using transition: all 160ms ease-out, where brightness and
border contrast shift slightly — no dramatic motion. Apply to buttons, cards, and inputs.
```
> 公式の例にある控えめなモーション指定 ✅。「全部に適用」と書いて字義解釈に対応。

**36. コピー（マイクロコピー）も同時に**

```text
While building the page, also write the microcopy: headline, subhead, 3 benefit lines,
and the CTA label. Keep it concrete and benefit-first, no hype words.
```
> UI とコピーを一度に頼むと一貫性が出る。誇張語禁止は媒体規約と共通。

### A-5. effort・thinking・出力量の制御（37–44）

**37. low effort なのに深く考えさせたい** ✅

```text
This task involves multi-step reasoning. Think carefully through the problem before responding.
```
> low/medium で under-thinking が出たときの公式スニペット ✅。まずは effort を上げるのが本筋だが、レイテンシ優先で固定したいとき用。

**38. thinking を出しすぎない（ステア）** ✅

```text
Thinking adds latency and should only be used when it will meaningfully improve answer quality,
typically for multi-step reasoning. When in doubt, respond directly.
```
> 大きなシステムプロンプトで thinking が増えがちなときの公式の抑制文 ✅。

**39. 出力を必ず構造化**

```text
Always respond in this exact structure:
## Summary (1 line)
## Details (bullets)
## Next step (1 action)
Do not deviate from these headings.
```
> 字義どおり読む Sonnet 5 は、見出しを固定すると本当に固定で返す。後工程の自動処理に最適。

**40. 長い作業の進捗報告を整える** ✅

```text
During long tasks, post a short progress update only at meaningful milestones:
what you just finished, what's next. One or two lines. No filler.
```
> 進捗報告の質が上がった Sonnet 5 でも、フォーマットを指定したいとき用 ✅。「3回ごとに要約」の足場は外してよい。

**41. スコープを最後まで縛る（字義解釈の活用）** ✅

```text
Apply this instruction to every item in the list, not just the first one.
When you finish, confirm the count you processed (e.g. "applied to 12/12").
```
> 公式が示す「スコープ明示」の実装 ✅。件数を確認させると取りこぼしが可視化される。

**42. 推測を禁止する**

```text
Do not infer requirements I didn't state. If something is ambiguous, ask one clarifying
question before proceeding instead of assuming.
```
> Sonnet 5 は元から推測しにくいが、明示するとさらに安定。曖昧時の挙動を1問確認に固定。

**43. 出力量を「量」で指定**

```text
Keep the answer to [N] words / [N] bullets. If you must cut, drop nuance before dropping
the core point.
```
> 「削るなら核心を残せ」まで言うと、要約の質が崩れにくい。

**44. 役割・文脈・タスク・止め所をまとめて渡す（高努力テンプレ）** 🔶

```text
<role>You are [role].</role>
<context>[background, constraints, what exists already]</context>
<task>[the one outcome I want]</task>
<approach>[how to proceed: plan first, then act]</approach>
<reporting>[what to show me and in what format]</reporting>
<stop_conditions>[when to stop / when to ask]</stop_conditions>
```
> 実運用で語られる Sonnet 5 向け「高努力プロンプト」の骨格 🔶（公式ガイドの原則＝先出し・スコープ・報告形式と整合）。重い依頼ほどこの枠が効く。

### A-6. 構造化抽出 & 日常の自動化（45–50）

**45. JSON で厳密抽出** ✅

```text
Extract the following fields as JSON: {name, date, amount, category}.
If a field is missing, use null. Output only valid JSON, no prose.
```
> 公式が「構造化抽出やパイプラインで Sonnet 5 は強い」と明言 ✅。「prose 無し」で後段が壊れない。

**46. 表をきれいに整える**

```text
Clean this messy table: trim whitespace, normalize dates to YYYY-MM-DD, and split the
"name (role)" column into two. Return the cleaned table and a 1-line note on what you changed.
```
> 整形ルールを箇条で渡す。変更点を1行で言わせると検証が早い。

**47. 分類タスク（ラベルを固定）**

```text
Classify each item into exactly one of: [A, B, C, Other].
Output a 2-column table (item, label). If unsure, use "Other" — never invent a new label.
```
> ラベルを閉じて「新ラベル禁止」。字義どおり読むので本当に増やさない。

**48. メール下書きの定型化**

```text
Draft a [reminder / follow-up / thank-you] email from these notes.
Tone: friendly-professional. 4 sentences max. Leave [bracketed] placeholders for anything
I need to fill in. Don't invent facts.
```
> 埋める所は `[ ]` で残させる。事実の捏造を止める一文を必ず添える。

**49. 予定・タスクの棚卸し**

```text
From this brain dump, produce a prioritized task list: each task with priority (P1-P3),
estimated effort (S/M/L), and the single next action. Group by project.
```
> 出力スキーマ（優先度・工数・次の一手）を固定すると、そのまま着手できる形で返る。

**50. 自分用チェックリスト生成**

```text
Turn this process into a reusable checklist I can follow every time.
Each step: imperative verb + the done-condition. Add a final "verify" step.
Keep it to [N] steps.
```
> 「各ステップに完了条件」「最後に検証」を必須化。再現可能な手順書になる。

---

## 4.【Part B】Claude Science プロンプト50選

### B-1. Claude Science とは（30秒で）

Claude Science は **2026年6月30日に登場した研究用の Claude** ✅。Mac / Linux のデスクトップアプリ（ベータ）として動き、**1つの司令塔エージェントが60以上のスキルと専門エージェントを束ねて**研究タスクを進めます ✅。特徴は3つ：

- **再現性が前提** ✅：図・原稿は、それを作った**コード・実行環境・会話履歴ごと**残る。引用ミスや追えない数値はバックグラウンドのレビュー役が指摘。
- **計算をまるごと面倒見る** ✅：Python / R カーネルを保持し、**1 GPU から数百 GPU（HPC・SSH・Modal）**までスケールを自動管理。
- **専門ソースに直結** ✅：UniProt / PDB / Ensembl / Reactome / ClinVar / ChEMBL / GEO など。NVIDIA BioNeMo（Evo 2 / Boltz-2 / OpenFold3）も統合。ゲノム・single-cell・プロテオミクス・構造生物学・ケモインフォマティクス向けに設定済み。

実績例 ✅：Allen Institute は約20スキルのレビュー用テンプレで「2年かかっていたレビューを大量に処理」、UCSF はバリアント解析を**約10分の1の時間**に短縮、Manifold Bio は標的の選定（表面発現・輸送・安全性の評価）に利用。

> 下の50本は、英語で貼ればそのまま研究タスクの依頼になります。⚠️印は「実データやデータベース接続が前提（＝Claude Science 環境向け）」のもの。チャットだけでも“設計の相談”には使えます。

### B-2. 文献レビュー & メタ分析（51–58）

**51. 体系的レビューのテンプレ化** ✅

```text
Build a reusable "computational review" skill: given a paper PDF, extract the research
question, methods, sample size, key results with effect sizes, and limitations into a fixed
schema. I will run it across hundreds of papers, so keep the output strictly structured.
```
> Allen Institute が約20スキルのレビュー用テンプレで大量処理した実例に対応 ✅。「固定スキーマ」で横展開しやすくする。

**52. 大量論文のスクリーニング**

```text
Screen these [N] abstracts for a meta-analysis on [topic]. For each: include/exclude with a
one-line reason against my criteria: [population, intervention, outcome, study type].
Output a table; flag borderline cases for my review.
```
> 採否の根拠を1行で残させると、後で人が確認できる。境界例は flag。

**53. 引用の裏取り（再現性レビュー役）** ✅

```text
Check every citation in this draft: does the cited source actually support the claim?
Flag incorrect citations and any number that can't be traced to a source.
```
> Claude Science のバックグラウンドレビュー役（引用ミス・追えない数値を指摘）を明示的に呼ぶ ✅。

**54. 先行研究マップ**

```text
Map the literature on [topic]: cluster the main approaches, name the seminal papers in each
cluster, and identify what's still contested. Output as a short outline with citations.
```
> クラスタ→代表論文→未解決、の順で。レビュー論文の骨格づくりに。

**55. 手法の比較表**

```text
Compare the main methods for [task] (e.g. [method A], [B], [C]) across: assumptions,
input data needed, compute cost, and known failure modes. Cite a source per cell where possible.
```
> 手法選定の判断材料を表で。各セルに出典を求めるとレビューに耐える。

**56. 研究ギャップの抽出**

```text
From these papers, list the explicit "future work" / limitations the authors mention.
Group them, and propose 3 concrete, testable research questions that address the biggest gap.
```
> 著者自身が書いた限界を起点にすると、地に足のついた問いになる。

**57. 平易な要約（非専門家向け）**

```text
Summarize this paper for a non-specialist colleague: the question, what they did, what they
found, and why it matters — in 150 words, no jargon. Then list 3 terms they should know.
```
> 「使い方は初心者基準」を研究文脈にも適用。専門外の同僚への共有に。

**58. 抄録ドラフト**

```text
Draft a 250-word structured abstract (Background / Methods / Results / Conclusion) from this
analysis. Keep all numbers exact and traceable to the results. Mark any value I still need to fill.
```
> 数値は厳密・追跡可能に。未確定は印を残させて捏造を防ぐ。

### B-3. ゲノミクス & single-cell（59–66）

**59. single-cell RNA-seq の標準解析** ✅ ⚠️

```text
Run a standard single-cell RNA-seq workflow on this dataset: QC and filtering, normalization,
clustering, and UMAP. Then identify cluster marker genes and propose likely cell-type labels.
Show the code and the figures together, and flag any QC concern.
```
> 公式の実ユースケース（数百万細胞のクラスタリング・表面マーカー同定）に直結 ✅。⚠️ 実データ前提。

**60. 細胞タイプの同定**

```text
Given these cluster marker genes, propose cell-type annotations with confidence levels.
For each call, cite the canonical markers you relied on and note alternative interpretations.
```
> 根拠マーカーと別解釈を併記させると、過信を避けられる。

**61. 差次発現（DE）解析** ⚠️

```text
Compute differential expression between [condition A] and [condition B] in this dataset.
Report the top genes with log fold-change and adjusted p-values, and a volcano plot.
State the test and multiple-testing correction you used.
```
> 検定法・多重比較補正を明示させるのが再現性の肝。

**62. 系統樹・進化解析** ✅ ⚠️

```text
Align orthologs of [gene] across [species set], infer a maximum-likelihood tree, and map
functionally important residues onto it. Show the alignment, the tree, and the method/params.
```
> 公式が挙げる系統・進化解析の実ワークフロー ✅。手法とパラメータを必ず残させる。

**63. 公共データの取得＆統合（GEO 等）** ✅ ⚠️

```text
Pull dataset [GEO accession] from GEO, load it, and reconcile its metadata with my sample
sheet. List any mismatches before we analyze, and propose how to harmonize them.
```
> GEO は統合済みソースの1つ ✅。解析前にメタデータ不整合を洗い出すのが事故防止。

**64. 変異の解釈（ClinVar 連携）** ✅ ⚠️

```text
For this list of germline variants, annotate clinical significance using ClinVar, flag
likely-pathogenic ones, and summarize the affected genes/pathways. Cite the ClinVar entries.
```
> UCSF が生殖細胞系列バリアント解析を約1/10時間に短縮した文脈 ✅。ClinVar は統合ソース ✅。

**65. コンタミ検出** ✅ ⚠️

```text
Screen this bulk sequencing dataset for contamination (e.g. lab-acquired viral sequences).
Report suspected contaminants, the evidence (read counts / coverage), and affected samples.
```
> 公式の実例「バルク配列のラボ由来ウイルス汚染の検出」に対応 ✅。

**66. 機能エンリッチメント**

```text
Run pathway/GO enrichment on this gene list. Report significant terms with adjusted p-values,
collapse redundant terms, and summarize the biology in 3 sentences. Note the background set used.
```
> 冗長な term をまとめさせ、最後に生物学的解釈を一言。背景集合の明示も忘れず。

### B-4. タンパク質 & 構造生物学（67–73）

**67. 構造の取得と可視化（PDB / 予測構造）** ✅ ⚠️

```text
Pull the predicted structure for [protein], render it in 3D, and highlight the [domain/site].
Then overlay the known clinical variants and tell me which sit in functional regions.
```
> 公式の実例（予測構造を引き、臨床バリアントを可視化）に直結 ✅。Claude Science は3D構造をネイティブ表示 ✅。

**68. 構造予測（OpenFold3 / Boltz-2）** ✅ ⚠️

```text
Predict the structure of this sequence using the available folding model (e.g. OpenFold3),
report confidence (pLDDT / PAE), and flag low-confidence regions I should treat cautiously.
```
> BioNeMo 経由で OpenFold3 / Boltz-2 が統合 ✅。信頼度の低い領域を明示させる。

**69. 変異の構造的影響**

```text
For mutation [X→Y] in [protein], assess the likely structural impact: is it buried or surface,
near the active site, or at an interface? Explain the reasoning and your confidence.
```
> 「埋もれ/表面/活性部位/界面」と観点を固定すると、解釈が具体になる。

**70. ドッキング/相互作用の設計相談** ⚠️

```text
I want to study the interaction between [protein] and [ligand/partner]. Propose a workflow:
which tools, what inputs, what controls, and what could go wrong. Don't run it yet — design it.
```
> 「まだ走らせない・設計だけ」で計画を固めてから実行。計算資源の無駄を防ぐ。

**71. 配列アラインメントの解釈** ✅ ⚠️

```text
Align these homologous sequences, render the alignment, and identify conserved functional
residues. Tell me which positions are most constrained and what that implies functionally.
```
> アラインメントのネイティブ表示 ✅。保存残基→機能的含意まで一気に。

**72. UniProt からの注釈統合（UniProt）** ✅ ⚠️

```text
For this protein list, pull UniProt annotations (function, domains, PTMs, subcellular
location) and build a tidy table. Flag entries with sparse or conflicting annotations.
```
> UniProt は統合ソース ✅。注釈が薄い/矛盾するエントリを flag させる。

**73. 標的の選定（創薬の上流）** ✅ ⚠️

```text
Help nominate candidate targets for [disease/indication]: assess surface expression,
trafficking, and safety liabilities for each, and rank them with the evidence behind each call.
```
> Manifold Bio の実例（表面発現・輸送・安全性で標的選定）に対応 ✅。

### B-5. ケモインフォマティクス & 創薬（74–80）

**74. 生物活性データの探索（ChEMBL）** ✅ ⚠️

```text
Search ChEMBL for compounds active against [target], pull their bioactivity data, and
summarize the SAR trends. Output a table (compound, activity, assay) and a 3-line takeaway.
```
> ChEMBL は統合ソース ✅。公式の実例「生物活性データ検索→物性計算→構造スケッチ」に対応 ✅。

**75. 物性の計算**

```text
For these SMILES, compute key physicochemical properties (MW, logP, HBD/HBA, TPSA, rotatable
bonds) and flag any that violate Lipinski's rule of five. Return a sortable table.
```
> 創薬の定番スクリーニング。閾値違反を flag させてふるい分け。

**76. 構造のスケッチ＆改変** ✅ ⚠️

```text
Start from this scaffold (SMILES). Propose 10 analogs that improve [property] while keeping
[constraint]. Sketch each, note the rationale, and predict the property change.
```
> 公式の「構造スケッチ・改良」に対応 ✅。改変理由と予測を必ず添えさせる。

**77. 類似化合物の検索**

```text
Find compounds structurally similar to [query SMILES] (Tanimoto > [0.7]). Cluster the hits,
and for each cluster note the shared scaffold and any known activity.
```
> 類似度閾値を数で指定。クラスタごとに共通骨格を言わせると見通しが良い。

**78. ADMET の当たり付け**

```text
Give an early ADMET read on these candidates: solubility, permeability, likely metabolic
soft spots, and any structural alerts. Mark these as predictions, not measurements.
```
> 「予測であって測定ではない」と必ず明示させ、過信を防ぐ。

**79. 合成のしやすさ**

```text
Rank these molecules by synthetic accessibility and outline a plausible route for the top 2.
Flag any step that's likely low-yield or needs unusual reagents.
```
> 合成容易性で並べ替え、上位だけ経路を出す。脱線を防ぐ「上位N」指定。

**80. ライブラリ設計の相談** ⚠️

```text
Design a focused screening library for [target/scaffold]: size [N], diversity vs. focus
trade-off, and the filters to apply. Explain the design choices before generating anything.
```
> 生成前に設計意図を言語化。研究の意思決定を残す。

### B-6. データ解析・統計・再現性（81–88）

**81. 解析計画を先に立てる** ✅

```text
Before touching the data, write an analysis plan for [question]: the variables, the model,
the assumptions to check, and the figures we'll produce. I'll approve it, then you run it.
```
> 「計画→承認→実行」で再現性と手戻り防止。Sonnet 5 の「先出し」原則とも一致 ✅。

**82. 統計手法の選定**

```text
Recommend the right statistical test for this design: [describe data + question].
Explain why, list the assumptions, and how to check each. Suggest a fallback if assumptions fail.
```
> 仮定とその検証法、ダメな時の代替まで。やみくもな検定を避ける。

**83. 再現可能なノートブック化** ✅ ⚠️

```text
Turn this analysis into a clean, reproducible notebook: ordered cells, fixed random seeds,
pinned package versions, and a short markdown note before each step explaining what and why.
```
> Claude Science は「コード・環境・履歴ごと」残すのが前提 ✅。seed 固定・版固定を明示。

**84. 結果の健全性チェック**

```text
Sanity-check these results: do the magnitudes make sense, are there look-elsewhere or
multiple-comparison issues, and is any effect driven by outliers? List concerns, then fixes.
```
> 「規模感・多重比較・外れ値」を観点固定。結論を出す前のガード。

**85. バッチ効果の補正** ⚠️

```text
Check this dataset for batch effects (visualize before/after), and if present, correct them
with [method]. Show that biological signal is preserved, not erased. State what you assumed.
```
> 「生物学的シグナルが消えていないこと」を示させるのが要点。

**86. 大規模計算のスケール管理** ✅ ⚠️

```text
This job needs more compute. Scale it across [my HPC over SSH / Modal], manage the batch
submission, and report runtime and cost. Tell me the resource plan before launching.
```
> 1 GPU→数百、HPC/Modal を自動管理する公式機能を呼ぶ ✅。実行前に資源計画を確認。

**87. エラー・例外の調査**

```text
This analysis crashed with [error]. Diagnose the root cause from the code and data, propose
the fix, and add a guard so it fails loudly next time instead of silently producing wrong output.
```
> 「次は静かに誤らず大きく失敗するように」＝サイレント失敗の防止を組み込む。

**88. 解析の分岐・巻き戻し** ✅

```text
Fork this analysis: keep the current version, and try an alternative [normalization/model].
Compare the two side by side, and let me revert if the original is better.
```
> Claude Science は分岐・巻き戻しが前提 ✅。安全に別案を試せる。

### B-7. 図表・原稿・ラボ運用の自動化（89–100）

**89. 出版品質の図** ✅ ⚠️

```text
Generate a publication-quality figure from this data: [type]. Follow [journal] style
(font sizes, panel labels A/B/C, colorblind-safe palette). Keep the code linked to the figure
so I can tweak it later.
```
> 公式の「生データ→出版品質の図を1セッションで」に対応 ✅。図とコードを連結。

**90. 図の手直し（コード連結を活用）** ✅

```text
Adjust panel B: log-scale the y-axis, add error bars (SEM), and increase the font to [N]pt.
Regenerate from the linked code and show me the diff in the plotting code.
```
> Claude Science は code-linked figure で後から編集できる ✅。プロットコードの差分も確認。

**91. 表の清書（出版用）**

```text
Format this results table for publication: significant digits consistent, units in headers,
and a footnote defining every abbreviation. Output both a rendered table and the source.
```
> 有効数字・単位・略語注を整える。レンダリングとソースの両方を出させる。

**92. メソッド節のドラフト**

```text
Draft the Methods section for this analysis: software and versions, parameters, statistical
tests, and data sources — enough that someone could reproduce it. Pull exact versions from
the environment, don't guess.
```
> 「環境から正確な版を取る・推測しない」で再現性のある Methods に ✅。

**93. 図の説明文（キャプション）**

```text
Write a caption for each figure: what's shown, the n, the test, and the key takeaway in the
last sentence. Keep numbers exact and consistent with the figure.
```
> n・検定・要点を必須要素に。図と数値の食い違いを防ぐ。

**94. 査読への返信**

```text
Help me respond to these reviewer comments. For each: restate the concern, our response, and
the exact change made (with line/section). Keep the tone professional and non-defensive.
```
> 懸念→返答→変更箇所、の3点セット。冷静なトーンを指定。

**95. ラボノート（ELN）への記録** 🔶 ⚠️

```text
Log today's analysis to my electronic lab notebook: objective, what I ran, key results, and
next steps. Link the artifacts (code, figures) so the entry is self-contained.
```
> Claude Science は ELN/ラボツールに接続 🔶。成果物リンクで自己完結のエントリに。

**96. プロトコルの文書化**

```text
Turn this wet-lab procedure into a step-by-step protocol: reagents with concentrations,
timings, and critical steps marked. Add a troubleshooting table for the 3 most common failures.
```
> 試薬濃度・時間・要注意ステップを構造化。トラブル表まで付ける。

**97. クローニング設計の確認** ✅ ⚠️

```text
Review this cloning plan: check the primers, restriction sites, reading frame, and junctions.
Flag anything likely to fail and suggest a fix. Show the predicted final construct.
```
> 公式の実例「複雑なクローニング・配列解析」に対応 ✅。失敗しそうな点を先に潰す。

**98. 適応症ドシエの組み立て** ✅ ⚠️

```text
Build an indication dossier for [target/disease]: biology, target rationale, competitive
landscape, and key risks. Cite sources for every claim and mark anything speculative.
```
> 公式の実例「適応症ドシエの構築」に対応 ✅。主張ごとに出典、推測は印。

**99. カスタムスキル/コネクタの設計** ✅ ⚠️

```text
I run [analysis] repeatedly. Help me package it as a reusable skill: define the inputs,
the fixed steps, the output schema, and where it connects to [database/tool]. Keep it composable.
```
> Claude Science は「再利用スキルとカスタムコネクタで拡張する」前提 ✅。横展開できる形に。

**100. 研究プロジェクトの司令塔化** 🔶 ⚠️

```text
Act as the coordinator for this project. Break [goal] into sub-tasks (literature, data prep,
analysis, figures), tell me which specialist skill/agent handles each, and track what's done
vs. pending. Surface blockers early.
```
> 60+スキル/専門エージェントを束ねる司令塔モデル 🔶。プロジェクト全体の進行管理に。

---

## 5. もう一歩：プロンプトを“束ねる”（multi-agent / advisor / skills）

100本を「単発の頼み方」で終わらせず、**仕組み化**したい人向けの一歩。いずれも開発者向けなので、本筋（コピペで使う）から外れて構いません。

- **マルチエージェント（managed multi-agent・ベータ）** 🔶：1つの司令塔（coordinator）が複数の専門エージェントに仕事を振り、結果をまとめる。公式クックブックの roadtrip_planner は **Sonnet 5 のプランナー＋Opus 4.8 のレビュー役**という構成で、各エージェントは自分のモデル・システムプロンプト・ツール・スキルを持つ ✅。役割分担（並列／専門化／難所だけ上位モデルに委譲）が肝。
- **advisor ツール（ベータ）** 🔶：速い実行モデル（例 Sonnet）が、要所だけ上位モデル（例 Opus 4.8）に作戦を相談する。**「ほぼ全部は安いモデル、計画だけ賢いモデル」**でコストと品質を両取りする発想 ✅。長い自律タスク向け。
- **Agent Skills（claude-api スキル等）** ✅：`SKILL.md` に手順を書き、必要な時だけ読み込む（progressive disclosure）。Anthropic 提供の xlsx / pptx / docx / pdf スキルを API から呼べる ✅。`claude-api` スキルは Claude Code に同梱され、モデル移行（`/claude-api migrate ... claude-opus-4-8`）まで自動化する ✅。
- **Claude Desktop（Linux ベータ）** 🔶：Chat / Cowork / Code の3タブが Linux でも使える。並列セッション・差分レビュー・統合ターミナル/エディタ・ライブプレビュー付き。Computer Use と音声入力は Linux 版では未対応 ✅。

> ねらい：単発プロンプト（この100本）→ スキルで再利用 → 複数エージェントで束ねる、と段階を上げると「頼む」から「仕組みで回す」に変わる。Claude Science 自体がこの“束ねる”を研究向けに製品化したもの。

---

## 6. prompts.json（一括コピー用）

全100本は同じフォルダの [`prompts.json`](./prompts.json) に機械可読でまとめてあります。`id` / `part`（A=Sonnet 5, B=Claude Science）/ `category` / `title_ja` / `prompt_en` / `note_ja` / `confidence` のキー構成。スプレッドシートやスクリプトに流し込んで使えます。

---

## 7. 出典

- 公式：Prompting Claude Sonnet 5 — https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5
- 公式：Claude Sonnet 5 発表 — https://www.anthropic.com/news/claude-sonnet-5
- 公式：Claude for Science（製品ページ）— https://claude.com/product/claude-science
- 公式：Claude Science / AI Workbench 発表 — https://www.anthropic.com/news/claude-science-ai-workbench
- 公式：Advisor tool — https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool
- 公式：Multi-agent sessions（Managed Agents）— https://platform.claude.com/docs/en/managed-agents/multi-agent
- 公式：Claude API skill — https://platform.claude.com/docs/en/agents-and-tools/agent-skills/claude-api-skill
- 公式：Claude Desktop on Linux — https://code.claude.com/docs/en/desktop-linux
- 公式：roadtrip_planner クックブック — https://github.com/anthropics/claude-cookbooks/tree/main/managed_agents/roadtrip_planner

## 8. 未確認・注意事項

- ⚠️ プロンプトの「効き」は素材・タスク・設定で変わります。公式も「自分のワークロードで評価して」と繰り返し述べています。本資料の100本は**出発点のテンプレ**で、最適値はあなたの評価で詰めてください。
- 🔶 ベータ機能（Claude Science、Managed Agents のマルチエージェント、advisor ツール、Linux デスクトップ）は仕様変更があり得ます。最新は各公式で確認を。
- ⚠️ Part B の ⚠️ 印プロンプトは、実データやデータベース接続（Claude Science 環境）が前提です。チャット単体では「設計の相談」までになります。
- ⚠️ 「高努力プロンプト（#44）」の `<role>/<context>/...` という具体タグ名は、X 等で語られる実運用知見であり 🔶、公式ガイドの“原則”（先出し・スコープ明示・報告形式の指定）とは整合しますが、公式が定めた決まったタグ名ではありません。骨格の例として捉えてください。
- ⚠️ 数値・日付・価格（リリース日 2026-06-30、導入価格 \$2/\$10・標準 \$3/\$15、トークン約1.0〜1.35倍 等）は上記公式ページ時点の値です。最終確認は公式で。
- 本資料は非公式まとめで、Anthropic 公式とは無関係です。
