# icon-list — アイコン付きリストパターン

**用途:** 箇条書きより視覚的に伝えたい場面。注意点・ポイント・メリット一覧など。絵文字アイコンで各項目の意味を瞬時に伝える。

**Marp ディレクティブ:** なし（デフォルトレイアウト）

## テンプレート

```
## [タイトル]

[キーメッセージ（1文）]

<div class="notice-list">
  <div class="notice-item">
    <div class="notice-icon">⚠️</div>
    <div>
      <div class="notice-title">[項目タイトル]</div>
      <div class="notice-text">[補足説明]</div>
    </div>
  </div>
  <div class="notice-item">
    <div class="notice-icon">✅</div>
    <div>
      <div class="notice-title">[項目タイトル]</div>
      <div class="notice-text">[補足説明]</div>
    </div>
  </div>
</div>
```

## 必要な CSS（frontmatter の style ブロックに追加）

```css
.notice-list { display: flex; flex-direction: column; gap: 12px; margin-top: 24px; }
.notice-item { display: flex; align-items: flex-start; gap: 16px; padding: 16px 20px; background: #FFFFFF; border-radius: 10px; border: 1px solid #e5e7eb; }
.notice-icon { font-size: 22px; flex-shrink: 0; line-height: 1.4; }
.notice-title { font-size: 19px; font-weight: 700; color: #111827; margin-bottom: 4px; }
.notice-text { font-size: 16px; color: #6b7280; line-height: 1.6; }
```

## デザインポイント

- 最大4項目。5項目以上は分割する
- アイコンは意味を持たせる（⚠️=注意、✅=OK、ℹ️=情報、❌=禁止 など）
- `notice-title` は必須。`notice-text` は省略可（タイトルだけでも成立する）
