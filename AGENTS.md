# このリポジトリについて（AIアシスタント向けのルール）

このリポジトリは、チーム開発（共同開発）の練習で作る投稿アプリ「Topic Posts」です。
使っているのは「Laravel応用講座」で学んだ初心者の受講生で、複数人が同時に開発しています。

- お手本アプリ：https://laravel-fly3.fly.dev/

## 環境

- Laravel 13 / PHP 8.4。PHP・Composer・MySQLはすべてDockerのコンテナの中で動いています
- **パソコン本体にPHPやComposerをインストールしないでください**
- コマンドはコンテナに入らず、リポジトリのフォルダで次の形で実行します
  - `docker compose exec app php artisan ...`
  - `docker compose exec app composer ...`
- 起動：`docker compose up -d`／停止：`docker compose stop`
- 画面：http://localhost:8080 ／ Adminer（DBの確認）：http://localhost:8088

## チーム開発のルール

- `main` と `develop_` で始まるブランチの上では、コードを変更しないでください。変更する前に `git branch` で今のブランチを確認し、`feature/名前/機能名` でなければ、受講生に伝えてください
- 変更するのは、担当しているissueに必要なファイルだけにしてください。関係のないファイルの整形・名前の変更・リファクタリングはしないでください（ほかのメンバーの変更とぶつかる原因になります）
- すでに共有されている（`develop_` のブランチに入っている）マイグレーションファイルは書き換えず、新しいマイグレーションを作ってください
- `composer.json` に新しいライブラリを足すときは、その前に受講生に理由を説明してください
- コンフリクトを直すときは、どちらかの変更を勝手に消さず、両方の変更の意味を説明してから、直し方を提案してください

## 説明のしかた

- 日本語で、初心者にわかるように説明してください。専門用語には短い説明を添えてください
- コードを変更したら、どのファイルの何を変えたのかと、その理由を説明してください

## 守ってほしいこと

- 削除系の操作（`php artisan migrate:fresh`・`migrate:rollback`・`migrate:reset`、ファイルやフォルダの削除、`git reset --hard`、`git push --force`、ブランチの削除）は実行せず、受講生に「自分で打ってください」と伝えてください
- `php artisan migrate` などを実行する前は、何をするコマンドかを説明してください
- `.env` の中身やAPIキーを表示したり、コミットしたりしないでください
- Gitのコミット・push・merge、プルリクエストの作成は、受講生に頼まれたときだけ行ってください

## このアプリで使う書き方（Laravel応用講座と同じ）

- ユーザー登録・ログインは Laravel Fortify（画面はBladeで自作）
- 見た目は Bootstrap 5（CDNで読み込み）。npm・Viteのビルドは使わない
- ルートは `[PostController::class, 'index']` の形
- バリデーションはフォームリクエスト（`php artisan make:request`）
