---
name: layout-fix
description: Marp スライドをスクリーンショットで品質チェックし、表示崩れを自動修正する。
---

# Layout Fix

Marp スライドの表示品質を Playwright スクリーンショットで検証し、問題を自動修正する。

## 前提条件チェック

このスキルを実行する前に、以下を確認する：

1. **Marp CLI:** `marp --version` で確認。未インストールなら `npm install -g @marp-team/marp-cli` を案内して停止。
2. **Playwright:** `npx playwright --version` で確認。未インストールなら「Playwright が未インストールです。`npm install && npx playwright install chromium` で導入できます。スクリーンショットチェックなしで続行しますか？」と確認し、ユーザーが拒否した場合はスキップ。

## 実行フロー

### Step 1: HTML 変換

プロジェクトルートから実行：

```bash
marp --html slides/[target].md -o slides/[target].html
```

### Step 2: スクリーンショット撮影

Playwright で全スライドをキャプチャ。Node.js スクリプト：

```javascript
const { chromium } = require('playwright');
const path = require('path');
const fs = require('fs');

(async () => {
  const browser = await chromium.launch();
  const page = await browser.newPage({ viewport: { width: 1280, height: 720 } });
  const htmlPath = path.resolve(process.cwd(), 'slides/[target].html');
  await page.goto('file://' + htmlPath);

  const slides = await page.locator('section').count();
  if (!fs.existsSync('slides/screenshots')) fs.mkdirSync('slides/screenshots', { recursive: true });

  for (let i = 0; i < slides; i++) {
    await page.locator('section').nth(i).screenshot({
      path: 'slides/screenshots/slide-' + (i + 1) + '.png'
    });
  }

  await browser.close();
  console.log('Captured ' + slides + ' slides');
})();
```

### Step 3: AI 画像分析

スクリーンショットを Claude の Vision 機能で分析する。チェック項目：

| チェック項目 | 検出条件 | 重要度 |
|-------------|---------|--------|
| テキストはみ出し | テキストがスライド境界を超えている | CRITICAL |
| 文字の潰れ・欠け | テキストが背景色・他要素と重なって読めない | CRITICAL |
| 色の重複による視認性低下 | 文字色と背景色のコントラストが低く判読困難 | CRITICAL |
| テキスト切り捨て | 末尾が `…` で途切れている、またはボックス外にはみ出している | CRITICAL |
| 画像未表示 | alt テキストのみが表示されている | CRITICAL |
| レイアウト崩れ | カラムが意図通りに分かれていない | CRITICAL |
| 要素の重なり | ボックス・アイコン・テキストが意図せず重複している | CRITICAL |
| フォントサイズ | 本文が 18px 未満に見える | WARNING |
| 余白過多 | スライドの 60% 以上が空白 | WARNING |

### Step 4: 自動修正

問題が見つかった場合：

1. Markdown ソースを編集（テキスト削減・レイアウト変更・余白調整）
2. `marp --html` で再変換
3. Playwright で再スクリーンショット
4. 修正前後を比較して改善を確認

**最大リトライ：3回。** 3回で解決しない場合はユーザーに問題箇所のスクリーンショットを見せて手動判断を仰ぐ。

### Step 5: クリーンアップ

チェック完了後、一時ファイルを削除：

```bash
rm -rf slides/screenshots/ slides/[target].html
```
