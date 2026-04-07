# 🇯🇵 W杯2026 日本代表 26名メンバー予想メーカー

2026年FIFAワールドカップに挑むサッカー日本代表26名を予想し、フォーメーションを組んでシェアできるWebアプリです。

## 🚀 デプロイ手順（Vercel）

### 方法1: GitHub経由（推奨）

1. **GitHubにリポジトリを作成**
   - GitHub.com で新しいリポジトリを作成（例: `wc2026-japan`）
   - Public でOK

2. **このフォルダをpush**
   ```bash
   cd wc2026-app
   git init
   git add .
   git commit -m "initial commit"
   git branch -M main
   git remote add origin https://github.com/あなたのユーザー名/wc2026-japan.git
   git push -u origin main
   ```

3. **Vercelでデプロイ**
   - [vercel.com](https://vercel.com) にログイン（GitHubアカウントで）
   - 「Add New Project」→ 先ほどのリポジトリを選択
   - Framework Preset: `Vite` を選択
   - 「Deploy」をクリック → 数十秒で公開完了！

4. **カスタムドメイン（任意）**
   - Vercelのダッシュボード → Settings → Domains
   - 好きなドメインを設定可能

### 方法2: Vercel CLI

```bash
npm install -g vercel
cd wc2026-app
npm install
vercel
```

## 📝 デプロイ後にやること

### 1. SHARE_URLを差し替え
`src/App.jsx` 内の以下の行を実際のURLに変更：
```
const SU="https://wc2026-japan.vercel.app";
```
→ Vercelが発行した実際のURL（例: `https://wc2026-japan.vercel.app`）に変更

### 2. OG画像を追加
`public/og-image.png` にSNSシェア用のサムネイル画像（1200x630px推奨）を配置。
これがないとSNSでシェアした時に画像が表示されません。

### 3. Google Analytics（任意）
アクセス解析が必要なら `index.html` の `<head>` 内にGAタグを追加。
追加した場合はプライバシーポリシーも更新してください。

## 🔧 ローカル開発

```bash
npm install
npm run dev
```

## 📁 ファイル構成

```
wc2026-app/
├── index.html          # HTMLテンプレート（OGPメタタグ含む）
├── package.json        # 依存関係
├── vite.config.js      # Vite設定
├── public/
│   └── og-image.png    # OG画像（要追加）
└── src/
    ├── main.jsx        # エントリーポイント
    └── App.jsx         # アプリ本体
```

## ⚖️ ライセンス・免責

- 本サービスはファンメイドの非公式コンテンツです
- JFA・FIFA・各クラブとは一切関係ありません
- 選手データは公開情報に基づいています
