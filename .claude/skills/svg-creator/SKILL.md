---
name: svg-creator
description: スライドに埋め込むSVG図解を生成する。フロー・概念図・比較図など、テキストだけでは伝わりにくい構造を視覚化する。
---

# SVG Creator

Marp スライドに埋め込む SVG 図解を生成する。外部ツール不要。Claude が直接 SVG コードを生成して `images/` に保存する。

## 使いどき

以下の場面で使う。テキスト矢印（→）や箇条書きで済ませようとしていたら、このスキルを使って図にする。

| 場面 | 図の種類 |
|-----|---------|
| A → B → C の流れを説明する | フロー図 |
| 2つの概念の関係・包含・対比を示す | 概念図 |
| 3要素以上の構造を整理する | ボックス図 |
| Before/After を視覚的に対比する | 比較図 |

## 仕様

| 項目 | 設定値 |
|-----|-------|
| 出力先 | `images/[説明的な英語名].svg` |
| サイズ | `width="1100" height="380"` |
| フォント | `font-family: 'Inter', -apple-system, sans-serif` |
| カラーパレット | 下記のみ使用 |

### 使用可能カラー

```
#5e6ad2  — アクセント（ボーダー・強調・矢印）
#111827  — メインテキスト
#6b7280  — サブテキスト・補足
#FFFFFF  — ボックス背景
#f3f4f6  — 薄い背景・区切り
#e5e7eb  — ボーダー
```

パレット外の色は使わない。

## SVG 生成ルール

1. `viewBox="0 0 1100 380"` を必ず設定する
2. テキストは `font-size` を明示する（タイトル: 18px、本文: 15px、補足: 13px）
3. ボックスは `rx="12"` で角丸にする
4. 矢印は `marker-end` で矢頭を付ける。色は `#5e6ad2`
5. 余白を意識する。要素を詰め込まない

## フロー図テンプレート

3ステップのフロー図の基本構造：

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1100 380" width="1100" height="380">
  <defs>
    <marker id="arrow" markerWidth="10" markerHeight="7" refX="9" refY="3.5" orient="auto">
      <polygon points="0 0, 10 3.5, 0 7" fill="#5e6ad2"/>
    </marker>
  </defs>

  <!-- ボックス1 -->
  <rect x="60" y="120" width="240" height="120" rx="12" fill="#FFFFFF" stroke="#5e6ad2" stroke-width="2"/>
  <text x="180" y="168" text-anchor="middle" font-family="Inter, sans-serif" font-size="18" font-weight="600" fill="#111827">[ステップ1]</text>
  <text x="180" y="196" text-anchor="middle" font-family="Inter, sans-serif" font-size="14" fill="#6b7280">[補足]</text>

  <!-- 矢印 -->
  <line x1="300" y1="180" x2="390" y2="180" stroke="#5e6ad2" stroke-width="2" marker-end="url(#arrow)"/>

  <!-- ボックス2 -->
  <rect x="390" y="120" width="240" height="120" rx="12" fill="#FFFFFF" stroke="#5e6ad2" stroke-width="2"/>
  <text x="510" y="168" text-anchor="middle" font-family="Inter, sans-serif" font-size="18" font-weight="600" fill="#111827">[ステップ2]</text>
  <text x="510" y="196" text-anchor="middle" font-family="Inter, sans-serif" font-size="14" fill="#6b7280">[補足]</text>

  <!-- 矢印 -->
  <line x1="630" y1="180" x2="720" y2="180" stroke="#5e6ad2" stroke-width="2" marker-end="url(#arrow)"/>

  <!-- ボックス3 -->
  <rect x="720" y="120" width="240" height="120" rx="12" fill="#FFFFFF" stroke="#5e6ad2" stroke-width="2"/>
  <text x="840" y="168" text-anchor="middle" font-family="Inter, sans-serif" font-size="18" font-weight="600" fill="#111827">[ステップ3]</text>
  <text x="840" y="196" text-anchor="middle" font-family="Inter, sans-serif" font-size="14" fill="#6b7280">[補足]</text>
</svg>
```

## スライドへの埋め込み方

生成した SVG は `images/` に保存し、通常の画像として埋め込む：

```markdown
![フロー図: [説明]](./images/[ファイル名].svg)
```

two-column レイアウトと組み合わせる場合：

```markdown
<!-- _class: two-column -->
## [タイトル]

<div>

[テキスト説明]

</div>
<div>

![図: [説明]](./images/[ファイル名].svg)

</div>
```

## 生成後の確認

SVG 生成後、以下を確認する：

- [ ] テキストがボックスからはみ出していないか
- [ ] パレット外の色を使っていないか
- [ ] 矢印が正しい方向を向いているか
- [ ] スライドに埋め込んで余白が十分あるか
