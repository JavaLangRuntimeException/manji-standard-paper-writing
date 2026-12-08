---
name: writing-principles-orchestrator
description: Orchestrator skill for cross-cutting writing checks - dispatches the writing-principles checker subagent (this file is the rulebook it loads at startup) and routes fixes to the section-writer subagents; the main conversation neither checks nor edits prose itself. Cross-cutting English academic writing principles that must be applied across EVERY section of a paper. This is a companion skill — use it in addition to section-specific skills (abstract-orchestrator, introduction-orchestrator, etc.) whenever the user is writing ANY part of an academic paper. Triggers on any paper-writing request in English, plus explicit mentions of "proofread", "polish", "check my writing", "grammar", "wording", "英文校正", "推敲", "文章チェック". This skill enforces: (1) replacing vague superlatives ("highest", "best") with comparatives when the comparison set is implicit, (2) precise interpretation of cited works, (3) explaining unfamiliar technical terms, (4) preserving the main claim when editing, and (5) balancing redundancy against reviewer-navigation needs.
---

# Academic Paper Writing Principles (Cross-cutting)

論文執筆の全章に共通する英文スタイル・論理の原則集。

**このSkillは他の章skill（abstract-orchestrator 等）と併用**してください。

## この skill の役目(オーケストレーション)

この skill はメイン会話で動く横断原則チェックのオーケストレーター。**メイン会話は検査も修正もしない**:

1. **チェック** → `writing-principles` subagent(チェッカー)にスコープ(ファイル/章、通常 or 投稿前 mechanical pass)を Agent tool で dispatch する。チェッカーは起動時にこの SKILL.md を読み込む
2. **修正反映** → 所見は該当章のライター subagent(`abstract`〜`conclusion`)へ
3. **外部知識が要る判定** → `paper-researcher` へ
4. フルパイプラインは `/paper-orchestrator` へ

### 付属資料(このフォルダ)

- `submission-checklist.md` — 論文セルフチェックシート r2。投稿先の分岐(§A。ISMAR / IEEE VR / TVCG は【TVCG/VR】側)、3 行クレーム(Phase 0)、タイトルと Abstract(Phase 1)、構造・冗長性の 12 型(Phase 2)、数値の検証・統計(Phase 3)、表現(Phase 4)、査読者視点と提出前の機械的検査(Phase 5)。ライターは担当章に関わる Phase を、チェッカーは投稿前パスで Phase 5.6 を当てる。本 SKILL.md の原則と衝突したら本 SKILL.md を優先する
- `figure-guidelines.md` — TVCG / HCI 系の図の規範(フォント、軸、色、サイズ、解像度、統計プロット、キャプション、アクセシビリティ、禁止事項、投稿前チェックリスト)。図・キャプションを書く・直すときに読む

以下は横断原則の本体(チェッカーと全ライターの規範)。

---

## 原則1: 曖昧な最上級を避ける

### ❌ Anti-pattern: "highest", "best", "greatest" を無限定で使う

```
BAD:
"<手法X> provides the highest <指標A> but also causes the greatest 
<副作用B>."
```

問題：「何の中で最も〜なのか」が不明瞭。全ての既存手法の中？本研究で比較した範囲の中？

### ✅ 解決策1: 比較級にする

```
GOOD:
"<手法X> provides higher <指標A> but also causes greater <副作用B>."
```

### ✅ 解決策2: 比較対象を明示

```
GOOD:
"Among <method1>, <method2>, and <method3>, <method1> provided 
the highest <指標A>."
```

### ルール

- 比較対象が暗黙的 → 比較級（higher, greater, more）
- 比較対象を明示可能 → "highest among X, Y, Z"
- **単なる称賛** → "strong", "substantial" 等の絶対表現

### grep で発見すべきパターン

- `the highest` / `the best` / `the greatest`
- `最も〜` (日本語ドラフトから訳すとき)
- 形容詞のsuperlativeで比較対象の明示がないもの

