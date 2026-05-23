# grid-3 — 3カラムカードパターン

**用途:** 3つの要素を均等に並べたい場面。機能比較・3つのポイント・3択など。

**Marp ディレクティブ:** なし（デフォルトレイアウト）

## テンプレート

```
## [タイトル]

[キーメッセージ（1文）]

<div class="card-grid-3">
  <div class="card">
    <div class="card-title">[タイトル1]</div>
    <div class="card-body">[説明1]</div>
  </div>
  <div class="card">
    <div class="card-title">[タイトル2]</div>
    <div class="card-body">[説明2]</div>
  </div>
  <div class="card">
    <div class="card-title">[タイトル3]</div>
    <div class="card-body">[説明3]</div>
  </div>
</div>
```

## 必要な CSS（frontmatter の style ブロックに追加）

```css
.card-grid-3 { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 14px; margin-top: 24px; }
.card-grid-3 .card { padding: 18px 20px; }
.card-grid-3 .card-title { font-size: 17px; font-weight: 600; color: #111827; margin-bottom: 6px; }
.card-grid-3 .card-body { font-size: 15px; color: #6b7280; line-height: 1.6; }
```

## デザインポイント

- 3カラムはカード内のテキスト量に注意。1カードあたり3行以内に収める
- 4つ以上の要素は `card-grid`（2カラム）または分割を検討
- キーメッセージはカードの上に1文で添える
