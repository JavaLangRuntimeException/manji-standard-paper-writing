---
name: method-orchestrator
description: Orchestrator skill for the Method / System / Experimental Setup section - delegates writing to the method subagent (this file is the rulebook the subagent loads at startup), routes open questions to paper-researcher and reviews to the paper-meta-reviewer skill (core reviewer1-3 plus psych / perception / qual / domain specialists, ISMAR / IEEE VR style); the main conversation never writes prose itself. Use this skill whenever the user is writing the Method, System, Experimental Setup, Apparatus, or Implementation section of a paper — the chapter that describes the technical system or platform built before running the user study. Triggers include "Method", "Experimental Setup", "System", "実装", "手法", "システム概要", "装置", "3章", or "setup". This section should justify design decisions (not merely describe them), explicitly link the system design back to the research gap from the Introduction, and set up the independent variables that the subsequent user study will manipulate.
---

# Paper Method / Experimental Setup Writing

学会論文のSystem / Experimental Setup / Method章を書くときに使うSkill。

## この skill の役目(オーケストレーション)

この skill はメイン会話で動く Method / System / Experimental Setup 章のオーケストレーター。**メイン会話は本文を書かない**:

1. **執筆・修正** → `method` subagent に作業指示書(目的・対象範囲・確定/未確定事項)を Agent tool で dispatch する。subagent は起動時にこの SKILL.md を読み込む
2. **OQ の routing** → subagent が返す `[OQ-n]`(不明点)は `paper-researcher` へ、研究上の判断はユーザーへ(AskUserQuestion でまとめて)
3. **レビュー** → `paper-meta-reviewer` skill の「章単位の軽いレビュー」(この章を最も深く見る査読者 1 人。高重要度なら 2 人目も。投稿前はフルパネル + メタレビュー)に依頼し、所見の反映は再び `method` subagent へ
4. 複数章にまたがる作業・フルパイプラインは `/paper-orchestrator` へ

以下は本章の執筆ナレッジ(subagent が起動時に読み込む規範であり、reviewer の判定基準)。

## この章の目的

この章は「何を作ったか」を書くのではなく、**「なぜそれが本研究に適しているか」を示す**章。
後続のUser Study章が成立するために必要な条件をすべて満たすシステム/装置を、
**設計思想（rationale）と共に**説明する。

## 必須の構造

```
\section{Experimental Setup} (または System, Method)

[冒頭接続段落]
  - Related Workで述べたギャップを再掲
  - それを埋めるために、どういう条件を満たすシステム/装置が必要か
  - そのために何を選択・実装したか（章の概要）

\subsection{設計選択1 (例: 対象の選定)}
  - Requirements（箇条書き）
  - 候補に対する評価
  - 選択理由（根拠＋引用）

\subsection{設計選択2 (例: 入力インターフェース)}
  - 条件の数だけ実装方式を示す
  - 各実装の詳細（閾値、パラメータなど）
  - パラメータ決定の根拠（pilot testing / 先行研究）

\subsection{共通部分 (例: Rendering, Feedback)}
  - 全条件で共通する技術要素
```

## 冒頭接続段落の型

```
"As discussed in Section~2, prior work has shown that <軸A> and 
<軸B> each <効果>, but <AとBの組み合わせ / 境界条件> remains 
unexplored. Our goal is to <具体的な操作> while independently 
varying these two factors to measure their effects on <従属変数>.
To this end, we need a system where 
(1) <要件1>, (2) <要件2>, and (3) <要件3>.
Rather than proposing a novel <手法のカテゴリ>, we built a simple 
experimental platform using established components (<要素1>, 
<要素2>) to isolate the perceptual/behavioral variables of interest."
```

ポイント：
- Related Workのギャップを再掲して連続性を保つ
- 「必要な条件」を番号付きで列挙
- **「novelな手法を提案するのではなく、既知の要素を組み合わせた experimental platform だ」と明言**
  （これにより查読者に「新規性はここではなく知見の方」と示せる。手法の新規性を過剰に主張しない）

## 設計選択の説明パターン: Requirements → Candidates → Decision

各設計判断について、**要件 → 候補 → 決定理由** の順で書く：

