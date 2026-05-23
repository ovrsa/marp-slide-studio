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
  blockquote { background: #FFFFFF; border: 1px solid #e5e7eb; border-radius: 12px; padding: 1em 1.5em; color: #111827; border-left: none; margin-top: 1.2em; }
  small { color: #6b7280; font-size: 16px; }
  section.title { border-top: none; align-items: center; text-align: center; }
  section.title h1 { font-size: 46px; line-height: 1.3; border-left: none; padding-left: 0; }
  section.title p { color: #6b7280; font-size: 20px; margin-top: 0.6em; }
  section.two-column { display: grid; grid-template-columns: 1fr 1fr; gap: 40px; align-items: start; align-content: center; }
  section.two-column h2 { grid-column: 1 / -1; }
  section.closing { border-top: none; align-items: center; text-align: center; }
  section.closing h2 { border-left: none; padding-left: 0; }
  section.closing .cta { background: #5e6ad2; color: #fff; border-radius: 20px; padding: 40px 60px; margin-top: 32px; }
  section.closing .cta p { color: #fff; font-size: 22px; line-height: 2; margin: 0; }
  section.closing .cta strong { color: #fff; }
  .stat-grid { display: flex; justify-content: center; gap: 60px; margin-top: 40px; }
  .stat-item { text-align: center; }
  .stat-num { font-size: 56px; font-weight: 700; color: #5e6ad2; line-height: 1; }
  .stat-label { font-size: 18px; font-weight: 600; color: #111827; margin-top: 10px; }
  .stat-sub { font-size: 14px; color: #6b7280; margin-top: 4px; }
  .before-after { display: grid; grid-template-columns: 1fr 1fr; gap: 24px; margin-top: 1em; }
  .ba-box { border-radius: 12px; padding: 1.2em 1.5em; font-size: 20px; line-height: 1.7; }
  .ba-box.before { background: #fff7f7; border: 1px solid #fecaca; }
  .ba-box.after { background: #f0f9ff; border: 1px solid #bae6fd; }
  .ba-label { display: inline-block; font-size: 13px; font-weight: 700; padding: 2px 12px; border-radius: 20px; margin-bottom: 10px; letter-spacing: 0.05em; }
  .ba-box.before .ba-label { background: #dc2626; color: #fff; }
  .ba-box.after .ba-label { background: #5e6ad2; color: #fff; }
---

<!-- _class: title -->
# Marp Slide Studio

コンテキスト駆動で品質の高いスライドを半自動生成する

Your Name | 2026-05-23

<!--
発表時の補足：
- このサンプルは marp-slide-studio が出力するスライドの見本
- ユーザーは config.yml を編集して名前・締めを差し替えることから始める
-->

---

## このプロジェクトの位置づけ

コンテキスト（受け手・目的・キーメッセージ・時間・トーン）を渡すと、Claude が構成案からデザインレビュー、E2E チェックまで自動で進めてスライドを仕上げる。

> 特定テーマや業界に依存しない。プロダクト紹介・技術解説・社内勉強会・提案資料・教育コンテンツなど、トピックの種類を問わず使える。

<!--
発表時の補足：
- 1枚1メッセージの原則を体現したスライド
-->

---

## 自分で書くのと比べて

<div class="before-after">
  <div class="ba-box before">
    <div class="ba-label">BEFORE</div>
    レイアウト・配色・タイポを手で詰める。1スライドに情報を詰め込みすぎる。
  </div>
  <div class="ba-box after">
    <div class="ba-label">AFTER</div>
    コンテキストを渡すだけ。デザイン原則・E2E チェックが自動で適用される。
  </div>
</div>

<!--
発表時の補足：
- before/after で価値の差分を可視化する
-->

---

## 仕上がりまでの流れ

1. **コンテキストを書く** — `templates/context-brief.md` をコピーして埋める
2. **Claude に依頼** — 「topics/xxx.md でスライドを作って」
3. **構成案を承認** — 枚数とレイアウトのテーブルを確認して `ok`
4. **画像を渡す** — 必要なら `images/` に置く（任意）

> 以降の生成・デザインレビュー・E2E スクリーンショットチェックは自動で進む。

<!--
発表時の補足：
- ユーザー作業は 3 のステップで完結
-->

---

## 設計の効果

<div class="stat-grid">
  <div class="stat-item">
    <div class="stat-num">5〜12</div>
    <div class="stat-label">想定スライド枚数</div>
    <div class="stat-sub">時間に応じて自動調整</div>
  </div>
  <div class="stat-item">
    <div class="stat-num">3</div>
    <div class="stat-label">ユーザー作業ステップ</div>
    <div class="stat-sub">入力 → 承認 → 確認</div>
  </div>
  <div class="stat-item">
    <div class="stat-num">10+</div>
    <div class="stat-label">レイアウトパターン</div>
    <div class="stat-sub">title から closing まで</div>
  </div>
</div>

<!--
発表時の補足：
- 数値は例示。プロジェクトの実利用統計に置き換える想定
-->

---

<!-- _class: closing -->

<div class="cta">
  <p><strong>ご質問・ご相談はお気軽に</strong></p>
  <p>内容についての質問や次のアクションのご相談、いつでも歓迎します。</p>
</div>

<!--
発表時の補足：
- closing の文言は config.yml で差し替え可能
- 所要時間：約30秒
-->
