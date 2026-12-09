---
name: abstract-orchestrator
description: Orchestrator skill for the Abstract section - delegates writing to the abstract subagent (this file is the rulebook the subagent loads at startup), routes open questions to paper-researcher and reviews to the paper-meta-reviewer skill (core reviewer1-3 plus psych / perception / qual / domain specialists, ISMAR / IEEE VR style); the main conversation never writes prose itself. Use this skill whenever the user is writing or revising an abstract for an academic paper (international conference full paper, journal article, workshop paper). Triggers include mentions of "abstract", "アブスト", "要旨", "要約", requests to "write/revise/fix the abstract", or when the user shares an abstract draft for review. Also trigger when the user is finalizing a paper and needs the abstract aligned with the rest of the manuscript. This skill enforces a 5-part structure that leads with the technical contribution (NOT the user study details) and keeps contributions structurally clear (numbered list OR prose enumeration — both are acceptable).
---

# Paper Abstract Writing

学会論文のAbstractを書く/直すときに使うSkill。

## この skill の役目(オーケストレーション)

この skill はメイン会話で動く Abstract 章のオーケストレーター。**メイン会話は本文を書かない**:

1. **執筆・修正** → `abstract` subagent に作業指示書(目的・対象範囲・確定/未確定事項)を Agent tool で dispatch する。subagent は起動時にこの SKILL.md を読み込む
2. **OQ の routing** → subagent が返す `[OQ-n]`(不明点)は `paper-researcher` へ、研究上の判断はユーザーへ(AskUserQuestion でまとめて)
3. **レビュー** → `paper-meta-reviewer` skill の「章単位の軽いレビュー」(この章を最も深く見る査読者 1 人。高重要度なら 2 人目も。投稿前はフルパネル + メタレビュー)に依頼し、所見の反映は再び `abstract` subagent へ
4. 複数章にまたがる作業・フルパイプラインは `/paper-orchestrator` へ

以下は本章の執筆ナレッジ(subagent が起動時に読み込む規範であり、reviewer の判定基準)。

## このSkillが解決する問題

学生が書くAbstractでよくある失敗：

- User studyの詳細（N、条件数、within-subjects等）が冒頭に来て、**技術的貢献がどこか分からない**
- 発見が散文に埋没し、**何が主要なcontributionかを読者が読み取れない**
- 実験デザインの細部が過度に書かれ、**論文全体の意義がぼやける**

これらを防ぐため、構造と優先順位を強制するのがこのSkillの目的。

## 必須の構造：5部構成

Abstractは必ず次の順序で書く：

```
[1] 問題提起 (Problem + Research Gap)
    ↓
[2] 技術的アプローチ / システム設計 (Technical Approach)
    ↓
[3] 評価の概要 (Evaluation Overview — 詳細は書かない)
    ↓
[4] Contributions (構造的に明確に)
    ↓
[5] 意義 / Impact
```

各部分の比重の目安：
- [1] 問題提起：2-3文
- [2] 技術的アプローチ：2-3文（**ここが最重要**）
- [3] 評価概要：1文で「〜を検証した」程度。統計手法やN数の詳細は本文に回す
- [4] Contributions：番号付きリストでも、"We show that ..., that ..., and that ..." のような散文での明示的列挙でもよい。**形式は問わないが、何が発見/貢献かが読み取れることが必須**
- [5] 意義：1文

> **Note:** Abstractでは番号付き箇条書きは必須ではない。散文でも、各contributionが独立した節として読み取れれば OK。ただし Introduction の末尾では番号付き箇条書きが必須である点に注意（Introでは読者が結論を数えて確認できることが重要）。

> **実証研究（システム提案が主題でない論文）の場合:** [2] は「何と何を、どんな場面で比べたか」という比較の骨格を 1〜2 文で書く。条件の細部ではなく、比べた単位（例: 複数の属性を束ねた構成どうし）が読めればよい。全体は「背景、目的、主要な発見」を高い視点で述べる。

## 鍵は「その問題はなぜ問題か」

