# closing — 締めパターン

**用途:** スライドの最後。次のアクションへの誘導 CTA。

**Marp ディレクティブ:** `<!-- _class: closing -->`

## テンプレート

`config.yml.closing` を展開する。`headline` / `body` / `contact` の3要素。

```
<!-- _class: closing -->

<div class="cta">
  <p><strong>{closing.headline}</strong></p>
  <p>{closing.body}</p>
  <p>{closing.contact}</p>   <!-- contact が空なら段落自体を出力しない -->
</div>

<!--
発表時の補足：
- 「気軽にどうぞ」のトーンで締める
- 連絡先・予約方法を口頭で補足する
-->
```

## デザインポイント

- CTA はアクセント色背景の `.cta` ボックスにまとめる
- 白文字で視認性を確保
- スピーカーノートで締め方のガイドを入れる
- closing の文言は **必ず `config.yml.closing` 由来**。汎用「困ったら相談してください」を勝手に書かない

## 上書きルール

コンテキストブリーフに closing 指定がある場合は、そちらを優先する。例：

```markdown
## closing
カスタム CTA：「来週のキックオフ会議で詳細を詰めましょう」
```

この場合は `config.yml.closing` ではなく、上記の指定を `.cta` 内に展開する。上書きしたことをユーザーに一言知らせる。
