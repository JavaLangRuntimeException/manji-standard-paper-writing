# Research Reality Check(研究アイデアチェックリスト)

> 出典: 東京大学 Interactive Intelligent Systems Laboratory(矢谷浩司)「矢谷流研究アイデアチェックリスト / Research Reality Check」。
> コンセプトは **Think radically. Execute logically.** 原文の問いを MSPW 用に整理し、論文の章と査読者の対応を足した。
>
> **MSPW での使い方**
> - `paper-spec-orchestrator`: 新しい論文・大きな構成変更の前に、4 段(Idea → Execution → Devil's Review → Executive Summary)の答えを spec に書かせる
> - `paper-orchestrator`: Intake で `CLAUDE.md` に Executive Summary(30 秒説明と 1 文説明)が無ければ、Reality Check を先に勧める
> - 査読者 subagent(中核の `paper-reviewer1〜3` と専門の psych / perception / qual / domain): §3 Devil's Review の問いを、それぞれの担当分だけ査読の問いとして使う(下表)
> - 答えは**必ず書き下す**。頭の中で「大丈夫」と思っても書くと怪しい箇所が見つかる。答えだけ読んだ他人が研究の中身を理解できる具体性で書く。最後に第三者(ここではレビュアー subagent)に弱点を探させる

---

## 1. Think radically: Idea Overview

### What is your goal?
- この研究で達成したいこと・明らかにしたいことは何か。何を作る/改良する/調査するのか
- 他人が聞いて、作るシステムを理解できる具体性があるか
- 「達成した」「明らかにした」を**どう客観的に示すか**

### How radical?
- 「そんなことできるの!?」「そんな考え方あり!?」と思わせる点は何か
- 他と決定的に違うところを一言で言うと何か

### How unique?
- (システム)このシステム・技術にしかできないことは何か
- (調査)過去の調査がカバーせず、この調査だけがカバーする点はどこか

### Who cares?
- 誰が得をするのか。ユーザは誰で、どんな状況下にいるのか
- そのユーザは世の中に何人いるか。どのくらいの頻度でその状況に置かれるか。ユーザ層が狭すぎないか

### How passionate?
- どのくらい強くやりたいか。うまくいかなくても続けられる根拠は何か(spec には書かなくてよい。ユーザーに問う項目)

## 2. Execute logically: Execution Strategy

### How will you implement your system and/or run your study?
- どうやって実現するか。使える既存技術は何か。新たに開発すべき技術は何か
- どんな調査手法を使うか。その手法を正当化する理由は何か

### What will you need?
- 必要な機材・設備。使うサービス。データをどこから集めるか

### What are the classics?
- よくある解決法・一般的な手法は何か。そのメリットとデメリット

### Who are competitors?
- 競合技術、最新の関連技術、特に関連する研究は何か。そのメリットとデメリット

### What are your advantages?
- 既存技術と比べたメリットは何か
- 「効率」→ 何の効率か。計測できるか
- 「最適(optimal)」→ 何をどの指標で最適化し、本当にそれ以上がないと示せるか
- 「最高・最良(best)」→ どの指標で、本当に上限に達していると示せるか
- 「直感的(intuitive)」→ 定性的でなく定量的にどう示すか

### How will you confirm your advantages?
- どんな実験で優位性を示すか。何がどう良くなると仮定するか(仮説)
- 何を計測するか。客観的に計測できるか
- 考えられる実験条件と、絞り込んだ条件とその理由
- 条件は公平か。どう正当化するか
- 参加者は誰か。想定ユーザとずれていないか

### How do you make this happen?
- 締切の 1 か月前までに実装・調査を終えるスケジュール。間にある重要な締切
- 大きな項目 5〜7 個の開始・終了時期。無理があるなら目標を見直す

## 3. Criticize deeply: Devil's Review

「問題ない」とだけ答えない。**「こういう理由で問題ない」と論拠を書く**。答えながら §1・§2 を必要に応じて直す。

| 問い | 中身 | 主に突く査読者 |
|---|---|---|
| **Why does your idea really matter?** | 解決する問題は世の中でどれほど重要か。実現したらどんなインパクトがあるか。調査からどんな新しい知見が出るか | reviewer3 / psych(既知の心理学的効果の再現にとどまらないか) |
| **Aren't you just building toys?** | 見た目が面白いだけで役に立たないものではないか。実際に使うユーザはいるか、何人か。実社会で有益な応用は何か(無いならなぜ作るのか)。この手法でしかできないことは何で、ユーザはどれほど嬉しいか | reviewer3 / domain |
| **Aren't you solving toy problems?** | その問題は本当に重要か。研究のために課題を作り上げていないか。解決で誰がどの程度幸せになるか | reviewer3 / domain |
| **Isn't your system just all known?** | 既存技術の単なる組み合わせではないか。自明でない技術的貢献は何か。組み合わせ以上の効果を生むと言える根拠は何か | reviewer1 |
| **Aren't you working on a small delta?** | 既存研究への+αにすぎないのではないか。速度や精度の向上はユーザにどれほど効くか。incremental でなく innovative だと言わせる点はどこか | reviewer1 |
| **Are you really the right person?** | 似たことをやりそうなグループは誰か。他が簡単に追いつけない自分たちの強みは何か。必要な知識はあるか | reviewer1(論文上は「最も近い先行研究との差分」として現れる) |
| **Aren't you missing important related work?** | 直接関係する研究者を数名挙げられるか。直近の論文誌・会議を確認したか。古い文献に似たものは無いか。一番古い関連論文はどれか | reviewer1(漏れの探索は paper-researcher) |
| **Do your limitations make your system useless in reality?** | 非常に限られた状況でしか動かない/実験できないのではないか。そのまま世に出してもある程度運用できるか | reviewer2(実験の範囲)/ reviewer3(実用性)/ domain(導入の制約)/ perception(測定条件と実利用の差) |
| **Aren't you just designing your system however you like?** | 設計方針を理論立てて説明できるか。インタフェースデザインの論拠は何か。パラメタはどう決め、他の研究者を納得させられるか | reviewer1 / perception(知覚に関わるパラメタ) |
| **Aren't you cheating in your evaluations?** | 自分に有利な評価軸を使っていないか。他の評価軸は何で、なぜ使わないか。有利な状況・タスクを設定していないか。他のタスクや条件は何で、なぜ選ばないか。都合の良い参加者を選んでいないか、ターゲットとずれていないか | reviewer2 / psych(要求特性・操作チェック)/ qual(誘導的な質問)/ domain(対象者のずれ) |

## 4. State concisely: Executive Summary

### Explain your research in 30 seconds(→ Abstract)
次の 5 点を各 1〜2 文、全体 7〜8 文で:
1. 何をやろうとするのか
2. どんな問題を解決するのか
3. なぜその問題は重要なのか
4. 研究のユニークなところはどこか
5. アイデアにどんなメリットがあるのか

### Explain your research in one sentence(→ Title)
- キーワードが過不足なく入っているか
- 実際にやること・得られる結果に比べて誇張していないか
- 漠然としていないか(似た研究にも同じ文が使えないか)
- 逆に特定しすぎて研究を狭めていないか

---

## 論文の章との対応

| 論文 | Reality Check の答え | MSPW の担当 |
|---|---|---|
| Title | Explain your research in one sentence | `abstract`(タイトルは Abstract ライターの付随範囲) |
| Abstract | Explain your research in 30 seconds | `abstract` |
| Introduction | Why does your idea really matter? / Who cares? / key scenario / What is your goal? | `introduction` |
| Contributions | How radical? / How unique? | `introduction`(Abstract と数・順序を一致) |
| Related Work | What are the classics? / Who are competitors? / What are your advantages? | `related-work` |
| Implementation(Method / System) | How will you implement...? / What will you need...? | `method` |
| Experimental Design(User Study) | How will you confirm your advantages? | `user-study` |
| Limitations | Do your limitations make your system useless? への論拠つきの答え | `limitations` |

`submission-checklist.md`(`writing-principles-orchestrator` 配下)の Phase 0「3 行クレーム」(Mission / Solution / Evaluation)は、この Reality Check の §1(goal・unique)→ §2(confirm your advantages)を 3 行に圧縮したもの。両方を spec に書くときは、3 行クレームが Reality Check の答えと矛盾しないことを確かめる。
