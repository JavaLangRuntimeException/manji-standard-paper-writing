---
name: user-study-orchestrator
description: Orchestrator skill for the User Study section - delegates writing to the user-study subagent (this file is the rulebook the subagent loads at startup), routes open questions to paper-researcher and reviews to the paper-meta-reviewer skill (core reviewer1-3 plus psych / perception / qual / domain specialists, ISMAR / IEEE VR style); the main conversation never writes prose itself. Use this skill whenever the user is writing, revising, or checking the User Study, Experiment, Evaluation, or Participant section of a paper. Triggers include "user study", "実験", "被験者実験", "evaluation", "experiment", "participants", "仮説", "hypothesis", "study design", "procedure", "measures", or "第4章". Also trigger when the user mentions standardized questionnaires, within-subjects, between-subjects, counterbalancing, or Latin Square. This skill enforces the standard HCI user-study structure (Participants / Study Design + Hypotheses / Measures / Procedure / Analysis) and requires explicit grounding of each hypothesis in prior work.
---

# Paper User Study Writing

学会論文のUser Study章を書くときに使うSkill。

## この skill の役目(オーケストレーション)

この skill はメイン会話で動く User Study 章のオーケストレーター。**メイン会話は本文を書かない**:

1. **執筆・修正** → `user-study` subagent に作業指示書(目的・対象範囲・確定/未確定事項)を Agent tool で dispatch する。subagent は起動時にこの SKILL.md を読み込む
2. **OQ の routing** → subagent が返す `[OQ-n]`(不明点)は `paper-researcher` へ、研究上の判断はユーザーへ(AskUserQuestion でまとめて)
3. **レビュー** → `paper-meta-reviewer` skill の「章単位の軽いレビュー」(この章を最も深く見る査読者 1 人。高重要度なら 2 人目も。投稿前はフルパネル + メタレビュー)に依頼し、所見の反映は再び `user-study` subagent へ
4. 複数章にまたがる作業・フルパイプラインは `/paper-orchestrator` へ

以下は本章の執筆ナレッジ(subagent が起動時に読み込む規範であり、reviewer の判定基準)。

## 必須の構造

```
\section{User Study}

[冒頭1段落]
  - System章で作ったシステムを使って何を評価するか
  - 独立変数と従属変数の概要

\subsection{Participants}
  - 人数、年齢（M, SD, range）、性別、関連経験
  - リクルート方法（大学メーリングリスト、SNS、クラウドワーカー等）
  - インクルージョン基準
  - 矯正視力の扱い（眼鏡・コンタクトが許容か、裸眼必須か）
  - 補償（金額 or 商品、あれば）

\subsection{Study Design and Hypotheses}
  - 実験デザイン（within-subjects / between-subjects）
  - 条件（図で示すことを推奨）
  - カウンターバランス（Latin Square など）
  - 仮説 H1, H2, ... (先行研究への引用付き)

\subsection{Measures}
  - 各従属変数をどう測るか（標準尺度＋引用、または自作質問）

\subsection{Procedure}
  - 時系列で: 入室 → インフォームドコンセント → 練習 → 本試行 × N → 質問紙 → 休憩 → ... → 退室

\subsection{Analysis}
  - 正規性の検定
  - 使用した統計手法とその条件
  - Post-hoc検定、補正法
  - 有意水準、使用ソフト、バージョン
```

## Participants の書き方（参加者間要因や除外がある場合）

