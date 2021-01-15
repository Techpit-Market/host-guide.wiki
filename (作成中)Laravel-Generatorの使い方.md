# Laravel Generatorの使い方

本ページでは、[Laravel-Generator](https://www.infyom.com/open-source)の使い方を記載しています。

Laravel-Generatorを使用するためには、テンプレートを使用する必要があります。
|テンプレート|説明|
|:---|:---|
|[adminlte-templates](https://github.com/InfyOmLabs/adminlte-templates)|認証系の機能が備わっているテンプレート|
|[coreui-generator](https://github.com/InfyOmLabs/coreui-generator)|基本機能のUIが備わったテンプレート|

**認証機能が必要な場合は、`adminlte-templates`、必要ない場合は`coreui-generator`を使用してください。**

※2021年現在TechpitではLaravel6.0の仕様を推奨していますが、`adminlte-templates`の`6.0`が削除されています。`adminlte-templates`の`8.0`を使用するか、`coreui-generator`の`6.0`を使用してください。

## 1. Laravel-Generatorのインストール

### 1. プロジェクトのインストール
リポジトリをクローンします。

・`coreui-generator`の場合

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

※`coreui-generator`を使用している場合、userの認証機能が実装されていないため、一部コードの修正が必要になります。

`resources/views/layouts/app.blade.php`の以下の行を削除してください。

```diff
- {!! Auth::user()->name !!} //45行目 この行を削除
```

## 4. 動作確認
Laravelアプリケーションを起動します。
```console
php artisan serve --port=8080
```
http://localhost:8080/tasks にアクセスしてください。

※以下の画像は`coreui-generator`を使用した際のものです。`adminlte-generator`を使用した時とは若干UIが異なります。

![image](https://i.gyazo.com/798528a5707fcb437867cc1ec1e6aaeb.png)

それでは、実際にデータを入力していきます。

右上の「＋」をクリックして、タスクを登録しましょう。

![image](https://i.gyazo.com/de924a5005dcad1c37ee91f04a617aea.png)

![image](https://i.gyazo.com/7b12b2e5bbd46f5a89bb211f444e6b0a.png)

以下の画像のように、登録されたデータが表示されれば正常に動作しています。

![image](https://i.gyazo.com/a07efbcd1c94012b1fa77eb390a0f54f.png)

同様に、タスクの**修正**や**削除**もできるか試してみましょう。

## 5. トラブルシューティング

Cloud9で実装を進める場合、`http`ですと正常に動作しないため、以下のコードを追加してください。

*route/web.php*
```php:route/web.php
URL::forceScheme('https');
```

以上でLaravel Generatorの使い方は終わりです。