# image-full — 画像メインパターン

**用途:** デモスクリーンショット、操作画面、図解の見せ場。

**Marp ディレクティブ:** `<!-- _class: image-full -->`

## テンプレート

```
<!-- _class: image-full -->
## [キャプション]

![alt](./images/xxx.png)

<small>[補足説明]</small>
```

## デザインポイント

- 画像に `border-radius: 12px` + 薄い枠線が自動適用される
- キャプションは h2 で短く
- 補足は `<small>` タグでグレー表示
