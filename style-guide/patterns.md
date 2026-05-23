# レイアウトパターン一覧

スライド生成時にこのファイルを参照し、コンテンツに最適なパターンを選ぶ。
各パターンの詳細は `style-guide/layouts/` 配下のファイルを参照。

## パターン選択ガイド

| コンテンツの性質 | パターン |
|----------------|---------|
| スライドの1枚目 | `title` |
| 構成・目次 | `agenda` |
| テキスト主体の説明・概念 | `one-column` |
| Before/After・比較・画像+テキスト | `two-column` |
| 操作手順（テキストのみ） | `list` |
| スクリーンショット・操作画面 | `image-full` |
| 2つの要素をカードで並べる | `one-column` + `.card-grid` |
| 3つの要素をカードで並べる | `grid-3` |
| 注意点・ポイントをアイコン付きで列挙 | `icon-list` |
| 数値・統計をインパクトある形で見せる | `stat` |
| スライドの最後（CTA） | `closing` |

---

## 全パターン 動作コード

### title

```markdown
<!-- _class: title -->
# [タイトル（1行に収める）]

[サブタイトル]

{config.yml の title_footer を展開した文字列}
```

---

### agenda

```markdown
## 目次

1. **[トピック1]** — [補足]
2. **[トピック2]** — [補足]
3. **[トピック3]** — [補足]

> 所要時間：約 [X] 分
```

---

### one-column

```markdown
## [タイトル]

[キーメッセージ（1〜2文）]

> [補足情報をカード内にまとめる]
```

---

### two-column（比較）

```markdown
<!-- _class: two-column -->
## [タイトル]

<div>

**Before**
[従来のやり方]

</div>
<div>

**After**
[新しいやり方]

</div>
```

### two-column（テキスト+画像）

```markdown
<!-- _class: two-column -->
## [タイトル]

<div>

[説明テキスト]

> [補足]

</div>
<div>

![画像: [説明]](./images/xxx.png)

</div>
```

---

### list

```markdown
## [タイトル]

1. **[ステップ1]** [結果・補足]
2. **[ステップ2]** [結果・補足]
3. **[ステップ3]** [結果・補足]

> [所要時間や注意点]
```

---

### image-full

```markdown
<!-- _class: image-full -->
## [キャプション]

![alt](./images/xxx.png)

<small>[補足説明]</small>
```

---

### grid-3
※ frontmatter の style ブロックに `.card-grid-3` 系 CSS の追加が必要（`style-guide/layouts/grid-3.md` 参照）

```markdown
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

---

### icon-list
※ frontmatter の style ブロックに `.notice-list` 系 CSS の追加が必要（`style-guide/layouts/icon-list.md` 参照）

```markdown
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

---

### stat
※ frontmatter の style ブロックに `.stat-grid` 系 CSS の追加が必要（`style-guide/layouts/stat.md` 参照）

```markdown
## [タイトル]

[数字が何を意味するか、1文で文脈を与える]

<div class="stat-grid">
  <div class="stat-item">
    <div class="stat-num">[数値]</div>
    <div class="stat-label">[ラベル]</div>
    <div class="stat-sub">[出典・期間]</div>
  </div>
  <div class="stat-item">
    <div class="stat-num">[数値]</div>
    <div class="stat-label">[ラベル]</div>
    <div class="stat-sub">[出典・期間]</div>
  </div>
</div>
```

---

### closing

`config.yml.closing` の `headline` / `body` / `contact` を展開する。`contact` が空の場合はその段落を省略する。

```markdown
<!-- _class: closing -->

<div class="cta">
  <p><strong>{closing.headline}</strong></p>
  <p>{closing.body}</p>
  <p>{closing.contact}</p>   <!-- 空なら省略 -->
</div>
```

closing のテキストは **必ず `config.yml` 由来とする**。汎用「困ったら相談してください」を勝手に出力しない。コンテキストブリーフに closing 指定がある場合はそれを優先し、その旨をユーザーに一言知らせる。
