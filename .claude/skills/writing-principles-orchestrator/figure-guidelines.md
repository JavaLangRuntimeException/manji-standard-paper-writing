# 論文図の作成規則（TVCG / HCI・CSCW 系）

> MSPW での位置づけ: ISMAR / IEEE VR / TVCG 投稿時の図表規範。`results` などのライターが図・キャプションを書くとき、
> `paper-reviewer3` が図表を査読するとき、`writing-principles` が投稿前パスで §13 を当てるときに読む。
> 節番号は原典のまま（原典の §8「因果推論・本研究固有のプロット」と §15「既存図の改善表」は特定論文向けのため削除）。

IEEE TVCG（Transactions on Visualization and Computer Graphics）を主ターゲットとし、
CHI・CSCW・UIST・VIS 等の HCI 系会議・ジャーナルの慣例を参考にしたガイドライン。

光学系（Optics Express 等）のガイドラインと共通する原則も多いが、
**HCI 系は可読性・アクセシビリティ・データの正直な表現を特に重視**する。

---

## 1. フォントと文字

- **フォントファミリー**: **サンセリフ**（Arial, Helvetica, Source Sans Pro）を本文と同系統で統一。matplotlib デフォルトの DejaVu Sans も許容。日本語が必要な場合は Noto Sans JP / Yu Gothic 等。
- **フォントサイズ**: **縮小後に 7–9 pt 相当**を維持。2カラム幅（7 in）図なら base 9 pt、1カラム幅（3.3 in）図なら base 8 pt 程度で作成。
  - IEEE 規定：縮小後 **6 pt 未満は不可**（査読で指摘される）
- **数式**: LaTeX 互換記号（`$\tau(\mathbf{x})$` 等）を使う。matplotlib は `usetex=False` でも内部 MathText で処理可能。
- **軸ラベル**: 物理量名 + 単位をスペースまたは角括弧で明示（「Completion time [s]」「SUS score」「Error rate [%]」）。

```python
plt.rcParams.update({
    'font.family': 'sans-serif',
    'font.sans-serif': ['Arial', 'Helvetica', 'DejaVu Sans'],
    'font.size': 9,
    'axes.labelsize': 9,
    'axes.titlesize': 10,
    'xtick.labelsize': 8,
    'ytick.labelsize': 8,
    'legend.fontsize': 8,
})
```

---

## 2. 軸と目盛り

HCI/可視化系は **Tufte 流の minimal axes** を好む傾向。光学系の「目盛り内向き・上下に目盛り」の規約とは異なる。

- **Spines**: 上・右の spine を除去（`ax.spines[['top','right']].set_visible(False)`）が VIS / CHI で主流。TVCG でも許容。
  - ただし散布図・ヒートマップなど4方向フレームが必要な場合はそのまま。
- **目盛り方向**: **外向き短ティック**（`direction='out'`）が HCI 慣例。光学系の内向きと違うので注意。
- **副目盛り**: 通常は不要。密度が必要な対数軸などでのみ。
- **グリッド**: 水平方向のみ薄いグリッド（`alpha=0.3`, `#DDDDDD`）を引くのが近年のベストプラクティス。
- **軸範囲**: データ範囲に合わせ、0 始まりは棒グラフのみに限定（折れ線では誤読を招くので避ける）。

```python
plt.rcParams.update({
    'xtick.direction': 'out',
    'ytick.direction': 'out',
    'xtick.top': False,
    'ytick.right': False,
    'axes.spines.top': False,
    'axes.spines.right': False,
    'axes.linewidth': 0.8,
    'axes.grid': True,
    'axes.grid.axis': 'y',
    'grid.alpha': 0.3,
    'grid.linewidth': 0.5,
})
```

---

## 3. 色とカラーパレット

HCI/可視化コミュニティは色選択に厳格。**色覚多様性・白黒印刷対応を前提**に設計する。

