# Team5 Inventory App

FastAPI + PostgreSQL + Docker Compose

## 概要

このプロジェクトは在庫管理システムです。以下の技術スタックで構成されています：

- バックエンド: FastAPI (Python)
- フロントエンド: React.js
- データベース: PostgreSQL
- コンテナ: Docker & Docker Compose

## 開発環境のセットアップ

### 前提条件

- Docker
- Docker Compose
- Git

### 初回セットアップ

1. リポジトリをクローン

```bash
git clone https://github.com/AE-1-Summer-Short-Internship-2025/team5.git
cd team5
```

2. Docker Compose でアプリケーションを起動

```bash
docker-compose up --build
```

3. アプリケーションにアクセス

- フロントエンド: http://localhost:3000
- バックエンド API: http://localhost:8000
- API 仕様書: http://localhost:8000/docs

**注意: アプリケーション起動時に自動でサンプルデータ（避難所 3 箇所、管理者、医薬品在庫）が挿入されます。**

### サンプルデータについて

アプリケーション起動時に以下のサンプルデータが自動挿入されます：

- **避難所**: 3 箇所（中央区、港区、新宿区）
- **避難所管理者**: 各避難所に 1 名ずつ
- **ユーザー**: 各避難所付近に 10 名ずつ（合計 30 名）
- **医薬品データ**: 各ユーザーに 3 つずつ医薬品情報
- **医薬品在庫**: 10 種類の医薬品（全て数量 0 で初期化）

**管理者ログイン情報:**

- 中央区避難所: `admin1@example.com` / `admin1pass`
- 港区避難所: `admin2@example.com` / `admin2pass`
- 新宿区避難所: `admin3@example.com` / `admin3pass`

**サンプルユーザーログイン情報:**

- 中央区付近: `user1-01@example.com` / `user1-01pass` ～ `user1-10@example.com` / `user1-10pass`
- 港区付近: `user2-01@example.com` / `user2-01pass` ～ `user2-10@example.com` / `user2-10pass`
- 新宿区付近: `user3-01@example.com` / `user3-01pass` ～ `user3-10@example.com` / `user3-10pass`

### 開発フロー

#### 通常の開発作業

```bash
# アプリケーションの起動
docker-compose up

# バックグラウンドで起動
docker-compose up -d

# ログの確認
docker-compose logs -f [service_name]

# アプリケーションの停止
docker-compose down
```

#### コンテナの個別操作

```bash
# 特定のサービスのみ起動
docker-compose up api  # バックエンドのみ
docker-compose up frontend  # フロントエンドのみ

# コンテナ内でのコマンド実行
docker-compose exec api bash  # バックエンドコンテナ内
docker-compose exec frontend bash  # フロントエンドコンテナ内
```

#### データベース管理

```bash
# バックエンドコンテナ内でデータベース管理コマンドを実行
docker-compose exec api python db_manager.py setup      # テーブル作成 + サンプルデータ挿入
docker-compose exec api python db_manager.py recreate   # テーブル再作成
docker-compose exec api python db_manager.py seed       # サンプルデータのみ挿入
docker-compose exec api python db_manager.py show       # テーブル一覧表示
```

### ファイル構成

```
team5/
├── docker-compose.yml          # Docker Compose設定
├── README.md                   # このファイル
├── backend/                    # FastAPIバックエンド
│   ├── Dockerfile
│   ├── requirements.txt        # Python依存関係
│   ├── main.py                 # メインアプリケーション
└── frontend/                   # Reactフロントエンド
    ├── Dockerfile
    ├── package.json           # Node.js依存関係
    ├── public/                # 静的ファイル
    └── src/                   # Reactコンポーネント
```

### 開発時の Tips

#### バックエンド開発

- FastAPI の自動リロード機能により、コード変更時に自動で再起動されます
- API 仕様書は http://localhost:8000/docs で確認できます

#### フロントエンド開発

- React の開発サーバーが起動し、コード変更時に自動でブラウザが更新されます
- ホットリロード機能が有効になっています

### Git 運用

- develop ブランチで作業を行い、機能ごとに動くものができたら main ブランチにマージ