---

## 原則2: 引用の正確な解釈

### ❌ Anti-pattern: 先行研究を自分の論旨に都合よく誤読

```
BAD:
"This finding contrasts with the previous study~\cite{A}, which 
demonstrated that <推測で書いた内容>."
```

記憶ベースで引用を書くと、実際の先行研究の主張と乖離することがよくある。
例えば "enhanced" と書くべきところを "reduced" と書いてしまう、
あるいは対照的でない結果を "contrasts with" と書いてしまう等。

### ✅ 解決策: 引用元の主張を確認してから書く

```
GOOD:
"This finding is consistent with the previous work~\cite{A}, which 
showed that <[A] が実際に示したこと>.
Our results further suggest that, <本研究の条件下では>, such 
<[A] の効果> can also <追加的な影響>."
```

### 引用動詞の使い分け

| 動詞 | 意味 | 使うとき |
|------|------|---------|
| "consistent with" | 整合的 | 本研究の結果が既存研究を支持・補強 |
| "contrasts with" | 対照的 | **本当に**反対の結果・主張がある |
| "extends" | 拡張 | 既存研究の範囲を拡げる |
| "builds on" | 基盤 | 既存研究を土台として新しい層を作る |
| "differs from" | 異なる | 手法や対象が違うだけで対立はしない |
| "complements" | 相補的 | 異なる側面を埋める |

### 実行時チェック

引用を入れる前に自問：
- [ ] その論文のAbstractを読んだか？
- [ ] 主張の方向（enhance か reduce か、増か減か）を正確に把握しているか？
- [ ] "contrasts" と書く前に、本当に対照的か？単に異なるだけではないか？

### 起きやすいズレ（本文との照合で実際に見つかった型）

向きの取り違えのような大きな誤りがなくても、次のズレは起きやすい。引用文を書いた後、論文の該当箇所と 1 つずつ照らす。

- **結果の一部だけを書く**: 交互作用が 3 つの指標で有意なのに、1 つだけを挙げる
- **効果がなかった条件を落とす**: 「3 つの領域で選好が異なった」と書くが、論文では 1 つの領域に明確な選好がない
- **指標名を言い換える**: 論文の "information disclosure tendency" を "disclosure intention" と書く。尺度や指標は論文の語をそのまま使う
- **論文にない形容を足す**: "scripted"、"animated" など、本文にない語で手続きや刺激を描写する
- **適用範囲を広げる**: 論文が「ある処理を条件 B に適用しなかった」と書いているのは 2 つの処理についてだけなのに、3 つ目も同じだと書く
- **abstract にない細部を書く**: 本文を読んでいないのに、参加者数以外の細部（媒体、非有意の結果）を書く

---

## 原則3: 専門用語を裸で使わない

### ❌ Anti-pattern: 引用元の用語を説明なしに持ち込む

```
BAD:
"...introducing load reduction measures such as the <引用先の固有名> 
proposed by <Author>~\cite{...}..."
```

読者が原著を読んでいないと、"<固有名>" が何をするものか分からない。

### ✅ 解決策: 用語を機能的に言い換え or 簡潔な説明を付ける

```
GOOD (機能で言い換え):
"...approaches that <目的を達成する機能的記述 (e.g., partially 
replicating the target's <特徴>)>~\cite{...}"
```

```
GOOD (用語 + 簡潔な説明):
"...the <固有名> (<1フレーズの機能説明>) proposed by <Author>~\cite{...}..."
```

### ルール

- 引用論文の用語を使うとき → 初出で1フレーズの機能説明をセット
- 複数の論文で異なる呼称がある概念 → 自分の論文で使う呼称を決めて一貫させる

---

## 原則4: 編集時にメインクレームを失わない

### ❌ Anti-pattern: 細部の修正に気を取られて主張が変わる

