# リファレンス

チームが使う外部リソースです。参照する前に、各リソースの日付とバージョンを確認してください。

## Concrete CMS

- [Concrete CMS 開発者ドキュメント](https://documentation.concretecms.org/developers): API、パッケージ、ブロック、テーマの主要なリファレンスです。
- [コーディングスタイルガイド](https://documentation.concretecms.org/developers/appendix/coding-style-guidelines): PHP、HTML、JavaScript、CSS に関する公式のスタイルルールです。
- [非推奨コードのリファレンス](https://documentation.concretecms.org/developers/appendix/deprecated-code-reference-ongoing): 古い API の新しい置き換え先を探すのに使います。
- [セキュリティ概要](https://documentation.concretecms.org/developers/security): CSRF、XSS、SQL インジェクション、アップロードなどのセキュリティガイドの入口です。
- [Clean Code PHP](https://github.com/jupeter/clean-code-php): Concrete のコードにも当てはまる一般的な PHP の指針です。Concrete 公式のガイドラインと違う場合は、公式を優先してください。

## PHP

- [PHP の対応バージョン](https://www.php.net/supported-versions.php): セキュリティ修正を受けられる PHP のリリースを確認します。
- [PSR-12: 拡張コーディングスタイル](https://www.php-fig.org/psr/psr-12/): Concrete 9 以降で使われるコーディングスタイルです。
- [PHP: The Right Way](https://phptherightway.com/): 現在の PHP のベストプラクティスを手早く確認できるガイドです。
- [PHP-CS-Fixer](https://cs.symfony.com/): Concrete の `c5:phpcs` コマンドの基になっているフォーマッターです。
- [Carbon](https://carbon.nesbot.com/docs/): 日付と時刻の処理に使えます。

## データベース

- [Doctrine DBAL](https://www.doctrine-project.org/projects/dbal.html): Concrete が基盤とするデータベース抽象化レイヤーです。メジャーバージョンごとにメソッド名が異なるため、プロジェクトが使うバージョンを確認してください。

## フロントエンド

- [Vue.js ガイド](https://ja.vuejs.org/guide/introduction.html): Single-File Component や Composition API を含む、Vue 3 の公式ガイドです。
- [Vue.js スタイルガイド](https://ja.vuejs.org/style-guide/): コンポーネントの命名とテンプレートの規約です。
- [Tailwind CSS ドキュメント](https://tailwindcss.com/docs): ユーティリティクラスと、ビルドツールごとのインストール方法です。
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/): 画面が満たすべきアクセシビリティの標準です。

## API

- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html): HTTP API を文書化するための標準形式です。
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110): HTTP のメソッドとステータスコードの正式なリファレンスです。

## セキュリティ

- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/): 入力検証、認証、ファイルアップロードなどに関する集中的なガイドです。

## バージョニングと変更履歴

- [セマンティックバージョニング](https://semver.org/lang/ja/): バージョン番号のルールです。
- [Keep a Changelog](https://keepachangelog.com/ja/1.1.0/): 変更履歴の形式と考え方です。

## GitHub と Git

- [Git flow チートシート（英語）](https://danielkummer.github.io/git-flow-cheatsheet/index.html)
- [Atlassian: ワークフローの比較](https://www.atlassian.com/git/tutorials/comparing-workflows)
- [GitHub: ブランチ保護について](https://docs.github.com/ja/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [GitHub: CODEOWNERS について](https://docs.github.com/ja/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)
- [GitHub: GitHub Actions のセキュリティ強化](https://docs.github.com/ja/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions)

## コードレビュー

- [Google: コードレビューの開発者ガイド](https://google.github.io/eng-practices/review/)
- [Phauer: コードレビューのガイドライン](https://phauer.com/2018/code-review-guidelines/)

## ドキュメント

- [Docsify ドキュメント](https://docsify.js.org/): このハンドブックで使っているツールです。`index.html` やサイドバーを変更する前に確認してください。
