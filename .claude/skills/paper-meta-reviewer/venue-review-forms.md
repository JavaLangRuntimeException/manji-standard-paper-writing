# 投稿先別の査読フォーム(ISMAR / IEEE VR / TVCG)

`paper-meta-reviewer` と査読者 subagent(中核の `paper-reviewer1〜3`、専門の `paper-reviewer-psych` / `-perception` / `-qual` / `-domain`)が共通で使う。査読は**投稿先のフォームの形で書く**。
採点ラベルは投稿先によって違うので、作業指示書の「投稿先プロファイル」に従う。

> **出典と確度**
> - ISMAR conference: ISMAR 2022 / 2023 Conference Reviewing Guidelines の 6 段階ラベルとメタレビュー要件(公式ページで確認済み)
> - IEEE VR conference: IEEE VR 2014 Reviewing Guidelines(5 段階、両端ラベルのみ確認済み)
> - TVCG journal track(IEEE VR / ISMAR の journal papers): 2 ラウンド制(条件付き採録 → 必須修正の確認)は一般的な運用だが、**当年の CfP と Journal Reviewing Guidelines で要確認**
> - 毎年細部が変わる。投稿先が決まったら、当年の reviewer guideline を paper-researcher に確認させ、このファイルの該当プロファイルとの差分を作業指示書に書く

---

## 1. 投稿先プロファイル

### P-ISMAR-C: ISMAR conference paper

- **採点(6 段階、ラベルは原文どおり)**
  | 点 | ラベル | 意味 |
  |---|---|---|
  | 6 | Definitely accept | 強く採録を主張する。ほぼそのまま(小修正で)採録でき、強い貢献がある |
  | 5 | Probably accept | 妥当な貢献。追加の説明か小さな修正が要る |
  | 4 | Weak accept | 弱点はあるが、貢献が弱点を上回る |
  | 3 | Weak reject | 貢献はあるが、弱点が貢献を上回る |
  | 2 | Probably reject | 研究は関連するが、重大な弱点がある |
  | 1 | Definitely reject | 貢献が理解できない、認められる長所がない、またはコミュニティが何を得るか不明 |
- **ロール**: 1AC(primary review coordinator)がメタレビューを書く / 2AC(secondary)/ committee members / reviewers
- **査読本文**: 約 1 ページ(**500 語以上**)。点数の理由、貢献とそれが重要な理由、弱点と限界(建設的に)、方法が主張を支えるか
- **判定基準**: 主に**貢献**。研究の特定の側面への「強く、具体的な貢献」があれば conference quality。予備的な知見でも著者の仮定を支えれば可。ISMAR コミュニティにとっての価値。**貢献は分量に見合うか**(長い論文で貢献が小さいと major revision 相当になり、conference track は major revision を出さないので reject 側になる)
- **直せる弱点だけでは reject にしない**: 参考文献の不足、綴り、曖昧な記述、実装詳細の不足
- **メタレビュー(1AC)に必須**: ① 主要な貢献 ② 最も重要な長所と短所の要約 ③ 判定の説明 ④ 条件付き採録なら著者が満たすべき条件 ⑤ 不採録なら改善の提案。議論の詳細と点数は書かない
- **トーン**: 注意深く好意的に読む。隠れた欠陥を探し回らない。侮辱しない。「著者はこうすべきだった」と裁かない。メタレビューは説明を多めに、可能なら翌年の再投稿を促す

### P-VR-C: IEEE VR conference paper

- **採点**: 1(definitely reject)〜 5(definitely accept)の 5 段階(中間点ラベルとハーフポイントの有無は当年の PCS フォームで要確認)
- **Expertise**: PCS のプロファイルで正直に申告(フォームに段階があれば Expert / Knowledgeable / Passing knowledge / No knowledge 型。要確認)
- **主基準**: VR 分野への実質的な新しい研究か。**採録の主基準は貢献の新規性**。技術的に正しく、学術的な書き方の水準を満たすこと
- **査読本文**: 点数の理由を必ず書く。**良い点を先に、批判を後に**書き、改善の提案を添える。高い点をつけて欠点だけを書いた査読は割り引かれる
- **小さな誤りや欠陥は reject の理由にしない**。革新的なら欠陥があっても shepherding 前提で採録されうる
- 分量あたりの貢献を見る。短い論文を割り引かない。長い論文に短縮を勧めない
- メタレビュー: 担当 PC member(primary)が議論を開き、推奨を示し、メタレビューを書く

