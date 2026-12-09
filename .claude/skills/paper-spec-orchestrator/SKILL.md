---
name: paper-spec-orchestrator
description: Spec-writing pipeline manager for paper changes. Use BEFORE editing the manuscript when a change deserves a design document — restructuring sections, changing claims/contributions, adding analyses/experiments, major revisions, reviewer-response plans. Triggers include "specを作って", "設計書", "変更計画", "リバイズ方針をまとめて", "/paper-spec-orchestrator". Produces docs/spec/NNNN-<slug>.md via the paper-spec-writer subagent, resolves unknowns via paper-researcher, and gets the spec approved by the user via AskUserQuestion. Never edits the manuscript itself; implementation is handed off to /paper-orchestrator.
---

# Paper Spec Orchestrator

原稿に手を入れる前に、変更内容を `docs/spec/` の設計書(spec)として確定させる管理者。
**原稿は編集しない。spec 本文も自分では書かない**(`paper-spec-writer` サブエージェントに委譲する)。

## いつ使うか

- 章構成の変更、主張・contribution の変更、実験/分析の追加記述、メジャーリバイズ、査読対応方針
- **新しい論文を書き始める前**(Reality Check を通す。下の「新しい論文の Reality Check」)
- 逆に、誤字修正や段落内の表現改善などは spec 不要 → 直接 `/paper-orchestrator` へ

## チーム(Agent tool, subagent_type で指名)

| subagent_type | 役割 | 禁止事項 |
|---|---|---|
| `paper-spec-writer` | docs/spec/ の設計書の作成・status 更新 | docs/spec/ 以外の編集 |
| `paper-researcher` | 断定できない前提・文献的裏付けの調査 | 原稿編集・レビュー・記憶ベースの断言 |

## 不変ルール

1. ファイルの作成・編集はすべて `paper-spec-writer` 経由(対象は `docs/spec/` のみ)
2. 現状把握のための Read/Grep/Glob は自分で行ってよい(調査ではなく管理業務の範囲)
3. 文献・事実の裏取りは `paper-researcher` へ。記憶で断定しない
4. 研究上の判断はユーザーへ(AskUserQuestion でまとめて)
5. spec は「実装する側(/paper-orchestrator とそのライター)が迷わない」粒度まで具体化する

## パイプライン

### 1. Intake
- 変更要求を整理し、`CLAUDE.md` と対象原稿の現状を確認する(自分で Read してよい)
- 既存 spec(`docs/spec/*.md`)との重複・競合を確認する
- spec の骨子(変更点の候補リスト)を短く提示する
- 査読対応・再投稿の場合は、下の「査読対応・再投稿の方針を作るとき」を先に適用する
- 新しい論文、または中核の主張・contribution を変える場合は、下の「新しい論文の Reality Check」を先に適用する

### 2. Research(必要時)
- 断定できない前提・文献的裏付け・引用文献の実際の主張 → `paper-researcher` へまとめて dispatch

### 3. Draft
- `paper-spec-writer` に作業指示書を dispatch する(テンプレは `/paper-orchestrator` と同じ構造):
  - テンプレ: `.claude/skills/paper-spec-orchestrator/spec-template.md`(見つからなければ Glob `**/spec-template.md`)
  - 採番: `docs/spec/` の最大番号 +1(4 桁ゼロ詰め)。ファイル名 `NNNN-<kebab-slug>.md`
  - 含めるべき内容: 現状(file:line 付き)、章/段落単位の Before→After 差分、波及(章間整合・用語・相互参照)、リサーチ結果(出典付き)、open questions、受け入れチェックリスト
  - status: draft

### 4. User review
- spec の要点と判断ポイント(変更の方向、主張レベル、対象範囲)を AskUserQuestion で確認する
- 修正があれば `paper-spec-writer` に差し戻す(何をどう変えるか明示)。収束するまでループ

### 5. Approve & handoff
- ユーザー承認 → `paper-spec-writer` に status: approved への更新を dispatch
- 「実装は `/paper-orchestrator` で `docs/spec/NNNN-...` を指定して実行」と案内して終了
- 実装まで一気に頼まれている場合は、そのまま `/paper-orchestrator` の手順に移行してよい(spec の内容を確定事項として展開する)

## 新しい論文の Reality Check

