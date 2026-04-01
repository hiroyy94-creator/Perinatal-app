# 周産期計算アプリ — PWA 公開手順

## ファイル構成
```
perinatal-pwa/
├── index.html      ← メインアプリ
├── manifest.json   ← PWA設定
├── sw.js           ← Service Worker（オフライン対応）
├── icon-192.svg    ← アプリアイコン（小）
└── icon-512.svg    ← アプリアイコン（大）
```

---

## 方法①：GitHub Pages（無料・最速・推奨）

### 所要時間：約20〜30分

1. **GitHubアカウント作成**
   - https://github.com にアクセスしてサインアップ

2. **新規リポジトリを作成**
   - 右上の「+」→「New repository」
   - Repository name: `perinatal-app`（任意）
   - Public を選択
   - 「Create repository」をクリック

3. **ファイルをアップロード**
   - 「uploading an existing file」をクリック
   - 5つのファイルをすべてドラッグ＆ドロップ
   - 「Commit changes」をクリック

4. **GitHub Pages を有効化**
   - リポジトリの「Settings」タブ
   - 左メニュー「Pages」
   - Branch: `main` / Folder: `/ (root)` を選択
   - 「Save」をクリック

5. **URLが発行される**
   - `https://[ユーザー名].github.io/perinatal-app/`
   - 数分後にアクセス可能になります

---

## 方法②：Vercel（より簡単・高速）

1. https://vercel.com にアクセスしてGitHubアカウントでログイン
2. 「Add New Project」→「Upload」
3. フォルダをそのままドラッグ＆ドロップ
4. 「Deploy」クリック → 即座にURLが発行される

---

## スマホへのインストール方法（チームへの案内）

### iPhone（Safari）
1. SafariでアプリのURLを開く
2. 下部の「共有」ボタン（四角に矢印）をタップ
3. 「ホーム画面に追加」をタップ
4. 「追加」をタップ → ホーム画面にアプリアイコンが出現

### Android（Chrome）
1. ChromeでアプリのURLを開く
2. 右上の「⋮」メニュー
3. 「アプリをインストール」または「ホーム画面に追加」をタップ

---

## オフライン動作について

Service Worker により、一度開いたあとはネットワークなしでも動作します。
計算ロジックはすべてブラウザ内で完結しているため、患者情報がサーバーに送信されることはありません。

---

## 注意事項

- このアプリは医療業務の補助ツールです。臨床判断は必ず担当医が行ってください。
- NT/T21リスクはFMF認定施設での正式スクリーニングの代替ではありません。
- 基準値は日本産科婦人科学会（JSUM）に準拠しています。