文章を書き直す過程で、もともと言いたかった主張（例：「AはBを高めるが同時にCを増やす」）が
書き換え後に別の主張（例：「Aの重要性」）に変わってしまうことがある。
特に協働者からのコメントを取り込む際に発生しやすい。

### ✅ 解決策: 編集前に主張を文書化

1. 編集前に「この段落/文で言いたい主張」を1文にまとめる
2. 編集後、改めて書いた文を読んで、その主張が残っているか確認
3. ズレていたら、細部表現は捨てて主張を優先

### 実行時の手順

文章を修正する前に：
```
この文章で主張したいこと:
「A と一致する特徴はXを高める一方で、同時にYも増加させる」

主張の骨格:
- 効果: X ↑
- 副作用: Y ↑
- スコープ: 特定の条件下で
```

これを書き留めてから編集することで、主張ぶれを防ぐ。

---

## 原則5: 冗長性と査読者ナビゲーションのバランス

### ジレンマ

査読者は論文を上から下まで読むとは限らず、Design Implications や Conclusion だけを読むこともある。
そのため、**冗長でも重要な情報は再掲する**ことで、査読者が拾い読みしても理解できるようにする。

一方、同一段落内の繰り返しや、直前に書いたことの再掲は「冗長」として削除するべき。

### 判断基準

**冗長でも残す**ケース：
- 離れたsection間の参照（例：手法章の条件定義をResults章で再掲）
- 査読者が拾い読みする可能性が高い箇所（Design Implications、Conclusion）
- 強調したいキーフレーズ

**冗長なら削る**ケース：
- 同一段落内での即時的な繰り返し
- すでに直前の段落で明示した前提
- 読者の作業記憶で保持できるスコープ

### 実行時のガイド

- セクション冒頭と末尾は、**冗長でも要約を置く**（査読者は途中から読むかもしれない）
- セクション中盤は、**冗長を削って流れを優先**

---

## 原則6: 比較級には必ず比較対象を

### ❌ Anti-pattern: 浮いた比較級

```
BAD:
"<条件A> produced higher <従属変数>."
```

### ✅ 解決策: "than X" を必ず付ける

```
GOOD:
"<条件A> produced higher <従属変数> than <条件B>."
```

比較対象が文脈で強く暗黙なら省略可だが、特に Results 章では徹底する。

---

## 原則7: 研究分野の専門用語を混同しない

同じ領域で似た用語があり、包含関係や意味が異なる場合、**論文内で一貫して使う**。

### 型の例

```
上位概念 X
├── 下位概念 X-a
├── 下位概念 X-b
└── 下位概念 X-c
```

- Abstract/Introで「X」全体の効果を主張したなら、Discussionで「X-a」に限定した話にすり替えない
- 論文全体で、同じ現象に対して複数の用語を混在させない（最初に決めて統一）

### よく混同されがちなペア（分野問わず）

- 客観的測定値 vs 主観的申告
- システム側の性質 vs ユーザー側の感覚
- 状態（state）vs 特性（trait）
- 短期効果 vs 長期効果

論文内で用語を選ぶとき、**自分の研究領域のreviewer/senior researcherが使う区別** を確認してから統一。

---

## 原則8: "suggest" vs "demonstrate" vs "show" vs "prove"

断定の度合いで使い分ける：

| 動詞 | 強さ | 使う場面 |
|------|------|---------|
| "prove" | 最強 | 数学的証明のみ。実験研究では基本使わない |
| "demonstrate" | 強 | 統計的に有意＆effect size大＆replication済 |
| "show" | 中 | 統計的に有意 |
| "suggest" | 弱 | 傾向あり、有意でないか、メカニズム仮説 |
| "indicate" | 中弱 | データが示唆する程度 |

Discussion のメカニズム説明では "suggest"、Results の主効果報告では "show" が基本。

---

## 原則9: 受動態と能動態の使い分け

多くの国際学会（HCI系、VR系、ACM/IEEE系）では **能動態（We ...） を優先** する傾向：