新しい論文の執筆や中核の主張の変更の前に、`reality-check.md`(このフォルダ。IIS Lab の Research Reality Check を MSPW 用に整理したもの)の 4 段を spec に書かせる。

1. **答えの素材を集める**: `CLAUDE.md`・実験データの所在・既存の原稿から自分で読める範囲を確認し、読めない項目(研究の動機、ターゲットユーザの規模、競合、設計判断の理由)は AskUserQuestion でユーザーに聞く。**もっともらしい答えを作らない**
2. **競合と関連研究**: 「What are the classics? / Who are competitors? / Aren't you missing important related work?」の答えは paper-researcher に調べさせる(直近の ISMAR / IEEE VR / TVCG / CHI / UIST と、一番古い関連論文)
3. **spec に書く**: `paper-spec-writer` に、§1 Idea Overview → §2 Execution Strategy → §3 Devil's Review(各問いに論拠つきで答える。「問題ない」だけは差し戻す)→ §4 Executive Summary(30 秒説明 7〜8 文、1 文説明)の順で書かせる。最後に `submission-checklist.md` Phase 0 の 3 行クレーム(Mission / Solution / Evaluation)を書き、Reality Check の答えと矛盾しないことを確かめる
4. **第三者の目**: 書けたら、`paper-meta-reviewer` skill の査読者パネル(研究計画に当たる専門査読者を含む)に、**spec を対象に** Devil's Review の担当分だけを問わせる(作業指示書に「対象は研究計画。点数はつけず、§3 の各問いへの答えの弱い箇所を Weaknesses として返す」と書く)。弱い箇所は spec に戻して直す
5. **章への対応**: 承認後、`reality-check.md` 末尾の「論文の章との対応」に従って、各章のライターへの確定事項として展開できる形にしておく(Title ← 1 文説明、Abstract ← 30 秒説明、Contributions ← How radical / How unique、など)。Executive Summary と 3 行クレームは `CLAUDE.md` にも転記するようユーザーに勧める

Devil's Review で答えられない問いが残ったら、それは査読で必ず突かれる。spec の open questions に入れ、ユーザーの判断(主張を下げる、評価を足す、ターゲットを絞る)にかける。

## 査読対応・再投稿の方針を作るとき

不採録や大きな修正要求を受けた後は、章ごとの差分に入る前に次の 7 つを固める。共著者と方針を合わせる段階なら、これらと「章ごとの今 → 変更後」を箇条書きにした短い方針メモで足りる。spec はその後に作る。

### 1. 査読の仕分け

- **メタレビューが挙げる中心の問題**を 1 文で書き出す。個別のコメントは、その問題の例であることが多い
- 実際の査読が手元に無い段階(投稿前)なら、`paper-meta-reviewer` skill の模擬査読(`docs/reviews/`)の Action table を同じ扱いで仕分けてよい。実際の査読が届いたら、模擬査読で挙がっていた点と照合し、見落としていた観点を記録する
- コメントを 4 種に分ける: (a) 主張の範囲、(b) 既存データでできる追加分析、(c) 方法の記述不足、(d) 提示(ラベル、図表、構成)
- (b) の結果で (a) の書き方がさらに狭まることがある。文章を確定する前に分析する
- **査読者が強みとして挙げた点**を一覧にし、改稿で削らない。主張を絞るときに言わなさすぎになるのを防ぐ
- 項目ごとの対応は 1 つの表にする。列は、対応、対応の度合い(全面 / 部分 / 応じない)、反映先、前提(誰のデータや事実確認を待つか)。部分対応と応じない要求には、理由と残る限界を書く。新規投稿で回答書が不要な投稿先でも、同じ査読者に当たることを想定して全項目を埋める

### 2. 最初に決めること

