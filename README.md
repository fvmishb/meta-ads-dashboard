# Meta広告ダッシュボードシステム

## 概要
Meta広告のインサイトと結果を可視化するダッシュボードシステムです。
Looker Studioによるビジュアル化とDifyによるAI分析機能を統合しています。

## アーキテクチャ
```
Meta Ads API → Data Processing → Google Spreadsheet → Looker Studio → Dify AI Analysis
```

## 必要な準備物

### 1. Meta広告関連
- [ ] Meta for Developers アカウント
- [ ] Meta Ads API アクセストークン
- [ ] 広告アカウントID
- [ ] アプリID

### 2. Google関連
- [ ] Google Cloud Platform アカウント
- [ ] Google Sheets API 有効化
- [ ] Google Drive API 有効化
- [ ] サービスアカウントキー
- [ ] Google Spreadsheet（テンプレート作成）

### 3. Dify関連
- [ ] Dify アカウント
- [ ] API キー
- [ ] ワークフロー設定

## セットアップ手順

### 1. 環境構築
```bash
# Python環境の確認
python3 --version

# 必要なライブラリのインストール
pip install facebook-business google-api-python-client pandas requests schedule
```

### 2. 設定ファイルの準備
```bash
# 環境変数ファイルの作成
cp .env.example .env
# .envファイルを編集してAPIキーを設定
```

### 3. 実行
```bash
# データ収集の実行
python src/data_collector.py

# ダッシュボードの確認
# Looker Studioでダッシュボードを開く
```

## ファイル構成
```
meta-ads-dashboard/
├── src/
│   ├── data_collector.py      # Meta Ads API連携
│   ├── sheets_handler.py      # Google Sheets連携
│   ├── dify_integration.py    # Dify AI連携
│   └── utils.py              # ユーティリティ関数
├── config/
│   └── settings.py           # 設定ファイル
├── templates/
│   └── spreadsheet_template.json  # Spreadsheetテンプレート
├── docs/
│   └── SPECIFICATION.md      # 詳細仕様書
└── README.md
```

## 注意事項
- APIキーは絶対にGitにコミットしないでください
- .envファイルは.gitignoreに含めてください
- 本番環境では適切なセキュリティ設定を行ってください
