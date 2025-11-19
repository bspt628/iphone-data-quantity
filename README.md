# iphone-data-quantity

HIS Mobileのデータ通信残量をスクレイピングして取得するFlask APIサーバー

## 📱 概要

このプロジェクトは、HISモバイルのWebサイトから現在のデータ通信残量を自動取得し、JSON形式で提供するAPIサービスです。iPhoneのScriptableウィジェットやショートカットアプリから簡単に呼び出すことができ、データ残量をリアルタイムで確認できます。

## ✨ 主な機能

- **自動ログイン**: HISモバイルのマイページに自動的にログインしてデータ残量を取得
- **API認証**: パスワードベースの認証で不正アクセスを防止
- **CORS対応**: iPhoneアプリやWebアプリから直接アクセス可能
- **日本時間（JST）対応**: 取得時刻を日本時間で表示
- **軽量設計**: Vercelの250MB制限に最適化された構成
- **データ使用量分析**: API呼び出しによるデータ消費量を分析するツール付き

## 🛠 技術スタック

- **Python 3.x**
- **Flask 3.1.0** - Webフレームワーク
- **Beautiful Soup 4.12.3** - HTMLパーサー
- **Requests 2.31.0** - HTTPライブラリ
- **pytz 2023.3** - タイムゾーン処理
- **python-dotenv 1.1.1** - 環境変数管理
- **Vercel** - サーバーレスデプロイメント

## 🚀 セットアップ

### 1. リポジトリのクローン

```bash
git clone https://github.com/yourusername/iphone-data-quantity.git
cd iphone-data-quantity
```

### 2. 依存関係のインストール

```bash
pip install -r requirements.txt
```

### 3. 環境変数の設定

プロジェクトルートに `.env` ファイルを作成し、以下の環境変数を設定します：

```env
# HISモバイルのログイン情報
HIS_USERNAME=your_his_mobile_username
HIS_PASSWORD=your_his_mobile_password

# API認証パスワード
API_PASSWORD=your_secure_api_password
```

### 4. ローカル実行

```bash
python api/index.py
```

サーバーは `http://localhost:5000` で起動します。

## 📡 API使用方法

### エンドポイント

```
GET /?password=YOUR_API_PASSWORD
```

または、Authorizationヘッダーを使用：

```bash
curl -H "Authorization: Bearer YOUR_API_PASSWORD" https://your-domain.vercel.app/
```

### レスポンス例

**成功時:**
```json
{
  "balance": "999MB",
  "time": "2025-07-22 18:48"
}
```

**エラー時:**
```json
{
  "error": "パスワードが正しくありません"
}
```

### iPhoneのScriptableから使用

```javascript
const url = "https://your-domain.vercel.app/?password=YOUR_API_PASSWORD"
const req = new Request(url)
const res = await req.loadJSON()
console.log(`データ残量: ${res.balance}`)
console.log(`取得時刻: ${res.time}`)
```

## ☁️ Vercelへのデプロイ

### 1. Vercelプロジェクトの作成

Vercel CLIまたはGitHub連携でデプロイ可能です。

### 2. 環境変数の設定

Vercelのダッシュボードで以下の環境変数を設定：

- `HIS_USERNAME`
- `HIS_PASSWORD`
- `API_PASSWORD`

### 3. デプロイ

```bash
vercel --prod
```

## 📊 データ使用量分析

API呼び出しによるデータ消費量を分析するツールが含まれています：

```bash
python data_usage_analysis.py
```

### 分析結果の例

- **初回リクエスト**: 約3.9 KB（TLSハンドシェイク含む）
- **2回目以降**: 約0.45 KB
- **1日3回チェック**: 月間約0.037 MB
- **1時間毎チェック**: 月間約0.31 MB

💡 **結論**: どの使用頻度でもデータ消費量は無視できるレベルです。

## 🔒 セキュリティ

- **API認証**: パスワードベースの認証により不正アクセスを防止
- **環境変数**: 認証情報は環境変数で安全に管理
- **HTTPS**: Vercelにより自動的にHTTPS通信が有効化
- **CORS制限**: 必要なヘッダーのみを許可

⚠️ **注意**: `API_PASSWORD`は強力なパスワードを設定してください。

## 📁 プロジェクト構成

```
iphone-data-quantity/
├── api/
│   └── index.py              # メインのFlask APIサーバー
├── data_usage_analysis.py    # データ使用量分析ツール
├── requirements.txt          # Python依存関係
├── vercel.json              # Vercel設定ファイル
├── .env                     # 環境変数（gitignore対象）
└── README.md                # このファイル
```

## 🤝 貢献

プルリクエストを歓迎します。大きな変更の場合は、まずissueを開いて変更内容を議論してください。

## 📝 ライセンス

このプロジェクトはMITライセンスの下で公開されています。

## 📞 サポート

問題が発生した場合は、GitHubのissueで報告してください。