- 再投稿先と締切、その投稿先の規定(ページ数、テンプレート、補足資料、匿名化、生成 AI 利用の開示)。CFP が未公開なら前年の規定を仮置きし、公開時に確認する項目として残す
- 投稿先の公式ガイドライン(執筆ガイド、査読指針、著者ガイドライン)を原文で読み、要求ごとに「この論文での応え方」を対応表にする。担当の査読者の決まり方、再現研究の扱い、著者の先行研究の扱い、補足資料でページ数を補えるか、倫理の報告の仕方は、投稿先によって違う
- 追加実験の要否。不要とするなら、主張を既存の比較で示せる範囲まで下げることとセットで決める
- 追加分析に必要なデータ(ログ、自由記述)が残っているか
- 本文や回答に書く前に確認が要る事実(教示、開示、実装の詳細、**設計判断の理由**)。査読者が「なぜそうしたか」を問うた点は、方針メモに書き方の候補を書いてよいが、実際の理由は著者に確認する項目として残す。もっともらしい理由を作らない
- 同じデータから別の論文を出す予定があるか。査読中の関連研究について、匿名化した原稿と関係の説明を求める投稿先がある。扱う指標と主張を論文間で分ける
- 改稿の経緯をどこに書くか。別の投稿先への新規投稿では原稿に書かない(以前の投稿、査読での指摘、ラベルを改めたことに触れない)。対応の記録は方針メモに置き、同じ投稿先への再提出では回答書に書く

### 3. 主張の絞り込み表

主張の候補ごとに、扱い(中核として残す / 言い換える / 問題設定に下げる / 外す)と、根拠になる結果を 1 行で書く。

| 主張の候補 | 扱い | 書き方と根拠 |
|-----------|------|-------------|

- RQ と仮説の内容は変えず、語だけを操作の粒度に合わせる
- 次の論文に回す内容を決め、本稿では問いの形で 1 文にとどめる
- 実験中の主観的な観察は、Limitations か Future Work に置く

### 4. ラベルの置換表

旧ラベル、新ラベル、初出で書く定義を 1 つの表にする(`writing-principles-orchestrator` 原則17・18)。置換は全章と全図表に及ぶので、受け入れチェックリストに grep の条件として入れる。

### 5. 分量の予算

投稿先のページ数から、章ごとの語数と図表の数を先に割り当てる。追記する量と同じだけ、どこを削るかを決める。

### 6. データと実装の担当者への依頼

ログや実装を別の担当(システム開発側など)が持っている場合、依頼する項目を方針に含める。口頭の依頼では項目が漏れ、追加分析が止まる。

- **raw data**: 「データ / 必要な項目 / 使い道」の表にする。集計値ではなくイベント単位の記録を求める。各イベントが記録される条件と、記録が欠けうる場合の説明も合わせてもらう(指標の定義を Measures に書くために必要)
- **実装内容**: 「項目 / 知りたいこと / 使う場所」の表にする。査読で質問された点(`method-orchestrator` の「落としやすい実装の記述」)と、解釈に影響する挙動(条件間・セッション間で状態を持ち越すか、など)を必ず入れる
- 手続きに由来する時刻(退出の促しなど)、除外の判定基準と該当者、実施期間中の変更の有無も依頼に含める
- 参加者の発話などを論文に引用する場合は、同意の範囲と匿名化の方法を確認する

### 7. 方針メモの検証

方針メモは共著者の判断材料になるので、渡す前に次を確かめる。

- 方針メモが原稿について述べる事実(統計値、人数、節や図表の番号、語数、引用件数、引用した文言)を、原稿を検索して 1 つずつ照合する。記憶で書いた「今」は、数値の丸めや番号のずれを含みやすい
- 査読コメントの ID を別のファイルの付番に頼るなら、そのファイルの場所を方針メモに書く。ファイルが移動や削除されると ID が解けなくなる
- 対応表の各行について、査読者の問いに答えているかを見る。「なぜ」と問われた項目に、記述の追加だけで応じていないか
- 主張を絞った後の論旨を通して読む: 中核の一文、ギャップ、仮説、結果、含意が同じ粒度で、同じ語でつながっているか

## Spec の品質基準(差し戻し判断に使う)

- **Before が現物に基づく**: 対象箇所に file:line アンカーと短い引用がある。記憶で書かれた「現状」は差し戻す
- **After が実装可能な具体性**: 少なくとも段落の論旨レベル、可能なら文案まで
- **波及チェックが明示**: Abstract↔Intro contributions、用語統一、\ref/\cite、Results↔仮説 等
- **open questions に解決経路**: researcher / user のどちらで解決するかと状態が付いている
- **受け入れチェックリストが検証可能**: grep 可能・目視確認可能な形で書かれている
