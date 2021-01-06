本ページでは、**InfyOmLabs**の使い方を記載しています。

[InfyOmLabs](https://www.infyom.com/open-source)

## Laravel Generatorの使い方

## 1. Laravel-Generatorのインストール

### 1.プロジェクトのインストール
```
git clone https://github.com/InfyOmLabs/adminlte-generatorgit clone https://github.com/InfyOmLabs/adminlte-generator
cd adminlte-generator 
```
### 2. 設定
```
cp .env.example .env
composer install
php artisan key:generatephp artisan key:generate
```

### 3. 

## 2. CLUDを作成する前の準備

### 1. LaravelUIのインストール
LaravelUIのインストールを行います。
※Laravelのバージョンによってインストールするバージョンが異なりますので、注意してください。
| LaravelUI | Laravel |
|---- |----|
| [1.x](https://github.com/laravel/ui/tree/1.x) | 5.8, 6.x |
| [2.x](https://github.com/laravel/ui/tree/2.x) | 7.x |
| [3.x](https://github.com/laravel/ui/tree/3.x) | 8.x |

### 2. DBの起動

## 3. CLUDの作成方法(ToDoアプリ)

以下のようなコマンドで、CRUDを作成することができます。
```
php artisan infyom:scaffold <モデル名>
```
その後、以下の項目を入力していきます。
- カラム名
- DBのタイプ
- HTMLのタイプ

また、validationに関しても入力する必要があります。
