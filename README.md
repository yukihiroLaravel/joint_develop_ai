# joint_develop_ai

チーム開発（共同開発）用のリポジトリです。チームのメンバーで分担して、投稿アプリ「Topic Posts」を作ります。まずはお手本アプリと同じ機能を目指し、そのあとはチームで決めたお題に合わせて、見た目や機能を自由に広げていきます。

- Laravel 13 / PHP 8.4 / MySQL 8.4
- Dockerで動きます（パソコンにPHPを入れる必要はありません）
- お手本アプリ：https://laravel-fly3.fly.dev/

## 起動方法

Docker Desktopを起動してから、次のコマンドを1つずつ打ちます。Laravel講座の環境（`laravel_application_ai`）が動いている場合は、同じポート番号を使うので、先にそちらを `docker compose stop` で止めてください。

```
git clone https://github.com/yukihiroLaravel/joint_develop_ai.git
cd joint_develop_ai
docker compose up -d
docker compose exec app php artisan migrate
```

初回は準備（ライブラリのインストール、`.env` の作成）に数分かかります。

- アプリ：http://localhost:8080
- Adminer（データベースを見るツール）：http://localhost:8088
  - サーバ：`db` ／ ユーザ名：`laravel` ／ パスワード：`password` ／ データベース：`laravel`

ポート番号がぶつかって起動できないときは、番号を変えて起動できます。

```
APP_PORT=18080 ADMINER_PORT=18088 docker compose up -d
```

## ブランチのルール

| ブランチ | 役割 | 例 |
|---|---|---|
| `main` | 開発の出発点。直接pushしない・プルリクエストも出さない | `main` |
| `develop_○○○` | チームのブランチ。**プルリクエストの出し先** | `develop_shiwasu_hor` |
| `feature/名前/機能名` | 1人が1つの機能を作るブランチ | `feature/yukihiro/user_register` |

`develop_○○○` の ○○○ は「開始した月_その年の干支」です。同時に2チーム以上あるときは `develop_a_○○○`・`develop_b_○○○` のように、チーム名が入ります。

## 作業の流れ

```
git checkout develop_○○○
git pull origin develop_○○○
git checkout -b feature/名前/機能名
（コードを書く・動作確認する）
git add ファイル名
git commit -m "#issue番号 機能名"
git push origin feature/名前/機能名
```

その後、GitHubでプルリクエストを作ります。**base（出し先）は、必ず自分のチームの `develop_○○○`** にしてください（最初は `main` になっています）。

## 注意

このリポジトリは誰でも見られます。`.env`・APIキー・パスワードなどは絶対にコミットしないでください。