```
\subsection{<設計対象>}
We chose <決定結果> based on the following requirements:
\begin{itemize}
    \item \textbf{<要件1>:} <要件の具体内容>.
    \item \textbf{<要件2>:} <要件の具体内容>.
\end{itemize}

[数値/理論的根拠]
<要件を満たすための定量的根拠>~\cite{...}.

[代替案の却下理由]
While <代替案> would also satisfy <要件1>, it fails to <理由>, 
making it unsuitable for this study.
```

ポイント：
- Requirementsは必ず **具体的 & 測定可能**
- 各Requirementに対して数値または理論的根拠で裏付け
- **「なぜ他の候補ではダメか」を明示的にでも暗黙的にでも示す**

## パラメータ決定の根拠

速度閾値、サンプリング周波数、提示時間など具体的パラメータは、
**pilot testing または先行研究** に基づいて決定したと明記する。

### ✅ GOOD

```
"A <イベント> was detected when <条件> exceeded a threshold of 
<値>. Each <イベント> initiated <応答>. <閾値の根拠>: this value 
corresponds to <先行研究の範囲>~\cite{...}, and was further 
validated through pilot testing with <N人の予備参加者>."
```

### ❌ Anti-pattern: 根拠なき値

```
BAD:
"We used a threshold of 0.5."
```

→ なぜ0.5なのか、他の値でないのか、の根拠が必要。

## ❌ Anti-patterns

### Anti-pattern 1: 作ったものをただ列挙

```
BAD:
"We used hardware X. We used software Y. We used library Z..."
```

→ 何のためにそれを選んだか分からない。設計判断の根拠を常にセットに。

### Anti-pattern 2: Noveltyを過剰に主張

```
BAD:
"We propose a novel <手法カテゴリ>..."
```

→ System/Method章で技術を前面に出すと、研究の主張点（知見）がぼやける。
   「established components を組み合わせた platform」とクリーンに書く方が誠実で、
   査読者にも本研究の新規性（知見）が伝わりやすい。

### Anti-pattern 3: User Studyの詳細を混ぜる

```
BAD:
"We tested N participants..."
```

→ それは User Study章の話。この章では装置・システムに専念する。

### Anti-pattern 4: 各条件間の差異が不明瞭

```
BAD:
"We implemented several versions of the system."
(複数の条件を作ったが、それらの差異が明示されていない)
```

→ User Studyで操作する独立変数と対応する形で、**条件ごとに独立したparagraphや subsection で** 差異を明示。

### Anti-pattern 5: 特定のハードウェアで記述してしまう

```
BAD (System章):
"Users grab and release the Meta Quest 3 controller to initiate 
the swinging gesture."
```

問題：System/Method 章で具体的なハードウェア名を出すと、
(a) 手法の一般性が狭くなる、(b) 他のHMDでも再現できることが伝わらない、
(c) User Study 章との重複が増える。

### ✅ 解決策: インタラクションは抽象化、ハードは User Study で指定

```
GOOD (System章):
"Users initiate the swinging gesture by grasping and releasing 
with their hand."

GOOD (User Study章):
"Participants used a Meta Quest 3 (Meta Inc., USA) with its 
controllers to perform the gestures."
```

### ルール

- **System / Method 章**: 一般的なインタラクション概念で記述
  （"the user's hand", "a tracked controller", "a handheld device"）
- **User Study / Experimental Setup 章**: 使用したハードウェアの型番・メーカーを明記
- Apparatus 情報（Meta Quest 3, Unity version, etc.）は User Study 章にまとめる

## 条件の定義: 何が同時に変わるかを表にする

条件が複数の属性を束ねている場合（見た目と声、会話の方針と使える機能、など）、散文だけでは何が違うのかが伝わらない。

### ✅ GOOD: 条件 × 属性の対照表

```
| 属性                            | <条件A> | <条件B> |
|---------------------------------|---------|---------|
| <属性1: 例 外見>                 | ...     | ...     |
| <属性2: 例 声・音声合成>          | ...     | ...     |
| <属性3: 例 動作・アニメーション>   | ...     | ...     |
| <属性4: 例 使える機能>            | ...     | ...     |
| 全条件で共通                     | <共通の実装、入力手段、知識> |
```

### ルール