```
✅ GOOD (能動態):
"We conducted a within-subjects experiment..."
"We found that..."
"We argue that..."

❌ AVOID (無駄な受動態):
"A within-subjects experiment was conducted..."
"It was found that..."
```

ただし以下のケースでは受動態が自然：
- 実験参加者の操作（"Participants were asked to...", "The apparatus was calibrated...")
- 測定値を主語にする場合（"<従属変数> was measured using...")

---

## 原則10: "However" / "Therefore" を濫用しない

```
BAD (過度な接続詞):
"The result was significant. However, the effect size was small. 
Therefore, we need more data. However, we also need..."
```

- **However** は**1段落に1回まで**。文章の重要な転換点に使う。
- **Therefore** は論理的帰結が明確なときのみ。感覚的な「だから」には使わない。

代替案：
- "However" → "Yet", "Still", "Nonetheless", または単に新しい文で対比
- "Therefore" → "This suggests", "As a result", "Consequently"

---

---

## 原則11: 先行研究の知見を書くときは attribution を明示する

### ❌ Anti-pattern: 浮いた事実、誰の発見かが不明瞭

```
BAD:
"Imitating another's posture enhances the sense of embodiment."
```

読者は「これは本研究の主張？それとも既存知見？」と迷う。
引用だけ付いていても、誰が・どこで示したかが埋没する。

### ✅ 解決策: 出典を文の主語または節にする

```
GOOD:
"Schultz et al.~\cite{...} showed in their study that imitating 
another's posture enhances the sense of embodiment."
```

または：

```
GOOD:
"Prior work has demonstrated that imitating another's posture 
enhances the sense of embodiment~\cite{...}. In their study, 
participants <具体的な条件> reported <結果>."
```

### ルール

- Related Work / Discussion で既存知見を述べるとき → 著者名を主語にする、または "in their study"
  のような句を入れて attribution を明示
- 特に「先行研究はXを示した」と自分の発見のように書き始めてしまう文はreviewerに指摘される
- 引用だけ `\cite{...}` を末尾に置く形式は、どの情報がどこから来たかを曖昧にする

---

## 原則12: ドメイン環境（VR / AR / 実環境）は常に明示する

### ❌ Anti-pattern: 環境の曖昧さ

```
BAD:
"When users move their body, a strong sense of embodiment emerges."
```

これは VR 環境の話なのか、実世界のmotion studyの話なのか、ウェアラブル機器の話なのか不明。

### ✅ 解決策: 初出で環境を明示

```
GOOD:
"In VR, when users move their body with a tracked HMD, a strong 
sense of embodiment emerges."
```

### ルール

- 論文のドメインが VR / AR / MR / 実環境シミュレーター等のいずれかである場合、
  **現象を記述する文の初出では必ず環境名を含める**
- 以降の文は文脈で省略可だが、章が変わる（Related Work → Method など）ときは再掲
- 特に Related Work では「この知見は VR 内のものか、実世界の心理学研究か」を常に明示

---

## 原則13: Section / Subsection の冒頭にはブリッジ文を置く

### ❌ Anti-pattern: 突然の箇条書き / 技術詳細

```
BAD:
\subsection{Gestures}
\begin{itemize}
  \item Walking
  \item Swinging
  \item Rowing
\end{itemize}
```

読者は「なぜこの3つ？」「何のために読むのか」が分からない。

### ✅ 解決策: 1文で繋ぐ

```
GOOD:
\subsection{Gestures}
To cover a range of locomotion styles from <軸1> to <軸2>, we 
selected three gestures: walking, swinging, and rowing.
\begin{itemize}
  \item Walking ...
```

### ルール

- **section / subsection / paragraph の冒頭は "なぜこの節を読むのか" を1文で示す**
- 箇条書き、表、図の直前には常に1文の導入を置く
- 新しい章の最初の段落は、前章からの連続性と本章の目的を繋ぐ

---