- **条件別の内訳**: 人数、性別、年齢、関連経験を条件ごとに示す。全体の値だけでは、割り当て後の偏りを確認できない。刺激の属性（エージェントの性別表現など）と参加者の属性が絡みうるときは特に必要
- **除外**: 基準を数値で書き、理由別・条件別の人数を示す。基準と、分析に含めたデータの範囲が矛盾しないこと（「<時間> を超えたら除外」と書きながら、それを超える値が分析に残っている、など）
- **参加者フロー図**: 募集、参加、理由別の除外、条件別の最終人数を数字で示す標準的な形にする。セッションの時系列は別の図（または別のパネル）にする
- **サンプルサイズ**: 事前の検定力分析の人数と実際の人数が大きく違うときは、理由（除外を見込んだ募集など）と募集の停止規則を書く。データを見ながら人数を増やしていないことを明記する
- **検定力分析の記録**: 計算したときの設定（検定の種類、効果量、群の数、測定回数、相関）を残しておく。記録がなく、目標の人数を再現する設定を後から突き合わせた説明は、事前の検定力分析とは書かない。「計画値」と書き、最終の人数で検出できる効果の大きさを添える。検定力分析が対象にした効果（主効果か、交互作用か）が、仮説の検定と合っているかも確かめる
- **割り当てから分析まで**: 条件別に、割り当て、参加、除外（理由別）、分析の人数を示す。最終の人数が条件で開いているとき、除外が条件で偏ったのかどうかを読者が確かめられる。システムの不具合による除外は、条件と関係しうる。除外基準を決めた時期（結果を見る前か）も書く
- **順序のある設計**: 条件ごとの体験順の人数を示す
- **参加の形**: 実験室で行ったか、実験室の外（参加者の自宅など）か。機器は研究者が用意したか、参加者自身のものか。「オンラインで募集した」だけでは、読者は参加の形を判断できない。実験室の外で行ったなら、その形の前例を 1 文で引き、統制の弱さ（機器や姿勢の違い、監督の有無）を Limitations で扱う

## 仮説の書き方（最重要）

各仮説は必ず **先行研究に基づいた根拠付き** で書く。

### ✅ GOOD の型

```latex
We established the following hypotheses:
\begin{itemize}
    \item \textbf{H1}: <条件A> produces higher <従属変数> than <条件B>.
    \item \textbf{H2}: <要因X> produces higher <従属変数> than <要因Y>.
    \item \textbf{H3}: An interaction effect exists between <要因1> and <要因2>.
    \item \textbf{H4}: <効果Z> is enhanced under <条件>.
\end{itemize}

\noindent
\textbf{H1} and \textbf{H2} are based on prior findings that 
<根拠となる既存知見1>~\cite{...}, and that <根拠となる既存知見2>~\cite{...}.
\textbf{H3} follows from the possibility that <要因1> and <要因2> 
engage overlapping mechanisms that amplify each other.
\textbf{H4} is motivated by <既存知見3>~\cite{...}, while how 
<本研究の新しい観点> influences this effect remains unexplored.
```

### ポイント

- 仮説は **箇条書き** で明示
- 「A produces higher X than B」のような **比較形** で書く
- 各仮説に **引用付きの根拠** を別段落で説明
- 仮説数は Results の主効果・交互作用の数と対応させる

### 計画上の選択の理由は、本研究の問いから書く

- 要素を切り分けずに構成どうしを比べる、ある要因を参加者内にする、などの理由は、本研究の問いから書く。外の一般論（「一般に〜とされる」）で埋めない
- 問いを変えたら、理由も書き直す。古い問いに合わせた理由が Study Design に残りやすい
- 仮説を Introduction と Related Work で導いたなら、Study Design では「はじめにで述べた H1〜H3」と参照し、一覧と根拠を繰り返さない

## 条件名の付け方

条件は abbreviation で統一：

```
✅ GOOD:
- C1 (A1-B1): <要因A 水準1> × <要因B 水準1>
- C2 (A1-B2): <要因A 水準1> × <要因B 水準2>
- C3 (A2-B1): <要因A 水準2> × <要因B 水準1>
- C4 (A2-B2): <要因A 水準2> × <要因B 水準2>
```

図表で条件を言及するたびに同じ省略形で統一する。
本文中で長い条件名と省略形が混在しないように。

省略形を使うときの注意（`writing-principles-orchestrator` 原則17・18）：

- 省略形は **本文で** 定義する。表や図の中だけで定義しない
- 中身が推測できないコードより、短い語のラベルを優先する
- 複数の属性を束ねた条件に、High / Low のような順序ラベルを付けない
- ラベルを文の主語にしない（"<ラベル> improved ..." ではなく "Participants in the <ラベル> condition ..."）

## Measuresの書き方

各従属変数について、以下を明記：

