# 「現場で使える基礎Django」 v1.0.0

### 第1章： はじめに

<br>

### 第2章： アーキテクチャ

<br>

### 第3章： プロジェクト構成

<br>

### 第4章： URL ディスパッチャと URLconf

<br>

### 第5章： ビュー(View)

<br>

### 第6章： モデル(Model)

|ページ|該当箇所|誤|正|
|:--|:--|:--|:--|
|p.41|リスト 6.2 の 10行目|ForeignKey|OneToOneField|

#### ※ 誤
```
    book = models.ForeignKey(Book, verbose_name='本',
```
#### ※ 正
```
    book = models.OneToOneField(Book, verbose_name='本',
```

<br>

|ページ|該当箇所|誤|正|
|:--|:--|:--|:--|
|p.56|22行目|（<アプリケーション名> + '_' + <モデルクラス名>）|（<アプリケーション名> + '.' + <モデルクラス名>）|

<br>

### 第7章： テンプレート(Template)

<br>

### 第8章： フォーム(Form)

<br>

### 第9章： ミドルウェア(Middleware)

<br>

### 第10章： 設定オブジェクトと設定ファイル(settings.py)

<br>

### 第11章： データベースのマイグレーション

<br>

### 第12章： 開発用 Web サーバ(runserver)を起動する

<br>

### 第13章： 管理サイト(Django Admin)

<br>

### 第14章： 便利な Django パッケージを使おう

<br>

### 第15章： サンプル実装

<br>

### 付録A： macOS の Python 3 環境構築方法

<br>

### 付録B： Docker でラクラク開発

<br>

### 付録C： 覚えておきたい Django 管理コマンド 10 選

<br>