## 原則14: Figure は新情報を持たなければ削除/再設計

### ❌ Anti-pattern: 本文と同じ情報の図

```
BAD:
(本文に「3つの条件 C1, C2, C3 を比較」と書いてあり、
 図にも「C1, C2, C3」の箱が3つ並んでいるだけ)
```

### ✅ ルール

- Figure はその caption を読んだだけで「この図から何が分かるか」が明確になるべき
- 本文で既に述べた関係の再掲のみの図は削除 or 情報を足す
- System overview 図であれば、本文で言及しない要素（hardware配置、信号フロー、寸法）を含める

### 図表の役割と密度

- **装飾的なイラストは情報にならない**。参加者フローは、募集・参加・理由別の除外・条件別の最終人数を数字で示す標準的なフロー図にする
- **本文と同じ内容の表は削る**。条件の説明を表で繰り返すより、条件間で何が違うかの対照表や、各条件の実際の出力例のほうが情報が増える
- **1 枚に詰め込まない**。条件数 × 指標数 × 個票 × 有意差の括弧を重ねた図は読めない。本文の図は主要指標に絞り、残りは補足資料へ回す
- **図は検定した仮説そのものを描く**。交互作用が主結果なら、交互作用が見える形（横軸に一方の要因、線にもう一方）にする。「括弧は仮説の検定そのものではない」という注記が要る図は、形を変える
- **キャプションは単独で読める**ように書く。略語を展開し、何を比べた図で何が読み取れるかを書く。図の説明文（代替テキスト）を求める投稿先では、図の種類・軸・主な傾向を書く
- **点と誤差棒が何かを、全図のキャプションで同じ言い方で書く**。モデルの推定値か生の平均か、区間は補正前か補正後か。図ごとに言い方が変わると、同じ区間なのか読者が判断できない。「グラフが分かりにくい」という査読は、多くがここと軸の表記から来る
- **軸ラベルに尺度の範囲と向きを書く**。"<指標> (1–7)" のように範囲を付け、差を描く図では軸の両端に "<A> higher" / "<B> higher" を置き、0 の線を引く。主張が差（条件間の差、効果の大きさ）なら、2 本の棒を並べるより、差そのものと区間を描いた図（forest plot 型）のほうが、主張と図の対応が直接になる
- **色と形を二重に使い、同じ条件は全図で同じ色と形にする**。色覚の多様性と白黒印刷で、色だけの区別は消える。凡例は図の中に置き、キャプションでも「<条件>（橙の丸）」のように色と形で触れる
- **刺激の記述は、図に載せた刺激の画像と照合する**。本文の形容（服装、色、形）が図と食い違うと、査読者は図を見て気づき、刺激の記述全体を疑う。改稿でも食い違いが残りやすい。作業指示書に刺激の記述を書くときは、画像を見て書く

---

## 原則15: 時制の一貫性

### ルール

- **本研究で行ったこと**: 過去形 (We conducted..., We measured...)
- **先行研究の知見**: 現在完了 or 過去形 (Prior work has shown..., Smith showed...)
- **一般的な現象/定義**: 現在形 (Embodiment emerges when..., The system uses...)
- **図表の説明**: 現在形 (Figure 3 shows..., Table 2 summarizes...)

同一段落内で時制が混ざる場合、意味的に意図したものか確認する。

---

## 原則16: 提出前の mechanical final pass

投稿直前に **必ず** 実行する機械的チェック：

### (a) 壊れた相互参照

```
grep 対象: "??"  (PDF レンダリング後に出るパターン)
LaTeX ソース grep 対象: \ref{未定義ラベル}, \cite{未登録キー}
```

相互参照が `??` になっていると reviewer は即座に気づく。投稿前に PDF を全ページ目視する。

### (b) Anonymization

Double-blind の学会では、以下を grep で洗い出し：