1. **尺度名と引用** (標準尺度なら)
2. **項目数**
3. **リッカートの刻み**（もしあれば）
4. **スコア算出方法** (平均、合計など)

### ✅ GOOD の型

```
\item \textbf{<従属変数名>.} We used the <尺度名>~\cite{...}, 
extracting <N items on 構成概念A> and <M items on 構成概念B> 
(<共通項目があれば言及>). Each item was rated on a <X-point> 
Likert scale (1: <最小>, X: <最大>). We computed the <構成概念A> 
score as <算出方法>.
```

### 自作質問の扱い

標準尺度がない場合は、作る必要があった理由と、各項目が何を測るかを明示：

```
\item \textbf{<自作測定の対象>.} To examine <評価したい現象>, we 
created <N個の質問>. Each question was designed to assess 
<測定したい側面> and was rated on a <X-point> Likert scale...:
(1) <質問1>.
(2) <質問2>.
...
```

- 近い項目を使った先行研究があれば、先例として 1 文で添える（例: 「<対象> が <役割> にふさわしいか」を 1 項目で尋ねた研究）。先例が示すのは「この種の項目が使われてきた」ことまでで、自分の尺度の妥当性の根拠にはしない。妥当性を検証していないことは Limitations に書く。先例は、関連する文献の Measures を全文で読むと見つかる（abstract には出ない）

### 指標の役割を先に示す

指標が多い研究では、Measures の冒頭で **各指標の役割** を示す。これがないと、査読者はどの結果が中心なのかを判断できず、「指標の羅列」と読む。

```
役割の例:
- 主要（仮説を検定する指標）
- 副次（主要指標の内訳、関連する印象）
- 操作チェック
- 共変量・感度分析用
- 行動指標（ログ）
```

- 各指標について **なぜ選んだか、何を捉えるか、他の指標とどう関係するか** を 1 文で書く
- 一覧表にまとめる: 役割、項目数、出典、改変の有無（翻訳版の出典を含む）、信頼性係数
- **多義的な項目は、多義的だと書く**。1 項目の評定は複数の側面を拾いうる（「話し方」が声質、言い回し、内容のどれを指すか、など）
- **手続きが値を決めてしまう指標に注意する**。上限時間や退出の促しがある手続きでの滞在時間は、条件の効果ではなく手続きへの反応を測っている可能性がある
- 収集したデータの扱いを決める（`writing-principles-orchestrator` 原則19）

### 各指標を測る理由には、引用を付ける

- 理由の文には、その指標を同じ目的で使った先行研究か、その指標と評定や行動との関連を示した研究を引く。「関係しそうだから」だけで書かない
- 引用元の範囲（対象がロボットか、アバターか、エージェントか。対面か、画面か、VR か）を超えて当てはめるときは、"might" で書く
- 補足資料だけに載せる指標は、「探索的に測ったもので、本論文では解釈しない」と書く
- 全文を読めない文献は、DOI を一覧にして著者に入手を頼む。abstract だけで理由を書かない（`paper-researcher`）

### 操作チェックは「知覚」と「実装」の両方で

質問紙による操作チェック（参加者がそう知覚したか）だけでは、**条件が意図どおりに実装されたか**は分からない。
応答をその場で生成する条件（LLM など）では、内容が条件間で揃っていないので特に必要。

- 生成された出力を条件別に集計する: 意図した行動の出現頻度、禁じた行動の違反率、応答の長さ、情報量
- 判定を自動化する場合は、人手で検証したサンプルとの一致度を報告する
- 条件間で情報量や有用性も違っていたら、効果の解釈を「構成一式の差」に限定する

## Procedureの書き方

時系列で **参加者の動きを追えるように** 書く：

```
Participants firstly read and signed the consent form.
We then started task briefing.
Next, participants <装置の装着 / セットアップ>.

Before the main trials, participants completed a practice phase 
lasting up to <分数> minutes...

Participants then experienced the <条件数> experimental conditions 
in a counterbalanced order using a Latin Square design. In each 
condition, participants <主タスク> for <時間>.

After each trial, participants <質問紙記入 / 休憩>. Participants 
took a <時間> break to <理由>, and then they proceeded to the 
next condition.

The experimental protocol followed the guidelines provided by 
the ethics review committee at our institution. All participants 
provided written informed consent.
```

