# stat — 統計・数値強調パターン

**用途:** 数値データをインパクトある形で見せる場面。導入率・件数・削減時間など、大きな数字で事実を伝えたいとき。

**Marp ディレクティブ:** なし（デフォルトレイアウト）

## テンプレート（2〜3項目）

```
## [タイトル]

[この数字が何を意味するか、1文で文脈を与える]

<div class="stat-grid">
  <div class="stat-item">
    <div class="stat-num">95%</div>
    <div class="stat-label">利用継続率</div>
    <div class="stat-sub">2026年1〜3月実績</div>
  </div>
  <div class="stat-item">
    <div class="stat-num">1,200</div>
    <div class="stat-label">月間利用件数</div>
    <div class="stat-sub">前期比 +40%</div>
  </div>
  <div class="stat-item">
    <div class="stat-num">3分</div>
    <div class="stat-label">平均削減時間/件</div>
    <div class="stat-sub">従来比</div>
  </div>
</div>
```

## 必要な CSS（frontmatter の style ブロックに追加）

```css
.stat-grid { display: flex; justify-content: center; gap: 60px; margin-top: 40px; }
.stat-item { text-align: center; }
.stat-num { font-size: 56px; font-weight: 700; color: #5e6ad2; line-height: 1; }
.stat-label { font-size: 18px; font-weight: 600; color: #111827; margin-top: 10px; }
.stat-sub { font-size: 14px; color: #6b7280; margin-top: 4px; }
```

## デザインポイント

- 数値は最大3つ。4つ以上は情報が分散して印象が弱まる
- `stat-num` の数字は短く（4文字以内が理想）
- `stat-sub` で出典・期間・比較基準を必ず添える
- キーメッセージで「この数字が何を意味するか」を先に伝えてからカードを見せる
