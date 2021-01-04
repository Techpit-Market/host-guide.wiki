本ページでは、**InfyOmLabs**の使い方を記載しています。

[InfyOmLabs](https://www.infyom.com/open-source)

# Laravel Generator

# 使い方


## 1. Laravel-Generatorのインストール

### 1.新しくプロジェクトを作成する場合

### 2. 既存のLaravelプロジェクトに組み込む場合

*composer.json*に以下の3行を追加します。
```
"require":{
        "infyomlabs/laravel-generator": "8.0.x-dev", 
        "laravelcollective/html": "^6.2",
        "infyomlabs/adminlte-templates": "8.0.x-dev"
}
```

ここでは最も多く使われている[AdminLTE Templates](https://github.com/InfyOmLabs/adminlte-templates)を使用します（3行目）。

InfyOmLabsには3つのテンプレートがあります。詳細は以下を参照してください。
- [AdminLTE Templates](https://github.com/InfyOmLabs/adminlte-templates)
- [Stisla Templates](https://github.com/InfyOmLabs/stisla-templates)
- [CoreUI Templates](https://github.com/InfyOmLabs/coreui-templates)
※特に事情がない限り、`AdminLTE Templates`で問題ありません。



## 2. CLUDを作成する前の準備

### 1. LaravelUIのインストール

### 2. DBの起動

## 3. CLUDの作成方法

以下のようなコマンドで、CRUDを作成することができます。
```
php artisan infyom:scaffold <モデル名>
```
その後、以下の項目を入力していきます。
- カラム名
- DBのタイプ
- HTMLのタイプ

また、validationに関しても入力する必要があります。