```
- 所属機関名（大学名、研究室名）
- 著者名（自分・共著者）
- 既発表論文の自己引用を著者名ありで引用していないか
- 謝辞（funding source、人名）
- プロジェクト名、システムの固有名（社内コードネーム）
- GitHub/URL（個人リポジトリへのリンク）
```

### (c) 文字落ち / 接続詞不整合

```
- "combining ." のように動詞の目的語が消えている
- "However,  ." のように空の接続
- LaTeX マクロ展開の失敗 (\Cref{...} が \ref{} になっていない等)
```

### (d) 時制 / 用語統一の最終確認

```
- 同じ用語の綴り揺れ（"embodiment" vs "embodiement"）
- 条件名の略称混在（"C1" と "Condition 1"）
- 略語の初出定義があるか（INS, SoE, SoBO など）
```

### (e) 改稿の痕跡

別の投稿先への新規投稿では、原稿は単独の論文として読まれる。改稿の経緯は本文に書かない。

```
- 以前の投稿や査読への言及（"in the previous version", "as reviewers suggested"）
- ラベルや構成を改めたことの説明（"we renamed ...", "formerly called ..."）
- 置換し残した旧ラベル（旧条件名、旧略語を grep）
- 変更箇所の色付けや \revised{} などのマクロ、ソース内の TODO コメント
```

対応の記録は、内部の方針メモか回答書に置く。同じ投稿先への再提出で変更箇所の表示を求められた場合は、その規定に従う。

### (f) 仮の値と未確認事項

データが揃う前に Discussion などを書くときは、仮の値と著者が確かめる事項に専用のマクロで印を付け、**提出用のスイッチを切ると組版がエラーで止まる**ようにしておく。grep での目視だけに頼ると、1 か所の見落としがそのまま投稿される。

```latex
\newif\ifdraftmarks \draftmarkstrue   % 提出前に \draftmarksfalse にする
\DeclareRobustCommand{\prov}[1]{\ifdraftmarks{\color{magenta}#1\textsuperscript{\dag}}%
  \else\PackageError{draft}{Provisional value left: #1}{}\fi}
\DeclareRobustCommand{\OQ}[1]{\ifdraftmarks{\color{red}[#1]}%
  \else\PackageError{draft}{Open question left: #1}{}\fi}
```

- `\DeclareRobustCommand` にする。キャプションや表の中で使っても壊れない
- 仮の値を含む原稿には、1 ページ目に「色付きの値は仮の値」という注記を出す（`\ifdraftmarks` で囲む）
- 仮の値で書いた文は、値が変わったときに主張の向きまで変わりうる。値を差し替えたら、その値を根拠にした文（Discussion、Abstract、Conclusion）を読み直す

---

## 原則17: 主張の粒度を、実際に操作したものの粒度に合わせる

査読で最も重く扱われる不整合の 1 つ。条件が複数の属性を束ねているのに、主張は 1 つの構成概念の効果として書かれている、というずれを指す。
束ねた比較そのものは正当な設計であり、問題になるのは **主張がその比較で示せる範囲を超えること**。

### ❌ Anti-pattern: 束ねた操作を、構成概念の水準として主張する

```
BAD:
要因名:      "<構成概念> (High / Low)"
RQ:         "How does <構成概念> affect <従属変数>?"
実際の操作:  High は <属性a>・<属性b>・<機能c> をすべて有効にし、Low はすべて無効にした
但し書き:    "The comparison concerns complete configurations rather than 
             <構成概念> alone."  (Contributions の 1 箇所だけ)
```

問題：
- 効果を <構成概念> に帰属できない（<機能c> の有無だけで説明できるかもしれない）
- 但し書きが 1 箇所にあっても、要因名・RQ・仮説・図のラベルが元のままなら、「著者自身が認めているのに全体は直っていない」と読まれる
- High / Low のような順序ラベルは、1 本の量的な軸があるように読ませる

### ✅ 解決策: 操作したものを名前にし、全箇所で同じ粒度にする