必須要素：
- **practice phase** があったか
- **試行時間** と **休憩時間** が明記されているか
- **自己ペース vs 強制ペース** か、なぜそうしたか（交絡要因への対処）
- 倫理審査への言及

追加で必ず書く要素（査読で質問された項目）：
- **参加者に伝えた内容**: 課題の教示、相手が AI やエージェントであること、何を評価する研究か
- **研究の目的をどこで、どう伝えたか**: 募集ページやメールで何を説明し、何（比べる条件や場など）を伏せたか。参加者が仮説を推測できた可能性は、Limitations の要求特性の項目と結ぶ
- **デブリーフィング**の有無と内容。条件に、参加者の認識を誘導する設定（人格や感覚を持つかのように振る舞う、など）が含まれるなら必須
- **装置と操作**: 機種、移動と入力の方法
- **参加者内要因の進行**: 各条件の後にどこで質問紙に答えたか（装置を外したか）、次の条件へどう移ったか
- 考察で使う前提（「自発的な利用」など）が、教示の内容と矛盾しないこと

## Analysisの書き方

```
We analyzed the data using <parametric/non-parametric手法> when 
the Shapiro-Wilk test confirmed normal distribution, followed by 
<post-hoc検定> with <補正法> as post-hoc tests. When normality 
was not met, we applied <代替手法>~\cite{...} with <対応する 
post-hoc>. All analyses were carried out in <ソフトウェア> 
(version <バージョン>), with statistical significance set at α = 0.05.
```

ページ数に制限があるときは、本文には主な解析環境（例: R）のバージョンだけを書き、パッケージのバージョンは補足資料に置く。

必須要素：
- [ ] 正規性検定の明記
- [ ] 正規性が満たされた場合／満たされなかった場合の両方の手法
- [ ] Post-hoc検定と補正法
- [ ] 使用ソフトウェアのバージョン
- [ ] 有意水準

追加の注意：
- 事前登録の有無と、仮説・主要指標・採点規則をいつ固定したかを書く
- 本文で扱う指標を絞っても、**多重比較の族は分析時の定義のまま**にする。絞った後の指標だけで補正し直すと、選択的な報告に見える。全指標の結果は補足資料に残す
- 多重比較の補正、共変量を加えた感度分析、モデル診断の報告は、査読者が強みとして挙げる点。削らずに 1〜2 文で本文に残す
- 主要な検定を終えた後に足す分析（頑健性の確認、最初の試行だけを使う参加者間分析、発話や行動の特徴づけ）は、**感度分析か記述的な分析として書き、確認的な検定に混ぜない**。確認的な検定は事前に決めた仮説だけ、という区別を Analysis で 1 文にする。「分析前に固定した」という記述と両立させるため
- **同じ対比を、複数の補正の族に入れない**。交互作用の分解と、条件対の比較の両方に同じ対比が入ると、補正後の p が族ごとに変わり、判定が食い違う。問いごとに族を 1 つ決め、重なる対比はどちらかに置く
- 参加者内で、同じ刺激を複数の文脈で評定させる設計（「この <文脈> に合うか」を文脈ごとに尋ねる、など）では、2 つ目以降の評定が最初の文脈との対比になりうる。**最初の文脈だけを使う参加者間分析**を頑健性の確認として入れ、時期と体験順の推定値も報告する
- 操作を体験していない参加者（対話を 1 度もしなかった、など）が分析に入っているなら、人数を示し、除いた場合の感度分析を加える
- 回数の指標（発話数、イベント数）は、0 が多く、ばらつきが平均に近い。正規分布を仮定したモデルではなく、回数のモデルを使う。少なくとも分布を示す
- 質問紙の回答を条件や文脈に対応づける方法を書く。参加者の自己申告（何回目かの回答）に頼ったなら、ログの時刻などで照合した結果も書く
- 残差の正規性が棄却された指標が多いとき、単一項目の尺度は順序モデルで判定が変わらないかを補足で確かめる
- 改稿で条件名を変えても、仮説の内容と検定は変えない。別の投稿先への新規投稿では、名称を改めたことを原稿に書かず、「分析前に固定した」という記述だけを残す（`writing-principles-orchestrator` 原則16 (e)）