参考: rkmtlab「アブストラクトの書き方」(https://scrapbox.io/rkmtlab/アブストラクトの書き方)、Nature の summary paragraph の型。

5 部構成の各部は、次の問いに答える。括弧内は、うまく書けたときの査読者の受け止め方。

| 部 | 答える問い | 査読者の受け止め方 |
|---|---|---|
| [1] 問題 | 一般に、なぜその問題に価値があるか。誰にとって嬉しいか | 確かに重要な問題だ |
| [1.5] なぜ問題か | なぜまだ解けていないか。どこが難しく、何が原因か。この論文は問題のどこに注力するか(従来はなぜだめだったか) | そこが原因だという着眼点に納得できる |
| [2] 手法 | [1.5] の原因に、どう対応したか | それならこの手法は理にかなっている |
| [3][4] 効果 | [2] が本当だと、どう検証し、どんな結果を得たか | 本当に効果があった |
| [5] 展望 | この成果で、どんな世界ができるか | いろいろ発展しそうだ |

- **[1.5] がこの論文のキーアイデアになる**。同じ問題でも、原因の見立てが違えば別の論文になる。「<既存の方法> が失敗するのは、<着眼点> を無視していたからだ」と書けるかを確かめる。「<組み合わせ> は未検討だ」だけでは、なぜ検討する価値があるかが伝わらない
- **[1] は広く、[1.5] で絞る**。[1] はジャンルとしての広い問題(誰の、なぜ必要な問題か)を言い、[1.5] でこの論文が解く範囲に絞る。論文が [1] のすべてを解く必要はない
- **[2] から逆算して [1.5] を書いてよい**。ただし [1.5] と [2] が対応していないと、「言っていることと、やったことが合っていない」と読まれる
- **主張は 3 行で言えるようにしてから書く**
- **実証研究の [1.5]**: 既存の知見が、本研究の対象とどこが違う条件で得られたか(媒体、やり取りの形、課題など)と、その違いで結果が変わりうる理由を書く。[2] はその違いを直接比べる実験の骨格にする

### Nature の summary paragraph の型(1 段落、200〜300 語)

```
背景(1〜2 文)         分野外の研究者にも分かる内容
詳しい背景(2〜3 文)   関連分野の研究者が把握できる内容
問題(1 文)            この論文で明らかにする問題
主旨(1 文)            "Here we show" などで始める
結果(2〜3 文)         先行研究との比較を含める
まとめ(1〜2 文)       結果を、より広い文脈に結びつける
展望(2〜3 文、任意)   読者の助けになるときだけ
```

### 倒置(手法から始める)は、閉じた場でだけ

専門性の閉じた研究会や、分野全体で非常に注目されている課題では、[2] から入る書き方([2] → [1] → [1.5])も使える。「それを言えば読者を掴める」と確信できる場合に限る。広い領域を扱う会議の論文では勧めない。

## 絶対に避けるべきパターン

### ❌ Anti-pattern 1: User studyの詳細を冒頭に置く

```
BAD:
"We conducted a within-subjects experiment with N participants 
comparing condition A and condition B across two factors..."
```

→ 読者は「で、何が新しいの？技術的貢献は？」となる。

### ❌ Anti-pattern 2: Contributionsが散文に溶け込んで境界が見えない

```
BAD:
"Our results show that factor A matters and factor B matters 
and they combine in interesting ways, and also something 
about factor C..."
```

→ 散文自体が悪いのではなく、**各contributionの境界が見えない**のが問題。
番号を振らなくても、"We show that X. We further demonstrate that Y.
Finally, we find that Z." のように **文単位で独立**させれば散文でも可。

### ❌ Anti-pattern 3: 評価の過度な詳述

```
BAD:
"In a within-subjects experiment crossing two levels of factor A 
(X vs. Y) with two levels of factor B (P vs. Q), with N=XX 
participants using method M for Z minutes, we show that..."
```

→ Abstractで実験デザインを細かく書く必要はない。Contributions（**何が分かったか**）を前に出す。

### ❌ Anti-pattern 4: 指標の結果を羅列する

```
BAD:
"<指標A> showed <効果1>. <条件X> improved <指標B> and <指標C>. 
<指標D> showed no significant effects; <指標E> was descriptive."
```

→ どの結果が中心なのかが読めない。Abstract は測定した指標の一覧ではない。
主要指標の発見 1〜2 点に絞り、副次指標の個別の結果は本文へ回す。

### ❌ Anti-pattern 5: 本文でしか定義されない語を裸で使う

```
BAD:
"<独自の構成概念> showed a <要因1>-by-<要因2> interaction: 
<条件ラベル> improved ..."
```

→ 独自に定義した構成概念や条件ラベルは、Abstract の時点では読者にとって未定義。
構成概念は 1 句で言い換え（"<構成概念>, i.e., <何を評定したものか>"）、条件はラベルではなく中身で書く
（`writing-principles-orchestrator` 原則18）。

### ❌ Anti-pattern 6: ギャップを「未検討」だけで書く

```
BAD:
"Prior work has shown <知見A> and <知見B>, but <組み合わせ> is unexplored."
```

→ 未検討なだけでは、なぜ検討する価値があるかが伝わらない。なぜ解けていないか(原因、または既存の知見が得られた条件との違い)を 1 文で書き、[2] の手法がその原因に対応するようにする。

## ✅ 推奨パターン（テンプレート）

```
[1] 問題提起:
<広い文脈>. <しかし>, <解決されていない根本的問題> remains challenging 
due to <根本的な理由>.

[1.5] 研究ギャップ:
Prior work has independently shown <既存知見A> and <既存知見B>, 
but <それらの組み合わせ / 境界条件> is unexplored.

[2] 技術的アプローチ（最重要）:
We address this gap by <作ったもの / 設計した実験プラットフォーム> 
that <鍵となる設計判断>, enabling <可能にしたこと>.

[3] 評価概要（簡潔に）:
Through <評価方法の一言要約>,

[4] Contributions（形式は自由、ただし境界を明示）:
we show that <発見1>, that <発見2>, and that <発見3>.
（または番号付きリストで箇条書きにしてもよい）

[5] 意義:
These results <先行知見との位置関係> and provide design implications 
for <応用領域>.
```

## Contributionsの書き方

各項目は以下の形式で：
- **結果を述べる動詞**: "we show that ...", "we demonstrate ...", "we reveal that ..."
- 「〜を提案する」ではなく「〜**であることを示した**」
- 抽象的な美化表現（"novel", "effective"）は避け、具体的な発見を書く

## チェックリスト

Abstractを書いた/直したあと、以下を必ず確認：

- [ ] 冒頭でUser studyの詳細（N、within-subjects、条件数など）を語っていないか？
- [ ] 技術的貢献（どういうシステム/手法/知見を作ったか）が構造の[2]で明確か？
- [ ] Contributionsの境界が読み取れるか？（番号付き、箇条書き、または文単位で独立した散文、いずれでもよい）
- [ ] 各Contributionが「結果/発見」として書かれているか？（手法説明だけになっていないか）
- [ ] 最後の1文が「この研究の意義」を示しているか？- [ ] [1.5] が「なぜまだ解けていないか(原因・着眼点)」を述べ、[2] の手法がそれに対応しているか？
- [ ] [1] が、誰にとってなぜ重要かを述べているか？
- [ ] 主張を 3 行で言えるか？

- [ ] 学会指定の文字数/語数に収まっているか？
- [ ] Abstractのcontributionsが、Intro最後のcontributions箇条書きと一致しているか？
- [ ] 指標の結果を羅列していないか？（主要な発見 1〜2 点に絞ったか）
- [ ] 独自の構成概念や条件ラベルを、定義なしで使っていないか？
- [ ] 主張の粒度が、実際に比べたもの（束ねた構成、単一の刺激）と合っているか？

## 実行時の手順

1. 既存のAbstractがあれば、まず上記5部構成に分解してみせる（どこに問題があるか明示）
2. 欠けている要素・順序が違う要素を指摘
3. 修正案を提示する際は、[1]〜[5]のラベルを付けて構造が見えるようにする
4. ユーザーに確認してから統合版を作成
5. 完成後、Introの最後のContributions箇条書き部分と整合していることを確認

## 関連Skill

- `introduction-orchestrator`: Abstractで示したContributionsはIntroの最後に箇条書きで再掲する必要がある
- `writing-principles-orchestrator`: 曖昧な最上級や断定表現の回避など、横断的ルール
