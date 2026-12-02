# セキュリティ

セキュリティは、すべての変更の一部です。このページでは、Concrete CMS と PHP のプロジェクト向けの実践的なルールを、Concrete CMS の公式ドキュメントの例とともに説明します。コーディング中の参照とレビュー時のチェックリストとして使ってください。

実際の認証情報、API キー、秘密鍵、顧客データは、コード、ドキュメント、チケット、AI へのプロンプトに含めないでください。例では `DB_PASSWORD` のようなプレースホルダー名を使ってください。

## 1. バリデーション、パラメータ化、エスケープは役割が異なる

これらは混同されがちですが、それぞれ防ぐ問題が異なります。

| 手法 | 適用する場面 | 目的 | 例 |
| --- | --- | --- | --- |
| **バリデーション** | データがシステムに入るとき | 型、形式、範囲、業務ルールに合っているか確認する | 請求金額が上限以下の正の数である |
| **パラメータ化** | データがデータベースに渡されるとき | データを SQL から分離し、クエリを変えられないようにする | `WHERE id = ?` と `[$id]` |
| **エスケープ** | データが HTML、属性、JavaScript、URL に出力されるとき | その文脈で、データを単なるテキストとして表示させる | テンプレートでの `h($name)` |

ルール:

- **必須:** サーバー側で入力を検証してください。ブラウザでも検証している場合も同様です。
- **必須:** SQL のすべての値はパラメータで渡してください。バリデーションはパラメータ化の代わりになりません。
- **必須:** 出力先の文脈に合わせてエスケープしてください。エスケープは、保存済みのデータを SQL で安全に使えるようにするものではありません。
- **推奨:** データは受け取ったままの形で保存し、出力時にエスケープしてください。Concrete 公式の指針もこのモデルに従っています。

## 2. 認証と認可

- **必須:** データを読み書きするすべての操作で、サーバー側の認可を確認してください。ボタンを隠すことは認可ではありません。
- **必須:** 種類のオブジェクトだけでなく、そのユーザーが特定のオブジェクトにアクセスしてよいかを確認してください。連番の ID は別の ID を試しやすいため、安全ではありません（安全でない直接オブジェクト参照）。
- **推奨:** Concrete が提供する権限機能（ページ、ファイル、タスクの権限）を使ってください。ユーザー ID を独自に比較するより優先します。
- **禁止:** ブラウザから送られた ID、ロール、価格を信頼しないでください。サーバー側で取得し直してください。

## 3. XSS と出力のエスケープ