### P-TVCG-J: TVCG journal track(IEEE VR / ISMAR の journal papers)

- **2 ラウンド制**(要確認): 第 1 ラウンドの判定は「条件付き採録(必須修正つき)」か「不採録」が基本。第 2 ラウンドで必須修正が満たされたかを確認する
- **メタレビューの中心は Required changes(必須修正)**: 番号付き、検証可能な形で書く。著者は第 2 ラウンドで変更点の説明(summary of changes)を出す前提
- 必須修正は**改稿期間内に達成できるもの**に限る。新しい大規模実験が要るなら、それは条件付き採録の条件ではなく不採録の理由として書く
- 採点ラベルは P-ISMAR-C または P-VR-C の該当会議のものを使い、当年のフォームで要確認
- 第 2 ラウンドの査読(round: 2)では、新しい論点を原則として出さない。前回の必須修正ごとに Met / Partially met / Not met を判定する

---

## 2. 査読者 1 人分のフォーム(全査読者共通)

指摘の id は査読者ごとの接頭辞を付ける: R1 / R2 / R3 / Psych / Perc / Qual / Dom(例: `Psych-W1`, `Qual-w2`, `Perc-Q1`)。

著者に返る部分(Part 1)は**英語**で、投稿先の査読の文体で書く。内部用(Part 2)は日本語でよい。

```
# Review — <reviewer id> (<persona>)
## Part 1: Review to authors  (English, ≥500 words for P-ISMAR-C)

**Expertise:** Expert | Knowledgeable | Passing knowledge
**Overall rating:** <score> — <venue label>
**Contribution type (as I read it):** technique | system | user study / empirical | perception | application | survey

### Paper summary
<3-6 sentences: what the paper does and claims, in neutral terms. 著者が読んで「正しく読まれた」と思える要約>

### Strengths
- S1: <具体的な長所。どの節・図の何が良いか>
- ...

### Weaknesses
#### Major
- W1: <問題> — <なぜ主張・評価にとって問題か> — <何をすれば解消するか>
#### Minor
- w1: ...

### Questions for the authors
- Q1: <答え次第で評価が変わる問い。点数を左右する問いには (rating-relevant) と付ける>

### Justification of rating
<点数の理由。Major weakness と Strengths の重みづけを説明する。点数と本文が矛盾しないこと>

### Required changes (P-TVCG-J の場合のみ)
1. <改稿期間内に達成でき、第 2 ラウンドで確認できる形の必須修正>

### Typos / presentation (optional)

## Part 2: Internal (MSPW 用・著者には返らない)

### Anchors(各指摘の根拠位置)
| id | file:line | 引用(短く) | severity | 分類 |
|----|-----------|------------|----------|------|
| W1 | sections/04_study.tex:42 | "..." | must-fix | (a) 主張の範囲 |
- severity: must-fix(Major weakness 相当: 査読で落ちる/事実誤り/主張の破綻)/ should-fix(Minor)/ nit / question
- 分類: (a) 主張の範囲 (b) 既存データでできる追加分析 (c) 方法の記述不足 (d) 提示(ラベル・図表・構成) (e) 新規実験が必要

### Research requests(→ paper-researcher)
- RQ-1: <質問> / 関連: W1 / なぜ必要: <...>

### Checked and fine(確認して問題なかったこと)
### Out-of-scope notes(あれば)
```

---

## 3. 採点の作法(全査読者共通)

