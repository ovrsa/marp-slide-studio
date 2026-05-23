# two-column — 2カラムパターン

**用途:** 比較（Before/After）、画像+テキスト並列。

**Marp ディレクティブ:** `<!-- _class: two-column -->`

## テンプレート（比較）

```
<!-- _class: two-column -->
## [比較タイトル]

<div>

**Before**
[従来のやり方の説明]

</div>
<div>

**After**
[新しいやり方の説明]

</div>
```

## テンプレート（画像+テキスト）

```
<!-- _class: two-column -->
## [セクションタイトル]

<div>

[テキスト説明]

</div>
<div>

![alt](./images/xxx.png)

</div>
```

## デザインポイント

- `<div>` で明示的にカラムを分割する（Marp の仕様）
- 左右の情報量はバランスを取る
- 画像を使う場合は右カラムに配置
