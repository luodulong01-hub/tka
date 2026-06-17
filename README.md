# 🎯 TKA チャットアプリ

シンプルで美しい 1対1 チャットアプリケーション

## ✨ 機能

- ✅ ユーザー登録・ログイン
- ✅ 1対1チャット
- ✅ メッセージ履歴
- ✅ ユーザーリスト（オンライン状態表示）
- ✅ リアルタイム通知（WebSocket）
- ✅ レスポンシブデザイン

## 🚀 セットアップ

### 必要なもの
- Node.js 14以上
- npm または yarn

### インストール

```bash
# 依存パッケージをインストール
npm install

# サーバーを起動
npm start
```

サーバーが起動したら、ブラウザで以下にアクセス：
```
http://localhost:3000
```

### 開発モード（自動リロード）

```bash
npm install -D nodemon
npm run dev
```

## 📁 ファイル構成

```
tka/
├── server.js           # Node.js WebSocket サーバー
├── package.json        # 依存パッケージ
├── public/
│   └── index.html      # フロントエンド（HTML+CSS+JS）
├── db.json             # データベース（自動生成）
└── README.md
```

## 🔧 技術スタック

- **フロントエンド**: HTML + CSS + バニラ JavaScript
- **バックエンド**: Node.js + Express + WebSocket（ws）
- **データベース**: JSON ファイル
- **認証**: ユーザー名 + パスワード（本番環境ではハッシュ化推奨）

## 💬 使い方

1. **ユーザー登録**
   - ユーザー名とパスワードを入力して「登録」ボタンをクリック

2. **ログイン**
   - 登録したユーザー名とパスワードでログイン

3. **チャット開始**
   - 左側のユーザーリストからユーザーを選択
   - メッセージを入力して「送信」（または Enter キー）

4. **ログアウト**
   - 左上の「ログアウト」ボタンをクリック

## 📝 API エンドポイント

### REST API

- `POST /api/register` - ユーザー登録
- `POST /api/login` - ユーザーログイン
- `GET /api/users` - ユーザーリスト取得
- `GET /api/messages/:userId1/:userId2` - メッセージ履歴取得

### WebSocket イベント

- `join` - WebSocket 接続時にユーザーを登録
- `chat` - メッセージ送信
- `userList` - ユーザーリスト更新通知

## 🎨 カスタマイズ

### ポート変更
```bash
PORT=8000 npm start
```

### 認証の強化（推奨）
`server.js` で bcrypt を使ってパスワードをハッシュ化することをお勧めします。

```bash
npm install bcrypt
```

## 📦 本番環境へのデプロイ

Heroku 例：
```bash
heroku create your-app-name
git push heroku main
```

Vercel 例：
- Vercel CLI をインストール
- `vercel` コマンドでデプロイ

## 🐛 トラブルシューティング

### WebSocket 接続エラー
- ブラウザのコンソールを確認
- ファイアウォール設定を確認
- サーバーが起動しているか確認

### データベースエラー
- `db.json` が正しく生成されているか確認
- ファイルシステムの権限を確認

## 📄 ライセンス

MIT

## 👨‍💻 作成者

luodulong01-hub

---

楽しいチャットライフを！🎉
