# Laravel Generatorの使い方

本ページでは、[Laravel-Generator](https://www.infyom.com/open-source)の使い方を記載しています。

Laravel-Generatorを使用するためには、テンプレートを使用する必要があります。
|テンプレート|説明|
|:---|:---|
|[adminlte-templates](https://github.com/InfyOmLabs/adminlte-templates)|認証系の機能が備わっているテンプレート|
|[coreui-generator](https://github.com/InfyOmLabs/coreui-generator)|基本機能のUIが備わったテンプレート|
※2021年現在`adminlte-templates`の`6.0`が削除されています。`adminlte-templates`の`8.0`を使用するか、`coreui-generator`の`6.0`を使用してください。

## 1. Laravel-Generatorのインストール

### 1. プロジェクトのインストール
リポジトリをクローンします。

・`coreui-generatorの場合

```console
git clone -b 6.0 https://github.com/InfyOmLabs/coreui-generator
cd coreui-generator
```
・`adminlte-generator`の場合

```console
git clone -b 6.0 https://github.com/InfyOmLabs/adminlte-generator
cd adminlte-generator
```
### 2. 設定
公式ドキュメントの通りに設定を行います。
```console
cp .env.example .env
composer install
php artisan key:generate
```
タイムゾーンと言語の設定を変更します。

*config/app.php*
```php:config/app.php
'timezone' => 'Asia/Tokyo', //70行目
'locale' => 'ja', //83行目
```

## 2. データベースの起動と作成

Laravel-Generatorではデフォルトのデータベースが**MySQL**となっています。

DBを起動する前に、インストールされているMySQLのバージョンを確認しましょう。
Laravel Generatorを使用するためには、MySQLのバージョンを`5.7.7`以上にする必要があります。

```console
mysqld --version
mysqld  Ver 5.7.31 for Linux on x86_64 (MySQL Community Server (GPL))
```

### MySQLのバージョン変更方法

1. MySQLのアンインストール
```console
sudo yum -y erase mysql-config mysql55-server mysql55-libs mysql55
```

2. MySQLのインストール
```console
sudo yum -y install mysql57-server mysql57
```

### MySQLの起動

以下のコマンドでデータベースを起動します。
```console
sudo service mysqld start
```

最後に、データベースを作成します。`.env`ファイルの`DB_DATABASE`に記載されているデータベースを作成します。

※デフォルトでは`laravel`となっています。

```console
sudo mysql --user="root" -e "CREATE DATABASE laravel"
```

## 3. CLUDの作成方法

こちらのコマンドで、CRUDを作成することができます。
```console
php artisan infyom:scaffold <モデル名>
```

その後、以下の項目を入力していきます。
- [フィールド](https://infyom.com/open-source/laravelgenerator/docs/7.0/getting-started#field-inputs)
  - カラム名
  - DBのタイプ
     - `integer`, `string`など
  - [HTMLのタイプ](https://www.infyom.com/open-source/laravelgenerator/docs/8.0/fields-input-guide)
    - `text`,`textarea`など
- [バリデーション](https://infyom.com/open-source/laravelgenerator/docs/7.0/getting-started#validations)
  - `required`,`numeric`など


**フィールドを入力する構文**
```console
 <カラム名> <型>:<修飾子> <HTMLのタイプ> [options]
```

**バリデーションを入力する構文**
```console
<条件1>|<条件2>
```

### 入力例（ToDoアプリ）

実際にCRUDを作成していきます。
```console
php artisan infyom:scaffold Tasks
```

ここでは、以下のようなテーブルを作成します。
|カラム名|データ型|バリデーション|
|:---|:---|:---|
|title|string|必須 、20文字以内|
|body|text|100文字以内|
|due_date|date||


```console
  Field: (name db_type html_type options) []:
 > title string:unique text

  Enter validations:  []:
 > required|max:20

 Field: (name db_type html_type options) []:
 > body string:nullable textarea

  Enter validations:  []:
 >　max:100

   Field: (name db_type html_type options) []:
 > due_date date date

  Enter validations:  []:
 > 

  Field: (name db_type html_type options) []:
 > exit
```

最後に、`migrate`するかを聞かれるので、`y`を入力します。
```console
Do you want to migrate database? [y|N] (yes/no) [no]:
 > y

Migrating: 2021_01_06_141957_create_tasks_table
Migrated:  2021_01_06_141957_create_tasks_table (22.51ms)
Generating autoload files
```

上記の表に表示されれば、CRUDの作成は完了です。

## 4. 動作確認
Laravelアプリケーションを起動します。
```console
php artisan serve --port=8080
```
http://localhost:8080/tasks にアクセスしてください。

![image](https://i.gyazo.com/89b7d8f8ccff730d170f07789c07c40c.png)

それでは、実際にデータを入力していきます。

`Add New`をクリックして、タスクを登録しましょう。

![image](https://i.gyazo.com/ec3b97fa1547350607b4251492c5c11d.png)

以下の画像のように、登録されたデータが表示されれば正常に動作しています。

## 5. トラブルシューティング

Cloud9で実装を進める場合、`http`ですと正常に動作しないため、以下のコードを追加してください。

*route/web.php*
```php:route/web.php
URL::forceScheme('https');
```

以上でLaravel Generatorの使い方は終わりです。