- **カテゴリカル**: **ColorBrewer Set2 / Dark2**、または **Okabe-Ito 8色パレット**（IEEE VIS アクセシビリティ・チュートリアル公式推奨）。
- **連続値（ヒートマップ・密度）**: **viridis, cividis, inferno, magma** を使用。**`jet` / レインボーは禁止**（知覚的に非等間隔、色覚多様性非対応）。
- **色数**: 1パネルに **カテゴリ 7 以上は避ける**。超える場合はパネル分割または small multiples に。
- **白黒印刷対応**: 色だけでなく **マーカー形状・線種（実線/破線/点線）・ハッチング**で冗長符号化。
- **色覚多様性検証**: [Coblis](https://www.color-blindness.com/coblis-color-blindness-simulator/) または Python の `colorspacious` でシミュレーション推奨。

```python
# Okabe-Ito パレット（色覚多様性対応）
OKABE_ITO = ['#E69F00', '#56B4E9', '#009E73', '#F0E442',
             '#0072B2', '#D55E00', '#CC79A7', '#000000']

# ColorBrewer Set2（定性カテゴリカル）
import seaborn as sns
palette = sns.color_palette('Set2', n_colors=4)
```

---

## 4. 図のサイズとレイアウト

TVCG / VGTC クラスのカラム幅に合わせる。

- **1カラム幅**: 3.3 in（約 8.4 cm）
- **2カラム幅**（`figure*`）: 7.0 in（約 17.8 cm）
- **カラム間隔**: 0.17 in（`vgtc.cls` で定義）
- **アスペクト比**: 黄金比（1:1.618）または 4:3。縦長になりすぎない。
- **マルチパネル**: `(a), (b), (c)` ラベルを**左上に太字**で配置。matplotlib なら `fig.text(0.0, 0.95, '(a)', fontweight='bold')` 相当。
- **余白**: `bbox_inches='tight'` で最小化。ただし切り詰めすぎないよう目視確認。

```python
# 1カラム幅の単一パネル
fig, ax = plt.subplots(figsize=(3.3, 2.2))
# 2カラム幅のマルチパネル
fig, axes = plt.subplots(1, 2, figsize=(7.0, 3.0))
```

---

## 5. ファイル形式と解像度

- **第一選択**: **PDF（ベクタ）**。拡大縮小で劣化しない。matplotlib で `savefig('fig.pdf')`。
- **写真・スクリーンショット**: **PNG 非圧縮**（300 dpi 以上）または **TIFF (LZW)**。
- **禁止**: JPEG（グラフ類）、低解像度ラスターの引き伸ばし。
- **IEEE 規定**:
  - Line art（グラフ・チャート）：**600 dpi 以上**
  - 写真・ハーフトーン：**300 dpi 以上**
  - Combination（文字＋写真）：**600 dpi**

```python
plt.rcParams.update({
    'figure.dpi': 150,
    'savefig.dpi': 600,
    'savefig.bbox': 'tight',
    'savefig.format': 'pdf',
})
```

---

## 6. 線グラフ・時系列プロット

- **線幅**: 縮小後に視認可能な **1.2–1.8 pt**
- **線種**: 手法/条件比較では実線/破線/点線で区別（色盲対応）
- **透明度**: 線が密集する場合 `alpha=0.6–0.8`
- **マーカー**: 線が少ない場合のみ、多い場合は混雑するため避ける
- **信頼区間**: `fill_between` で薄い帯（`alpha=0.2`）として表示

```python
ax.plot(x, y_mean, color='C0', lw=1.5, label='Method A')
ax.fill_between(x, y_low, y_high, color='C0', alpha=0.2)
```

---

## 7. 統計プロット（HCI 系で特に重要）

### 箱ひげ図・分布表示
- **外れ値**: `showfliers=False` とし、**strip/swarm で個別点を重ねる**（N < 50 なら全点表示が望ましい）
- **Raincloud plot**（violin + box + strip のハイブリッド）は CHI 2020 以降主流
- **点の色**: 箱の色と区別するため黒またはグレーに

### エラーバー
- **95% CI が CHI/CSCW の事実標準**（APA 7th 準拠）
- SE や SD を使う場合は**キャプションで明示**
- **ブートストラップ CI** も許容。`seaborn.barplot(ci=95, n_boot=1000)` 等
- エラーバーのキャップ（horizontal end-cap）は付けても省いても可

### 効果量の併記
- **p 値のみの提示は避ける**（CHI 査読で指摘される）
- Cohen's d, Cliff's delta, odds ratio, risk ratio 等を図中またはキャプションに併記

```python
# 分布の表示例
sns.boxplot(x='group', y='value', data=df, showfliers=False,
            palette='Set2', ax=ax, width=0.5)
sns.stripplot(x='group', y='value', data=df, color='black',
              alpha=0.4, size=3, jitter=0.2, ax=ax)

# 凡例の二重化を避ける
handles, labels = ax.get_legend_handles_labels()
n_groups = df['type'].nunique()
ax.legend(handles[:n_groups], labels[:n_groups])
```

---

## 9. キャプション

- **結論先行**: 図で見るべき主要発見を最初に述べる（例：「Hand 条件の完了時間は Controller 条件より短く、差は大きいターゲットほど縮む」）
- **その後にパネル説明**: 「(a) は…、(b) は…」
- **統計量の説明**: エラーバーが何を表すか、N は何か等
- **図中に詳細説明を詰め込まない** → キャプションに書く

---

## 10. アクセシビリティ

- **Alt text**: IEEE は 2023 年以降 accepted 原稿に Alt text 提供を義務化。ACM Digital Library 掲載時にも必須。LaTeX では `\includegraphics` のコメント等で準備。
- **色だけに頼らない**: WCAG 2.1 準拠。**形状・パターン・直接ラベル**で冗長化。
- **コントラスト比**: 前景・背景で 4.5:1 以上を確保。

---

## 11. やってはいけないこと

- **レインボーカラーマップ**（`jet`, `rainbow`）の使用
- **3D 棒グラフ・3D 円グラフ**（2D で十分）
- **切り取った y 軸**（差を誇張）の棒グラフ
- **凡例とデータの重なり**
- **低解像度ラスターの引き伸ばし**
- **影・グラデーション背景・3D 効果**等の装飾
- **軸ラベルの省略**（単位なし、物理量名なし）
- **p 値のみの報告**（効果量なし）
- **エラーバーが何を示すか不明確**

---

## 12. 推奨 rcParams 設定（HCI/TVCG 向け）

```python
import matplotlib.pyplot as plt

plt.rcParams.update({
    # Font
    'font.family': 'sans-serif',
    'font.sans-serif': ['Arial', 'Helvetica', 'DejaVu Sans'],
    'font.size': 9,
    'axes.labelsize': 9,
    'axes.titlesize': 10,
    'xtick.labelsize': 8,
    'ytick.labelsize': 8,
    'legend.fontsize': 8,

    # Axes (HCI 慣例: top/right spine 除去, 目盛り外向き)
    'axes.spines.top': False,
    'axes.spines.right': False,
    'axes.linewidth': 0.8,
    'xtick.direction': 'out',
    'ytick.direction': 'out',

    # Grid (薄い水平グリッド)
    'axes.grid': True,
    'axes.grid.axis': 'y',
    'grid.alpha': 0.3,
    'grid.linewidth': 0.5,
    'grid.color': '#DDDDDD',

    # Lines
    'lines.linewidth': 1.5,
    'lines.markersize': 5,

    # Figure / Output
    'figure.dpi': 150,
    'figure.constrained_layout.use': True,
    'savefig.dpi': 600,
    'savefig.bbox': 'tight',
    'savefig.format': 'pdf',
    'pdf.fonttype': 42,     # Type 42 (TrueType) for editability
    'ps.fonttype': 42,
})
```

---

## 13. TVCG 投稿前チェックリスト

投稿前に以下を確認する。

- [ ] 全ての図が PDF（ベクタ）として保存されているか
- [ ] 図内フォントが縮小後 7 pt 以上になるか
- [ ] カラム幅に対して figsize が適切か（1カラム 3.3 in / 2カラム 7.0 in）
- [ ] カラーマップに `jet` が含まれていないか
- [ ] 色盲シミュレーション（Coblis 等）でチェック済みか
- [ ] 白黒印刷でも識別可能か（線種・マーカー形状の冗長符号化）
- [ ] キャプションが結論先行で書かれているか
- [ ] エラーバーの意味（95% CI か SE か SD か）がキャプションに明記されているか
- [ ] p 値だけでなく効果量も併記されているか
- [ ] 各パネルに (a), (b), (c) ラベルが付与されているか
- [ ] Alt text が用意されているか（accepted 後の提出用）
- [ ] 1 図あたり 10 MB 以下か

---

## 14. 参考リンク

### 公式ガイドライン
- IEEE Author Center — Graphics: https://journals.ieeeauthorcenter.ieee.org/create-your-ieee-journal-article/create-graphics-for-your-article/
- IEEE TVCG Author Information: https://www.computer.org/csdl/journal/tg/author-guidelines
- VGTC Publication Guidelines: https://tc.computer.org/vgtc/publications/conference/
- ACM SIGCHI Guide to an Accessible CHI Submission: https://sigchi.org/conferences/author-resources/accessibility-guide/
- IEEE VIS — Making Your Publications Accessible: http://diglib.eg.org/handle/10.2312/evs20221516

### カラーパレット
- ColorBrewer 2: https://colorbrewer2.org/
- Okabe-Ito パレット解説: https://jfly.uni-koeln.de/color/
- viridis/matplotlib cmap gallery: https://matplotlib.org/stable/tutorials/colors/colormaps.html

### 検証ツール
- Coblis（色覚多様性シミュレータ）: https://www.color-blindness.com/coblis-color-blindness-simulator/
- IEEE Graphics Checker Tool: https://journals.ieeeauthorcenter.ieee.org/create-your-ieee-journal-article/create-graphics-for-your-article/use-the-graphics-checker-tool/

### スタイルガイド
- Claus Wilke『Fundamentals of Data Visualization』（無料オンライン版）: https://clauswilke.com/dataviz/
- Tamara Munzner『Visualization Analysis and Design』（VIS 教科書）

---
