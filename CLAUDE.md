# Marp Slide Studio — Claude 向けガイド

このプロジェクトはコンテキスト駆動の Marp スライド自動生成プロジェクト。トピック・受け手・目的を読み取って、品質の高いスライドを生成する。

## スライドを作るとき

`.claude/skills/slide-generator` スキルを使う。コンテキストブリーフ（`topics/*.md`）または会話に貼られたコンテキストから、構成案 → 生成 → デザインレビュー → E2E チェック → ユーザー確認の流れを自動で回す。

## デザインルール

- 共通原則: `.claude/rules/slides/design-rules.md`
- スタイルガイド: `style-guide/`（patterns.md / colors.md / typography.md / theme.css / layouts/）

## 発表者・締めの差し替え

`config.yml` がプロジェクト固有設定。表紙フッターと closing CTA を差し替える際はここを読む。テーマ依存のテンプレ文言（社内用語・特定サービス名）をスライド本文に勝手に持ち込まないこと。

## 出力ルール

- 出力先: `slides/YYYY-MM-DD-<slug>.md`
- 一時ファイル（HTML・スクリーンショット）は最終提示後に削除する
- スピーカーノートは Marp の `<!--   -->` で書く。先頭文字に `_` を使わない（ディレクティブと競合する）
