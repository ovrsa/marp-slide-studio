# Marp Slide Studio

> Claude Code と [Marp](https://marp.app/) で「コンテキストを渡すだけ」で品質の高いプレゼンスライドを半自動生成するスターターキット。

素材（PRD・議事録・URL・PDF など）と「受け手・狙い・時間」を渡すと、Claude Code が構成案 → 生成 → デザインレビュー → スクリーンショットによる表示チェック → 修正までを自動で回す。

特定テーマや業界に依存しない汎用構成。プロダクト紹介・技術解説・社内勉強会・提案資料・教育コンテンツなど、トピックの種類を問わず使える。

## 特徴

- **コンテキスト駆動** — 受け手・目的・時間からスライド構成を組み立てる
- **承認フロー** — 構成案をテーブルで提示し、承認後に自動で本文生成へ進む
- **デザインガード** — `style-guide/` と `design-rules.md` で一貫した見た目を強制
- **セルフチェック** — E2E スクリーンショットで表示崩れを検出し自動修正
- **差し替え容易** — 発表者情報・締めの CTA・テーマカラーを `config.yml` / `theme.css` で集中管理

## Requirements

- [Claude Code](https://claude.ai/claude-code)
- [Marp CLI](https://github.com/marp-team/marp-cli) — `npm install -g @marp-team/marp-cli`
- Node.js v18+
- （任意）Playwright — E2E スクリーンショットチェック用 `npm install`

## クイックスタート

```bash
# 1. このディレクトリで Claude Code を起動
cd marp-slide-studio
claude

# 2. 発表者情報を設定（初回のみ）
# config.yml を開いて speaker.name / closing CTA を編集

# 3. コンテキストを用意（次節）して Claude に依頼
```

## ワークフロー

スライド作りに必要な2要素を分けて渡す。

- **コンテキスト**: 素材ファイル/URL を **Claude に読ませる**（パス指定 or 貼り付け）
- **目的**: 受け手・狙い・時間を **手で書く**（Claude が推測できない情報）

### 1. Claude にスライド生成を依頼する

```
~/work/foo/PRD.md と ~/work/foo/retro.md を読んで、
slide-generator skill でスライドを作って。

目的:
- 受け手: エンジニア5名（プロダクト背景は未共有）
- 目的: 来週のキックオフ前に全員が同じ理解を持つ
- 時間: 20分
- トーン: neutral
```

入力フォーマットの詳細は `templates/context-brief.md` を参照。

ファイルパス・URL・既存 PDF・会話への直接貼り付けを組み合わせ可能。短い議事録なら貼り付けでも十分。

### 2. 構成案を承認する

Claude が枚数・タイトル・レイアウトの一覧をテーブルで提示する。

```
| # | レイアウト  | タイトル | 要旨 |
|---|------------|---------|------|
| 1 | title      | ...     | ...  |
| 2 | agenda     | 目次    | ...  |
...
```

問題なければ `ok` と返す。修正があれば指示する。**ここまでがユーザー作業。以降は Claude が自動で進む。**

### 3. 画像を渡す（任意）

操作画面・グラフ等のスクリーンショットがあれば `images/` に保存してファイル名を伝える。スキップ可。

### 4. 仕上がりを確認する

Claude が E2E スクリーンショットを撮ってセルフチェック完了後に提示する。修正があれば伝える。

```
3枚目のタイトルを「〇〇」に変えて
4枚目を two-column レイアウトにして
```

「完了」と言うまで反復。

## 出力

`slides/YYYY-MM-DD-<slug>.md` に保存。

```bash
# ブラウザプレビュー（ライブリロード）
marp --preview slides/YYYY-MM-DD-<slug>.md

# HTML 書き出し
marp slides/YYYY-MM-DD-<slug>.md -o slides/YYYY-MM-DD-<slug>.html

# PDF 書き出し
marp slides/YYYY-MM-DD-<slug>.md --pdf -o slides/YYYY-MM-DD-<slug>.pdf
```

## ディレクトリ構成

```
marp-slide-studio/
├── README.md
├── CLAUDE.md              # Claude 向けエントリポイント
├── config.yml             # 発表者・closing CTA・既定トーン
├── package.json           # Playwright 依存
├── .claude/
│   ├── rules/
│   │   └── slides/
│   │       └── design-rules.md
│   └── skills/
│       ├── slide-generator/    # オーケストレーター
│       ├── slide-style-rector/ # デザイン原則
│       ├── layout-fix/         # E2E スクリーンショットチェック
│       └── svg-creator/        # 図解 SVG 生成
├── style-guide/
│   ├── theme.css          # Marp テーマ CSS（frontmatter にインライン展開）
│   ├── patterns.md        # レイアウトパターン一覧
│   ├── colors.md          # カラーパレット
│   ├── typography.md      # フォント体系
│   └── layouts/           # 各レイアウトの単独ドキュメント
├── templates/
│   ├── marp-base.md       # Marp スライドの土台テンプレート
│   └── context-brief.md   # トピック入力フォーマット
├── topics/                # ユーザーが書くコンテキストブリーフ
├── images/                # スライドに差し込む画像・SVG
└── slides/                # 生成済みスライド
    └── 2026-05-23-example-product-overview.md   # 動作確認用サンプル
```

> `.claude/settings.local.json`（個人ごとの権限許可リスト）は `.gitignore` 済み。`slides/` 配下の生成物（HTML / PDF / スクリーンショット）もコミット対象外。

## カスタマイズ

### 発表者・締めの差し替え

`config.yml` を編集：

```yaml
speaker:
  name: "あなたの名前"
  role: "あなたの肩書（任意）"
title_footer: "{role} {name} | {date}"
closing:
  headline: "ご相談ください"
  body: |
    質問や次のステップの相談は、いつでも歓迎です。
  contact: "your-email@example.com"
```

slide-generator はスライド生成時に `config.yml` を読み込み、表紙フッターと closing CTA に反映する。

### テーマカラーの差し替え

`style-guide/theme.css` のカラー変数（`#5e6ad2` がアクセント）を置き換える。`style-guide/colors.md` も合わせて更新する。

### 新しいレイアウトの追加

1. `style-guide/layouts/<name>.md` を追加
2. `style-guide/patterns.md` のパターン選択ガイドに行を追加
3. `style-guide/theme.css` に必要な CSS を追記

## ライセンス

なし（自由に複製・改変してよい）。配布時はあなたの責任で LICENSE を追加すること。