[公式の指針](https://documentation.concretecms.org/developers/security/protecting-against-xss-with-output-sanitization)のとおり、訪問者からの入力を信頼しないことが基本です。

- **必須:** 出力する値をエスケープしてください。Concrete では `h()` またはテキストヘルパーを使います。

```php
<?php
// コントローラ
$this->set('query', h($this->request->query->get('query')));
```

```php
<!-- ビュー -->
<h1>検索結果</h1>
<p>検索語: "<?= $query ?>"</p>
```

すでにエスケープ済みの値は、二重にエスケープしないでください。二重にエスケープすると、表示が崩れます。

- **必須:** ユーザーが編集できる属性（プロフィールの自己紹介など）を表示するときは、`displaySanitized` を使ってください。

```php
print $userInfo->getAttribute('bio', 'displaySanitized');
```

- **禁止:** ユーザーが影響できるデータに対して、Vue の `v-html` や JavaScript の `innerHTML` を使わないでください。レビュー済みのサニタイザーでサニタイズした場合を除きます。
- **必須:** `<script>` ブロックや `data-` 属性に値を埋め込むときはエンコードしてください。できれば、エンドポイント経由でデータを渡すか、`h()` でエスケープした `data-` 属性を使ってください。
- **推奨:** 公開サイトでは、対応できる場合に Content Security Policy を設定してください。有効化する前にテストしてください。

## 4. SQL インジェクション

Concrete の[公式の指針](https://documentation.concretecms.org/developers/security/guarding-against-sql-injection)では、まず Concrete の API を使い、生の SQL が必要な場合はプレースホルダーを使うよう推奨されています。

**文字列の埋め込みで SQL を組み立てないでください:**

```php
// 脆弱な例
$rows = $db->fetchAll("SELECT cID FROM Pages WHERE uID = {$this->request->request->get('uID')}");
```

**API がある場合は API を使ってください:**

```php
$list = new \Concrete\Core\Page\PageList();
$list->filterByUserID((int) $userID);
$results = $list->getResults();
```

**生の SQL が必要な場合はプレースホルダーを使ってください:**

```php
$uID = (int) $this->request->request->get('uID');
$rows = $db->fetchAll('SELECT cID FROM Pages WHERE uID = ?', [$uID]);
$pageIds = array_column($rows, 'cID');
```

補足:

- プレースホルダーは値にだけ使えます。テーブル名、カラム名、`ORDER BY` の順序には使えません。それらは許可リストで制限してください。

```php
$allowedSort = ['created_at' => 'created_at', 'title' => 'title'];
$sort = $allowedSort[$requestedSort] ?? 'created_at';
```

- Concrete の開発者向けドキュメントには、古い `GetCol()` の書き方が残っている例があります。プレースホルダー付きの `fetchAll()`、`fetchColumn()`、`executeQuery()` を使い、使用する DBAL バージョンでメソッド名を確認してください。

## 5. CSRF 対策

データを変更するすべてのフォーム、AJAX 呼び出し、操作にはトークンが必要です。Concrete のトークンライブラリが標準です。[公式の CSRF ガイド](https://documentation.concretecms.org/developers/security/protecting-against-csrf-with-token-validation)を参照してください。

```php
<!-- ビュー -->
<form method="post" action="<?= $view->action('change_password') ?>">
    <?= Core::make('token')->generate('perform_change_password') ?>
    <input type="password" name="new_password" />
    <button type="submit">パスワードを変更</button>
</form>
```

```php
// シングルページのコントローラ
public function change_password()
{
    if (!$this->app->make('token')->validate('perform_change_password')) {
        // リクエストを拒否し、処理を実行しない
        return;
    }
    // ここで入力を検証し、処理を実行する
}
```

- **必須:** 状態を変更する前に、必ずトークンを検証してください。
- **必須:** 変更の処理には `POST` を使ってください。`GET` で状態を変えると、他のサイトから実行される可能性があります。
- `DashboardPageController` を継承したダッシュボードのページでは、コントローラの `$this->token`、ビューの `$token` でトークンサービスを使えます。
- トークンがない、または無効な場合は、詳細を見せずにリクエストを拒否してください。期限切れであれば、再読み込みを促すメッセージで十分です。

## 6. ファイルアップロード

[公式のバリデーションの指針](https://documentation.concretecms.org/developers/security/validating-file-uploads)に従い、次のプロジェクトのルールも加えてください。

- **必須:** ファイルがアップロードされたものであり、内容が期待する型であることを確認してください。Concrete のファイル検証サービスを使います。

```php
$file = $this->request->files->get('avatar'); // Concrete のバージョンで確認してください
if ($file === null || !$file->isValid()) {
    // エラーを処理する
    return;
}

$validator = $this->app->make('helper/validation/file');
if (!$validator->image($file->getPathname()) || !$validator->extension($file->getClientOriginalName())) {
    // アップロードを拒否する
    return;
}
```

- **必須:** ファイルサイズの上限は、ブラウザや `php.ini` だけでなく、アプリケーション側でも設定してください。
- **必須:** アップロードファイルが PHP として実行されないようにしてください。Concrete の File Manager に保存するか、Web サーバーがコードとして実行しないディレクトリに保存してください。
- **推奨:** 保存時にアップロードファイルの名前を変更してください。クライアントから送られたファイル名をパスに使わないでください。
- **推奨:** ユーザーがアップロードした画像は、画像ライブラリで再エンコードし、埋め込まれたデータを取り除いてください。
- **禁止:** PHP が実行されるパスからアップロードファイルを配信しないでください。Nginx の設定例（パスはプロジェクトに合わせて変更してください）:

```nginx
location ~* ^/application/files/.*\.(php|phtml|phar)$ {
    deny all;
}
```

## 7. キャプチャとスパム対策

Concrete は公開フォームをスパム対策レイヤーに通し、キャプチャもサポートしています。独自フォームでは、[公式ガイド](https://documentation.concretecms.org/developers/security/anti-spam-and-captcha)に従ってください。

```php
$captcha = $this->app->make('captcha');
if (!$captcha->check()) {
    $this->error->add(t('キャプチャの入力が正しくありません。'));
    return;
}
```

- **推奨:** データを保存する、またはメールを送信する公開フォームには、キャプチャかスパム対策を追加してください。
- **禁止:** キャプチャを認可の仕組みとして扱わないでください。

## 8. パスワードと暗号化

- **必須:** パスワードはハッシュとしてのみ保存してください。独自アカウントには、Concrete のパスワードハッシャーを使ってください。

```php
$hasher = $this->app->make(\Concrete\Core\Encryption\PasswordHasher::class);
$stored = $hasher->hashPassword($plainPassword);
$isValid = $hasher->checkPassword($inputPassword, $stored);
```

- **禁止:** 可逆な方法でパスワードを暗号化しないでください。
- **禁止:** 新しいコードで `helper/encryption` を使わないでください。Concrete の公式ドキュメントによると、このヘルパーは 9.2 以降で削除されており、`mcrypt` に依存しています。`mcrypt` がない環境では、暗号化されずに値が返されることがあります。
- **推奨:** 可逆な暗号化が必要な保存済みシークレットには、PHP の `sodium` 拡張など、レビュー済みのライブラリを使ってください。鍵はデータベースの外で管理してください。

## 9. シークレットと認証情報

- **禁止:** 履歴、サンプル、スクリーンショット、テストデータを含め、シークレットを Git にコミットしないでください。
- **必須:** `application/config/database.php` などのローカル設定ファイルは Git の管理対象外にしてください。
- **推奨:** シークレットは環境変数またはシークレットマネージャーから読み込んでください。README には変数名だけを書いてください。
- **必須:** Git、ログ、チケット、チャットに露出したシークレットは、ローテーションし、露出した場所から削除してください。
- **推奨:** デプロイには、環境保護付きの GitHub Actions シークレットを使ってください。ワークフローには必要最小限の権限だけを与えてください（[GitHub のセキュリティ強化ガイド](https://docs.github.com/ja/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions)を参照）。
- **推奨:** サードパーティの GitHub Actions は、完全なコミット SHA に固定してください。

## 10. ログと機密情報

- **禁止:** パスワード、トークン、セッション ID、カード番号、個人情報の完全なレコードをログに出力しないでください。
- **推奨:** 何が起きたか、どの ID が関係したかを記録し、追跡できるようにしてください。
- **推奨:** ログは公開ウェブルートの外に保存し、閲覧できる人を制限してください。
- **推奨:** 個人情報を含むログには保持期間を設定してください。

## 11. 環境設定と安全なデプロイ

- **必須:** 本番環境では `display_errors` をオフにしてください。エラーは公開されない場所に記録してください。
- **必須:** 公開サイトと管理画面のすべての通信に HTTPS を使ってください。
- **必須:** 本番環境では Concrete のデバッグや開発者向けの設定をオフにしてください（設定名はバージョンによって異なるため確認してください）。
- **禁止:** `phpinfo()` をウェブルートに置かないでください。
- **推奨:** ファイル権限は必要最小限にしてください。基準は、ファイルが `644`、ディレクトリが `755` です。書き込みが必要なのは、Concrete が要求するディレクトリ（ファイル保存やキャッシュのディレクトリなど）だけにしてください。`777` は使わないでください。
- **禁止:** PHP-FPM や Web サーバーを `root` で実行しないでください。専用の制限されたユーザーを使ってください。
- **禁止:** バックアップ、ダンプ、テストスクリプトを、拡張子を変えた場合でもウェブルートに置かないでください。`index.php.bak` や `20250625_index.php` のようなファイルも実行される可能性があります。
- **推奨:** Web サーバーで `.git`、`.env`、ドットファイルへの直接アクセスを禁止してください。

## 12. 最小権限

- **必須:** アプリケーションのデータベースユーザーには、実行時に必要な権限だけを与えてください。マイグレーションや管理作業には別のアカウントを使ってください。
- **必須:** GitHub、AWS、Cloudflare、ホスティングのアカウントで、多要素認証を有効にしてください。
- **推奨:** 各メンバーには、作業に必要な環境とリポジトリだけへのアクセスを与えてください。
- **推奨:** プロジェクトを離れる人のアクセスは削除してください。
- **推奨:** AWS のワークロードには、長期的なキーではなく IAM ロールを使ってください。

## 13. 依存関係

- **推奨:** CI で `composer audit` と `npm audit`（または同等のもの）を実行し、結果を確認してください。
- **推奨:** リポジトリごとに Dependabot アラートなどを有効にしてください。
- **推奨:** Concrete CMS のセキュリティリリースは速やかに適用してください。最新の指針は [Concrete のセキュリティ概要](https://documentation.concretecms.org/developers/security)を確認してください。
- **禁止:** 保守の履歴がない、ダウンロード数が極端に少ない、またはライセンスが不明な依存関係を、チームのレビューなしで追加しないでください。

## 14. バックアップと復旧

- **必須:** データベースとアップロードされたファイルをバックアップしてください。コードのリポジトリとは別に保管してください。
- **必須:** バックアップは Web ルートの外に保存し、サーバーの外へ出すときは暗号化してください。
- **推奨:** バックアップは複数の場所（別のリージョンや別のアカウントなど）に保管してください。
- **必須:** チームで合意した頻度でリストアをテストし、結果を記録してください。
- **推奨:** バックアップの保持期間と、アクセスできる人を決めてください。

## 15. プルリクエストのセキュリティチェックリスト

- [ ] 新しい操作はすべて、サーバー側で認可を確認している
- [ ] 新しいフォームや状態を変えるリクエストは、トークンを検証している
- [ ] SQL のすべての値はパラメータ、または許可リストで制限した識別子である
- [ ] 出力は出力先の文脈に合わせてエスケープしている
- [ ] アップロードは検証され、名前が変更され、サイズが制限され、実行されない
- [ ] 差分、ログ、テストデータにシークレット、認証情報、個人情報が含まれていない
- [ ] 新しい依存関係をレビューした
- [ ] ログに機密情報が含まれていない

## 脆弱性の報告

セキュリティ上の問題を見つけた場合は、プロジェクトリーダーに非公開で連絡してください。悪用方法を、公開の Backlog 課題、PR のコメント、多くの人が見るチャットチャンネルに書かないでください。

## 参考資料

- [Concrete CMS のセキュリティ概要](https://documentation.concretecms.org/developers/security)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [GitHub: ブランチ保護について](https://docs.github.com/ja/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
