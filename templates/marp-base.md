---
marp: true
html: true
style: |
  @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap');
  section { font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Hiragino Sans', sans-serif; font-size: 22px; font-weight: 400; color: #111827; background: #FAFAFA; padding: 64px 88px; line-height: 1.6; display: flex; flex-direction: column; justify-content: center; border-top: 3px solid #5e6ad2; }
  h1 { font-size: 40px; font-weight: 700; color: #111827; margin-bottom: 0.2em; }
  h2 { font-size: 30px; font-weight: 600; color: #111827; border-left: 4px solid #5e6ad2; padding-left: 16px; margin-bottom: 0.8em; }
  strong { color: #111827; font-weight: 700; }
  a { color: #5e6ad2; text-decoration: none; }
  ul { line-height: 2; margin-top: 0.4em; }
  li::marker { color: #6b7280; }
  ol li::marker { color: #5e6ad2; font-weight: 600; }
  code { background: #f3f4f6; padding: 0.2em 0.4em; border-radius: 4px; font-size: 0.9em; }
  blockquote { background: #FFFFFF; border: 1px solid #e5e7eb; border-radius: 12px; padding: 1em 1.5em; color: #111827; border-left: none; margin-top: 1.2em; }
  table { width: 100%; border-collapse: collapse; font-size: 20px; }
  table th { background: #f3f4f6; font-weight: 600; padding: 12px 16px; border-bottom: 2px solid #e5e7eb; text-align: left; }
  table td { padding: 12px 16px; border-bottom: 1px solid #e5e7eb; }
  table tr:last-child td { border-bottom: none; }
  small { color: #6b7280; font-size: 16px; }
  .img-placeholder { background: #f3f4f6; border-radius: 12px; border: 1px solid #e5e7eb; height: 280px; display: flex; flex-direction: column; align-items: center; justify-content: center; text-align: center; color: #6b7280; font-size: 16px; gap: 6px; }
  section.title { border-top: none; align-items: center; text-align: center; }
  section.title h1 { font-size: 46px; line-height: 1.3; border-left: none; padding-left: 0; }
  section.title p { color: #6b7280; font-size: 20px; margin-top: 0.6em; }
  section.two-column { display: grid; grid-template-columns: 1fr 1fr; gap: 40px; align-items: start; align-content: center; }
  section.two-column h2 { grid-column: 1 / -1; }
  section.closing { border-top: none; align-items: center; text-align: center; }
  section.closing h2 { border-left: none; padding-left: 0; }
  section.closing > p { color: #6b7280; font-size: 18px; margin-top: 24px; }
  section.closing .cta { background: #5e6ad2; color: #fff; border-radius: 20px; padding: 40px 60px; margin-top: 32px; }
  section.closing .cta p { color: #fff; font-size: 22px; line-height: 2; margin: 0; }
  section.closing .cta strong { color: #fff; }
  .workflow { display: flex; align-items: center; justify-content: center; gap: 32px; margin-top: 48px; }
  .wf-box { background: #FFFFFF; border: 2px solid #5e6ad2; border-radius: 20px; padding: 36px 44px; text-align: center; min-width: 200px; }
  .wf-num { font-size: 48px; font-weight: 700; color: #5e6ad2; line-height: 1; }
  .wf-label { font-size: 21px; font-weight: 600; color: #111827; margin-top: 10px; line-height: 1.4; }
  .wf-sub { font-size: 16px; color: #6b7280; margin-top: 6px; }
  .wf-arrow { font-size: 44px; color: #5e6ad2; font-weight: 300; flex-shrink: 0; }
  .chat { display: flex; flex-direction: column; gap: 16px; margin-top: 32px; }
  .chat-row { display: flex; flex-direction: column; }
  .chat-row.right { align-items: flex-end; }
  .chat-row.left { align-items: flex-start; }
  .chat-name { font-size: 14px; font-weight: 600; color: #6b7280; margin-bottom: 6px; }
  .bubble-user { background: #5e6ad2; color: #fff; border-radius: 18px 18px 4px 18px; padding: 14px 20px; font-size: 20px; max-width: 72%; line-height: 1.5; }
  .bubble-bot { background: #FFFFFF; border: 1px solid #e5e7eb; color: #111827; border-radius: 18px 18px 18px 4px; padding: 14px 20px; font-size: 20px; max-width: 72%; line-height: 1.5; }
  .card-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; margin-top: 32px; }
  .card { background: #FFFFFF; border: 1px solid #e5e7eb; border-radius: 14px; padding: 24px 28px; }
  .card-title { font-size: 19px; font-weight: 600; color: #111827; margin-bottom: 6px; }
  .card-body { font-size: 17px; color: #6b7280; line-height: 1.5; }
  .before-after { display: grid; grid-template-columns: 1fr 1fr; gap: 24px; margin-top: 1em; }
  .ba-box { border-radius: 12px; padding: 1.2em 1.5em; font-size: 20px; line-height: 1.7; }
  .ba-box.before { background: #fff7f7; border: 1px solid #fecaca; }
  .ba-box.after { background: #f0f9ff; border: 1px solid #bae6fd; }
  .ba-label { display: inline-block; font-size: 13px; font-weight: 700; padding: 2px 12px; border-radius: 20px; margin-bottom: 10px; letter-spacing: 0.05em; }
  .ba-box.before .ba-label { background: #dc2626; color: #fff; }
  .ba-box.after .ba-label { background: #5e6ad2; color: #fff; }
---

<!--
  ================================================================
  Marp Slide Studio — スライドテンプレート
  ================================================================

  【デザイン原則】
  1. 1スライド = 1メッセージ
  2. 箇条書きは最大4点。それ以上は分割する
  3. フロー・手順・比較は図/コンポーネントで表現する（テキスト矢印 → は使わない）
  4. タイトルに <br> タグを使わない
  5. 余白を意識する。要素が画面パンパンはNG

  【レイアウト一覧】（_class で指定）
  - title    : タイトルスライド（中央揃え）
  - （なし）  : 通常スライド（左揃え・縦中央）
  - two-column: 2カラム（h2 はフル幅）
  - image-full: 画像メイン
  - closing  : クロージングスライド（中央揃え + CTA ボックス）

  【コンポーネント一覧】
  - .workflow + .wf-box + .wf-arrow : ワークフロー図
  - .chat + .chat-row + .bubble-*   : チャット吹き出し
  - .card-grid + .card              : カードグリッド
  - .before-after + .ba-box         : Before/After 比較
  - .img-placeholder                : 画像プレースホルダー
  ================================================================
-->

<!-- _class: title -->
# タイトル（改行なし・簡潔に）

サブタイトル：このスライドで伝えること一言

{name} | {YYYY-MM-DD}

<!--
発表時の補足：
- 冒頭の問いかけをここに書く
-->

---

## 課題・現状認識（3点以内）

リード文：共感を引き出す一文。

- **ポイント1** — 補足説明
- **ポイント2** — 補足説明
- **ポイント3** — 補足説明

<!--
発表時の補足：
-->

---

## ワークフロー図の例

リード文：全体像を一言で。

<div class="workflow">
  <div class="wf-box">
    <div class="wf-num">1</div>
    <div class="wf-label">ステップ1</div>
    <div class="wf-sub">サブ説明</div>
  </div>
  <div class="wf-arrow">→</div>
  <div class="wf-box">
    <div class="wf-num">2</div>
    <div class="wf-label">ステップ2</div>
    <div class="wf-sub">サブ説明</div>
  </div>
</div>

<!--
発表時の補足：
-->

---

## カードグリッドの例

リード文：選択肢や活用シーンを並べるとき。

<div class="card-grid">
  <div class="card">
    <div class="card-title">カード1のタイトル</div>
    <div class="card-body">補足説明</div>
  </div>
  <div class="card">
    <div class="card-title">カード2のタイトル</div>
    <div class="card-body">補足説明</div>
  </div>
  <div class="card">
    <div class="card-title">カード3のタイトル</div>
    <div class="card-body">補足説明</div>
  </div>
  <div class="card">
    <div class="card-title">カード4のタイトル</div>
    <div class="card-body">補足説明</div>
  </div>
</div>

<!--
発表時の補足：
-->

---

## Before/After 比較の例

リード文：変化を対比で見せるとき。

<div class="before-after">
  <div class="ba-box before">
    <div class="ba-label">BEFORE</div>
    従来のやり方の説明
  </div>
  <div class="ba-box after">
    <div class="ba-label">AFTER</div>
    新しいやり方の説明
  </div>
</div>

<!--
発表時の補足：
-->

---

## 2カラムレイアウトの例（画像付き）

<!-- _class: two-column -->

<div>

説明テキストをここに書く。

- ポイント1
- ポイント2

</div>
<div>

<div class="img-placeholder">画像の説明<br><small>images/xxx.png</small></div>

</div>

<!--
発表時の補足：
-->

---

<!-- _class: closing -->

<div class="cta">
  <p><strong>{closing.headline}</strong></p>
  <p>{closing.body}</p>
  <p>{closing.contact}</p>
</div>

<!--
発表時の補足：
- closing は config.yml の内容を展開する
- 所要時間：約30秒
-->