- **点数は本文から導く**: Major weakness の数と重さ、Strengths の大きさから決め、Justification で説明する。点数だけ厳しく本文が穏やか(またはその逆)は不可
- **直せる弱点(記述不足、参考文献、図、英語)は Minor に置き、点数を下げる主因にしない**。点数を下げるのは、主張と証拠のずれ、新規性の不足、評価設計の欠陥、貢献が分量に見合わないこと
- **欠点探しにならない**: 最低 2 つの Strength を具体的に書く。書けないなら、その理由が点数の説明になる
- **自分の研究の引用を求める類の要求をしない**。関連研究の漏れを指摘するときは、具体的な文献名(paper-researcher が確認したもの)か、探すべき系統を書く
- **著者を裁かない**: "The authors should have..." ではなく "The paper would be stronger if..." / "It is unclear whether..." / "I would like to see..."
- **記憶で文献の中身を断言しない**: 「X et al. は既にこれを示している」は Research request に回し、Part 1 では確認済みの範囲だけを書く(未確認なら "I believe related work such as ... may already address ...; please clarify the difference." の形にとどめる)

## 4. 実際の査読で頻出するコメントの型(VR/AR)

査読の言い回しの手本。該当するときは、この型の具体版を書く。

| 型 | コメント例 |
|---|---|
| 新規性 | "The novelty over [X] is unclear. The proposed technique appears to combine A and B; what does the combination enable that neither does alone?" |
| 比較対象 | "The baseline seems weak. Why not compare against [state-of-the-art technique] instead of a no-assistance condition?" |
| 統計 | "Only p-values are reported. Please report effect sizes and 95% confidence intervals, and state whether the assumptions of the ANOVA were checked." |
| 参加者 | "Twelve participants, mostly graduate students from the authors' lab, limit generalizability to the target users described in the introduction." |
| 検出力 | "How was the sample size determined? A power analysis would help." |
| アブレーション | "The contribution of each component is not isolated. An ablation would clarify which part drives the improvement." |
| 主張の範囲 | "The claim that the technique 'generalizes to AR' is not supported; the study was conducted only in VR with a single task." |
| 質問紙 | "The custom questionnaire has not been validated. Please report Cronbach's alpha or use established instruments (e.g., SUS, NASA-TLX, SSQ, IPQ)." |
| VR 固有 | "Cybersickness was not measured, although the locomotion technique involves vection." / "The HMD model, refresh rate, and tracking setup should be reported." |
| 再現性 | "Key parameters (thresholds, gains) appear without justification or a reference to a pilot study." |
| 限界 | "The limitations section does not discuss [X], which directly affects the interpretation of the main result." |
| 提示 | "Figure 5 is hard to read in grayscale and the error bars are not defined in the caption." |
| 分量 | "The contribution feels thin for a full-length paper; the core finding could be reported more concisely." |

専門査読者に多い型:

| 査読者 | 型 | コメント例 |
|---|---|---|
| psych | 構成概念 | "The paper uses 'presence' and 'immersion' interchangeably. Please define the construct and align the measure with it." |
| psych | 操作チェック | "There is no manipulation check, so it is unclear whether participants perceived the avatar conditions as intended." |
| psych | 要求特性 | "Participants could easily infer the hypothesis from the questionnaire items administered after each condition; demand characteristics may explain part of the effect." |
| psych | 因果の主張 | "The discussion attributes the effect to increased embodiment, but no mediation analysis is reported." |
| perception | 課題と機構 | "The task could be solved by comparing relative size rather than perceived distance; please discuss which cue participants relied on." |
| perception | 心理物理 | "Please report the number of trials per level, the fitting procedure for the psychometric function, and how lapses were handled." |
| perception | 較正 | "The luminance and latency of the HMD were not measured; design values alone are insufficient for a threshold claim." |
| qual | 方法 | "The paper states that thematic analysis was used, but the coding procedure, the number of coders, and how themes were developed are not described." |
| qual | 一致度 | "Reporting Cohen's kappa is at odds with the reflexive approach the authors cite; please clarify the analytic stance." |
| qual | 根拠 | "Several themes are supported by a single quote; please indicate how widely each theme was shared." |
| domain | 対象者 | "The intended users are surgical trainees, but the study recruited university students without medical training." |
| domain | 比較対象 | "The baseline is a no-training condition; a comparison with the current standard training would show whether the system adds value in practice." |
| domain | 主張の範囲 | "The claim of 'clinical applicability' is not supported by a single short-term lab session." |