```
GOOD:
要因名:  "<対象> configuration (<ラベルA> / <ラベルB>)"
定義:    "<ラベルA> does <属性a>, <属性b>, and <機能c>; <ラベルB> does none of them."
RQ:     "How do the two <対象> configurations affect <従属変数>?"
<構成概念> という語は、条件の設計の出自と操作チェックの文脈でだけ使う
```

### ルール

- **要因名は操作したもので付ける**。狙った構成概念の名前にしない
- **束ねた操作には名義ラベル**（A / B、または中身を表す短い語）を使う。High / Low のような順序ラベルは、単一の量を動かしたときだけ使う
- **各水準の刺激が 1 つだけ**（アバター 1 体、環境 1 つ、課題 1 つ）なら、主張は検証したその刺激にとどめ、カテゴリ一般（「人間型」対「ロボット型」など）に広げない。"<カテゴリ>-styled" のように、そのカテゴリとして設計した 1 例であることが読める名前にする
- **粒度を揃える箇所**: タイトル、Abstract、RQ、仮説、要因名、図表のラベルと凡例、Results の文、Discussion、Design Implications、Conclusion。1 箇所でも元の粒度が残れば不整合として指摘される
- Limitations で交絡を認めても、他の章の主張が強いままなら免責にならない。先に主張を直す
- 束ねて比較する理由（実際の導入では一式で選ぶ、など）を Method に書く

### grep で発見すべきパターン

- 要因の定義に使っていない構成概念の語が、RQ・仮説・図のラベルに残っていないか
- `High` / `Low` が、複数の属性を束ねた条件の名前になっていないか
- 刺激が 1 つしかないのに、カテゴリ名を主語にした一般化（"<カテゴリ> agents are ..."）がないか

---

## 原則18: 条件ラベルは本文で定義し、文の主語にしない

### ❌ Anti-pattern: ラベルが主語になり、略語が本文で定義されていない

```
BAD:
"High improved average <従属変数>."
"<略語1> $\times$ <略語2> was not significant."
(略語は表の見出しにしか出てこない)
```

問題：
- 条件ラベルが条件の名前にも普通の形容詞にも読め、主語として意味が取れない
- 表や図でしか定義されていない略語は、本文だけを読む査読者には未定義に見える

### ✅ 解決策

```
GOOD:
"Participants guided by <条件A> rated <従属変数> higher than those 
guided by <条件B>."
"The interaction between <要因1の名前> and <要因2の名前> was not significant."
```

### ルール

- 条件・要因のラベルは **初出で 1〜2 文かけて定義**し、以後は同じラベルだけを使う
- **ラベルを文の主語にしない**。主語は参加者か測定値にする（"Participants in the <条件> condition ...", "<従属変数> was higher with <条件A> than with <条件B>"）
- **略語は本文で定義する**。表・図・キャプションの中だけの定義では足りない。2〜3 文字の略語を増やすより、短い語のラベルをそのまま使う
- 意味の読めないコード（C1、HH など）より、中身が推測できるラベルを優先する。コードを使うなら、図表ごとに凡例で展開する
- Abstract には、本文でしか定義されないラベルや構成概念を定義なしで出さない

---

## 原則19: 予告した分析と収集したデータは、結果まで対応させる

### ❌ Anti-pattern: 予告だけあって結果がない

```
BAD (Related Work / Method):
"<先行研究の枠組み> provides definitions for our manipulation and its audit."
(本文にも補足資料にも audit の結果がない)

BAD (Measures):
"We also collected <データX>, which this paper does not analyze."
```

問題：
- 「〜のための定義を与える」という書き方は、その分析を実施したと読まれる。結果がなければ、査読者は実施の有無を問い、記述の修正を求める
- 収集したのに使っていないデータは「活用不足」と指摘される。主張の裏付けに使えそうなログや自由記述では特に

### ルール