## ❌ Anti-patterns

### Anti-pattern 1: 仮説に根拠がない

```
BAD:
"H1: A produces higher X."
(...仮説の根拠なし)
```

→ 先行研究にgroundされていない仮説は、査読で「なぜそう予測するのか？」と必ず指摘される。

### Anti-pattern 2: 参加者情報を隠す

```
BAD: "We tested students."
```

→ 人数、年齢（平均とSDと範囲）、性別、関連経験、は必須情報。

### Anti-pattern 2b: 矯正視力・リクルート方法の情報欠落

```
BAD:
"We recruited 24 participants."
```

→ reviewer は必ず「どうやってリクルートしたか」「視力矯正の条件は？」を質問する。
先回りして書く：

```
GOOD:
"We recruited 24 participants through the university mailing list. 
All participants had normal or corrected-to-normal vision 
(contact lenses were allowed inside the HMD; participants wearing 
glasses were excluded if the HMD did not fit over them)."
```

### Anti-pattern 3: Procedureの時間情報が抜ける

```
BAD: "Participants experienced the conditions."
```

→ 各条件何分か、休憩何分か、全体で何分か、は再現性のため必須。

### Anti-pattern 4: 仮説が曖昧

```
BAD: "H1: A might affect X."
```

→ 「higher / lower / different」のように方向性を明示。

## チェックリスト

- [ ] Participants, Study Design+Hypotheses, Measures, Procedure, Analysis の5つがあるか？
- [ ] 参加者の人数、年齢（M, SD, range）、性別、経験が明記されているか？
- [ ] リクルート方法が書かれているか？（大学メーリングリスト、SNS、クラウドワーカー等）
- [ ] 矯正視力の扱いが書かれているか？（corrected-to-normal vision、眼鏡の扱い等）
- [ ] 補償の有無が書かれているか？
- [ ] within-subjects / between-subjects が明示され、カウンターバランス方法も書かれているか？
- [ ] 仮説が番号付きで箇条書きされ、各仮説に引用付き根拠があるか？
- [ ] 条件名が省略形で統一されているか？
- [ ] 各Measureについて尺度・項目数・スコア算出が明記されているか？
- [ ] Procedureが時系列順で、各ステップの時間が書かれているか？
- [ ] 倫理審査に言及しているか？
- [ ] Analysisで正規性検定・使用手法・post-hoc・ソフトウェアバージョンが明記されているか？
- [ ] 参加者の属性と除外数を条件別に示したか？除外基準は数値で、分析に含めたデータと矛盾しないか？
- [ ] 事前の検定力分析の人数と実際の人数の差を説明したか？
- [ ] 指標の役割（主要、副次、操作チェック、共変量）と、出典・改変・信頼性の一覧があるか？
- [ ] 操作チェックが、参加者の知覚と、実装された出力の両方を確認しているか？
- [ ] 教示の内容（課題、相手が AI であること、評価の対象）とデブリーフィングを書いたか？
- [ ] 装置、移動と入力の方法、参加者内要因の進行（質問紙に答えた場所）を書いたか？
- [ ] 条件ラベルを本文で定義し、束ねた条件に順序ラベルを付けていないか？
- [ ] 参加の形（実験室か、実験室の外か。機器は誰のものか）を書いたか？
- [ ] 自作の尺度に、近い項目の先例を添えたか？先例を妥当性の根拠にしていないか？
- [ ] 割り当てから分析までの人数を、条件別・理由別に示したか？
- [ ] 検定力分析の設定は、計算したときの記録に基づいているか？
- [ ] 同じ対比が、複数の補正の族に入っていないか？
- [ ] 参加者内の文脈比較に、最初の文脈だけの分析と、時期・体験順の推定値を添えたか？

## 関連Skill

- `method-orchestrator`: System章と User Study章の独立変数の定義は完全に一致させる
- `results-orchestrator`: 仮説と結果は1対1で対応させる
- `writing-principles-orchestrator`: 曖昧な最上級の回避