- **条件間で異なる属性をすべて列挙する**。意図して変えたものだけでなく、結果として変わったものも含める（ある機能を禁じたら、それに伴う動作も消える、など）
- **束ねて比較する理由を書く**（例: 実際の導入では一式で選ぶ）。分離しなかった理由がないと、「一部は揃えられたはずだ」と指摘される
- **「同じ」と書くときは、何が同じかを書く**。"All conditions had the same <X>" だけでは、内容が同じなのか、手段が同じなのかが読めない
- 条件の説明を繰り返すだけの表は本文と重複する。対照表にするか、**各条件で実際に得られた出力例**に置き換える
- 要因名と条件ラベルは `writing-principles-orchestrator` 原則17・18 に従う
- **一方の条件だけを外部のデータで位置づけない**。「<条件A> の見た目は、<プラットフォーム> の利用者に最も多い区分に当たる」と片方だけを書くと、読む人は「<条件B> は珍しい」と受け取る。列挙していない違い（なじみの差）を、自分から持ち出すことになる。設計の理由（`[OQ]` を含む）の直後に置くと、後付けの選択理由にも読める。データの時期が設計より後なら、なおさら理由にはならない
  - ❌ 交絡の一覧の後に、<条件A> の典型性だけを述べる 1 文を足す
  - ✅ 書くなら、条件間の違いの 1 つとして両方の条件について書く。その違いで説明できる結果（主効果か、交互作用か）を Limitations で述べる。両方の条件を同じ基準で位置づけられないなら、書かない

## 落としやすい実装の記述

査読で繰り返し質問される項目。該当するものは必ず書く。

- **エージェント・アバター**: リップシンク、まばたき、頭部や待機時の動作、ジェスチャーを、どの条件に、同じ程度で適用したか
- **音声**: 合成の方式またはモデル、声の印象（性別的な印象、高さ）、加工の有無
- **言語**: 実験で使った言語を明記する。"the study language" とぼかさない。操作が言語行動に関わるなら、方法上の必須情報
- **生成モデルを使う条件**: モデル名、指示の構成、応答長などの共通の制約、条件で変えた指示。指示の全文と原語は補足資料へ。本文には各条件の実際の出力例を載せる
- **入力手段**: 音声、自由記述、選択肢のどれか。全条件で共通か
- **デモ動画との対応**: 動画に映っている動作や機能が、本文に書かれているか
- **Related Work で触れた点**: 先行研究の方法上の弱点として挙げた点を、自分の実装ではどうしたか

- **刺激が表現できないこと**: アバターの表情や口の動きのように、条件によって表現できる範囲が違う場合は、できること（例: 瞬き）とできないこと（例: 表情）を条件の対照表に書く。書かないと、査読者は表情の違いも操作の一部と読む

## チェックリスト

- [ ] 冒頭で前章のギャップを再掲し、それを埋めるための必要条件を列挙したか？
- [ ] 各設計選択について「要件 → 候補 → 決定理由（根拠付き）」の構造になっているか？
- [ ] パラメータ値（閾値、速度など）に pilot test または先行研究からの根拠があるか？
- [ ] User studyの話（参加者、Nなど）が混ざっていないか？
- [ ] 「novelな手法の提案」ではなく「perceptual/behavioral variableをisolateするplatform」
      という位置付けが明確か？
- [ ] 条件間で共通する部分が独立して書かれているか？
- [ ] 条件ごとの差異（User Studyで操作する独立変数）が明示されているか？
- [ ] インタラクションが抽象概念（"the user's hand" 等）で記述され、具体的なハードウェア名（Meta Quest 3等）は User Study 章に回されているか？
- [ ] 条件間で異なる属性を、結果として変わったものも含めてすべて列挙したか？
- [ ] 束ねて比較した理由（分離しなかった理由）を書いたか？
- [ ] 一方の条件だけを、外部のデータ（分布、典型性）で位置づけていないか？
- [ ] アニメーション、音声、言語、入力手段など、落としやすい実装の記述が揃っているか？
- [ ] 生成モデルを使う条件について、各条件の実際の出力例を示したか？

## 関連Skill

- `user-study-orchestrator`: この章で定義した独立変数をどう操作したか
- `writing-principles-orchestrator`: 曖昧な最上級を避け、数値で具体化