- 本文で名前を出した分析・検証・監査は、**結果が本文か補足資料のどこにあるか**を対応させる。対応先がなければ、実施するか、記述を消す
- 収集したデータは、(a) 分析して報告する、(b) 記述統計を補足資料に置く、(c) 使わない理由を 1 文で書く、のどれかに決める。主張に関わるデータなら (a) か (b) にする
- 豊かなデータを粗い指標（有無の二値など）に落とす前に、その指標で条件差を推定できるかを確かめる。推定できなければ指標を作り直す

---

## チェックリスト（全章共通）

論文全体のどの章を仕上げた後も実行：

- [ ] "highest" / "best" / "greatest" を grep → 比較級 or 比較対象明示に修正
- [ ] 比較級（"higher", "greater"）が全て "than X" 付きか確認
- [ ] 引用している先行研究の主張を本当に正しく述べているか（特に "contrasts with"）
- [ ] 先行研究の知見に対して著者への attribution が明示されているか（"in their study" 等）
- [ ] 専門用語・略語を裸で使っていないか（初出で説明があるか）
- [ ] ドメイン環境（VR / AR / 実環境）が初出で明示されているか
- [ ] Section / Subsection の冒頭にブリッジ文があるか（いきなり箇条書き/表にしていないか）
- [ ] Figure が新情報を持っているか（本文の繰り返しでないか）
- [ ] 時制が一貫しているか（本研究=過去、先行研究=現在完了/過去、一般現象=現在）
- [ ] "prove" を使っていないか（ほぼ必ず "show" or "suggest" に置換）
- [ ] 受動態の乱用はないか（能動態にできるか）
- [ ] "However" が1段落に2回以上出ていないか
- [ ] 論文内で用語統一ができているか（上位概念と下位概念の混同なし）
- [ ] 要因名・RQ・仮説・図のラベル・考察が、実際に操作したものと同じ粒度か（原則17）
- [ ] 刺激が各水準 1 つだけの要因について、カテゴリ一般への一般化をしていないか（原則17）
- [ ] 条件ラベルと略語を本文で定義し、ラベルを文の主語にしていないか（原則18）
- [ ] 本文で予告した分析と収集したデータのすべてに、結果の置き場所があるか（原則19）
- [ ] 本文の図が主要指標に絞られ、検定した仮説そのものを描いているか（原則14）
- [ ] 全図のキャプションで、点と誤差棒が何か（推定値か平均か、区間は補正前か後か）を同じ言い方で書いているか。軸に尺度の範囲と、差の図では向きがあるか（原則14）
- [ ] 刺激の形容（服装、色、形）が図の画像と一致しているか（原則14）

### 投稿直前の mechanical pass（原則16）

- [ ] PDF に `??` が出ていないか（全ページ目視）
- [ ] LaTeX ソースの `\ref{}`, `\cite{}` が全て解決しているか
- [ ] Anonymization: 所属機関名 / 著者名 / GitHub URL / funding を grep
- [ ] 文字落ち・空の接続詞がないか（"combining ." "However, ."）
- [ ] 略語が全て初出で定義されているか
- [ ] 改稿の痕跡（以前の投稿や査読への言及、ラベルを改めた説明、旧ラベル、変更箇所のマクロ）が残っていないか
- [ ] 仮の値と未確認事項のマクロを提出用に切り替えて、組版がエラーなく通るか（原則16 (f)）

## 実行時の手順

1. ユーザーから受け取った文章について、まず上記チェックリストを順に当てる
2. ヒットした箇所を列挙
3. 各箇所の修正案を提示
4. 原則番号（例: 原則1, 原則3）を明示して「なぜ修正が必要か」をユーザーに説明
5. 主張（原則4）がぶれていないか、最後に全体を見直す

## 関連Skill

この原則Skillは、全ての章skill（abstract-orchestrator〜conclusion-orchestrator）と併用されることを想定。
各章Skillがセクション固有の構造を扱い、このSkillが横断的な英文スタイルを扱う。
