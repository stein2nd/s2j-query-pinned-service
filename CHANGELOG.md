# S2J Query Pinned Service - CHANGELOG

## unreleased

## 0.0.1 - 2026-12-21

### Added

* `.cursor/rules/japanese-locale.mdc`: Cursor エージェント向け日本語ロケールルール (中国語・簡体字語彙の混入防止。README、`docs/**`、CHANGELOG 等)
* `scripts/sync-package-lock-version.mjs` と npm `version:sync:lock` / `version:check:lock`: `package.json` の `version` を `package-lock.json` のルートバージョンに同期 (`--check` で差分のみ検証)
* `scripts/apply-heading-tags.py` と npm `docs:heading-tags`: `docs_mod/**`・`docs/**` の ATX 見出しに `{@<doc>:s…}` 形式のタグを付与 (`CHANGELOG.md` は対象外。コードブロック内、各ファイル先頭見出しも対象外)

### Changed

* **repo**: `.gitignore`: ローカル向け `*.code-workspace` を除外し、共有 `.cursor/rules/**` を追跡対象に含める
* **dev**: `@s2j/docs-linter` ^1.0.41、`package-lock.json` 更新 (公開 API、`src/` 変更なし)
* `composer.lock` の開発用依存を更新 (phpstan v2.4.0、phpunit v13.5.4、php-code-coverage v14.6.4、nikic/php-parser v5.10.0)
* `phpstan.neon` と `tests/bootstrap.php` を追加し、実装前でも `lint:php` が通るようにする
* `docs_mod/**` の見出しに安定タグを付与 (`docs:heading-tags`)

## 0.0.1 - 2026-11-20

### Changed

* `@s2j/docs-linter` を ^1.0.34に更新
* `composer.lock` の開発用依存を更新 (phpstan v2.3.7、phpunit v13.4.8、php-code-coverage v14.5.2、sebastian/version v7.1.0)

## 0.0.1 - 2026-11-07

### Changed

* `.github/workflows/docs-lint.yml` のランナーを `ubuntu-24.04` に固定。`actions/checkout` / `actions/setup-node` を v5に更新し、Node を v24に (非推奨 Annotation 対応)

## 0.0.1 - 2026-11-05

### Changed

* `@s2j/docs-linter` を ^1.0.32に更新
* `composer.lock` の開発用依存を更新 (phpstan v2.3.5、phpunit v13.4.6、php-code-coverage v14.5.1)

## 0.0.1 - 2026-10-29

### Changed

* `@s2j/docs-linter` を ^1.0.31に更新
* `composer.lock` の開発用依存を更新 (phpstan v2.3.4、phpunit v13.4.5)

## 0.0.1 - 2026-10-24

### Changed

* 対応 PHP の下限を v8.3に引き上げ (`composer.json`、`phpcs.xml.dist`)。[WordPress 必須要件](https://ja.wordpress.org/about/requirements/) に合わせる
* `.github/workflows/docs-lint.yml` に PHP v8.3の Composer 検証ジョブを追加
* `docs_mod/service_spec.md` に実行環境 PHP v8.3以上を記載
* `package.json` に PHP lint / テスト用 npm スクリプトを追加
* `@s2j/docs-linter` を ^1.0.30に更新

## 0.0.1 - 2026-10-15

### Changed

* `@s2j/docs-linter` を ^1.0.29に更新
* `composer.lock` の開発用依存を更新 (phpstan v2.3.1、phpunit v13.4.2、php-code-coverage v14.4.1、php-text-template v6.0.1、sebastian/version v7.0.1)
* `.textlintrc.json` の allowlist に `#status-…` を追加

## 0.0.1 - 2026-10-10

### Changed

* `docs_mod/service_spec.md` の実装順。「本 repo へ寄せる」を「本 repo に寄せる」に修正

## 0.0.1 - 2026-10-08

### Changed

* `docs_mod/service_spec.md` の「次」を「下記」、「とき」を「場合」に言い換える

## 0.0.1 - 2026-10-05

### Changed

* `docs_mod/service_spec.md` の設定表に、`show_ui` だけで `public` ではない CPT も含む、と記録
* メディアライブラリのピン留め列はプラグインが初版から出す。本ライブラリは列を知らない。出すかはサイト設定とタイプごとの除外で決まる

## 0.0.1 - 2026-10-04

### Changed

* `docs_mod/service_spec.md` で呼び出し側を [S2J Query Pinned](https://github.com/stein2nd/s2j-query-pinned) に確定し、プラグイン仕様への参照を追加。個別ピンのメタ名は `_s2j_pinned`
* プラグインの役割を、管理画面、オプション、メタ、Archive の `WP_Query` に限定
* `@s2j/docs-linter` を ^1.0.27に更新

## 0.0.1 - 2026-10-03

### Changed

* `@s2j/docs-linter` を ^1.0.26に更新
* `composer.lock` の PHPUnit 関連を更新 (phpunit v13.4.0、php-code-coverage v14.4.0、sebastian/environment v9.3.3)
* `.vscode/settings.json` の `npm.enableScriptExplorer` を外し、`json.schemaDownload.enable` を有効化

## 0.0.1 - 2026-10-01

### Changed

* `docs_mod/service_spec.md` の未決を決定に更新
    * 新規コンテンツタイプのデフォルトは off。未保存 (`null`) は off として読む
    * 一覧ごとの別ピンセットは持たない。タイプ off なら個別も off。タイプ on かつ上限未満の間は個別の on/off に従う
    * ピン同士の順序は日付の新しい順
    * ピン上限はアーカイブ表示件数の1/2 (切り捨て)。固定の初期値3とハード上限は持たず、設定画面に「2以上」の注意を常時出す
    * 上限超過のピンは操作時点で弾く。外すピンはダイアログで選ばせ、足りない件数を確定のそばに出す

## 0.0.1 - 2026-09-29

### Added

* 確定前のサービス仕様 `docs_mod/service_spec.md` を追加 (クエリーループでの一覧表示時にピン留めを優先し、残りを別条件で並べ替える。WordPress 非依存)
* `docs_mod/` に概要、コンセプト、設計原則、アーキテクチャー、実装タスク、実装状況、テスト仕様、テスト結果の文書枠を追加

### Changed

* `docs_mod/specs.md` からサービス仕様への参照を追加
* `.textlintrc.json` の allowlist に `kis-wordpress`、`s2j-query-pinned-service`、`s2j-content-dates-service` 等を追加

## 0.0.1 - 2026-09-28

### Added

* `composer.json` を追加 (v0.0.1、`s2j/query-pinned-service`)。PHP `>=8.0`、オートロードは `S2J\QueryPinnedService\` → `src/`
* 開発用依存に `phpunit/phpunit` ^13.1、`phpstan/phpstan` ^2.1、`squizlabs/php_codesniffer` ^4.0を追加

* `package.json` を追加 (v0.0.1)。説明はクエリーループでの一覧表示時にピン留めを優先し、残りの N 件を並べ替えるロジック (WordPress 非依存)
* ドキュメント lint を追加 (`@s2j/docs-linter` ^1.0.25、`npm run lint:docs`)
* npm v12以降向けに `.npmrc` の `allow-git=all` と `package.json` の `allowScripts` を追加

### Changed

* README の見出しを `S2J Query Pinned Service` に変更
* `.gitignore` を Composer、Node、テスト成果物向けに拡張
