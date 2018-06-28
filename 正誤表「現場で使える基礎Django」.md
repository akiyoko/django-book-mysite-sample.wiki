# 初版（v1.0.0）の正誤表

### 第1章： はじめに

|ページ|該当箇所|誤|正|
|:--|:--|:--|:--|
|p.9|23行目|「LTS（Long Time Support）」バージョン|「LTS（Long-Term Support）」バージョン|

<br>

### 第6章： モデル(Model)

|ページ|該当箇所|誤|正|
|:--|:--|:--|:--|
|p.41|リスト 6.2 の 10行目|ForeignKey|OneToOneField|

#### ※ リスト 6.2 の 10行目（誤）
```
    book = models.ForeignKey(Book, verbose_name='本',
```
#### ※ リスト 6.2 の 10行目（正）
```
    book = models.OneToOneField(Book, verbose_name='本',
```

<br>

|ページ|該当箇所|誤|正|
|:--|:--|:--|:--|
|p.47|リスト 6.6 のキャプション|本章で利用するモデルクラスの例（accounts/models.py）|本章で利用するモデルクラスの例（shop/models.py）|
|p.56|22行目|（<アプリケーション名> + '_' + <モデルクラス名>）|（<アプリケーション名> + '.' + <モデルクラス名>）|

<br>

### 第10章： 設定オブジェクトと設定ファイル(settings.py)

|ページ|該当箇所|誤|正|
|:--|:--|:--|:--|
|p.102|表 10.1 3段目|STATICFILES_DIR|STATICFILES_DIRS|
|p.103|6行目|STATICFILES_DIR = [os.path.join(BASE_DIR, 'static')]|STATICFILES_DIRS = [os.path.join(BASE_DIR, 'static')]|
|p.108|30行目|「OPTIONS」にはデータベースに関するオプションの設定をすることができますが、ここにトランザクションの有効範囲についての設定をすることも可能です。|またここに、トランザクションの有効範囲についての設定をすることも可能です。|

<br>

# 第2版（v1.0.1）の正誤表

### 第1章： はじめに

|ページ|該当箇所|誤|正|
|:--|:--|:--|:--|
|p.9|24行目|「LTS（Long Time Support）」バージョン|「LTS（Long-Term Support）」バージョン|

<br>

### 第6章： モデル(Model)

|ページ|該当箇所|誤|正|
|:--|:--|:--|:--|
|p.47|リスト 6.6 のキャプション|本章で利用するモデルクラスの例（accounts/models.py）|本章で利用するモデルクラスの例（shop/models.py）|
|p.54|14〜16行目|>>> user.username = 'admin'|>>> user.username = 'root'|

#### ※ p.54 の 14〜16行目（誤）
```
>>> user = User.objects.get(username='admin')
>>> user.username = 'admin'
>>> user.save()
```
#### ※ p.54 の 14〜16行目（正）
```
>>> user = User.objects.get(username='admin')
>>> user.username = 'root'
>>> user.save()
```

<br>

|ページ|該当箇所|誤|正|
|:--|:--|:--|:--|
|p.56|22行目|（<アプリケーション名> + '_' + <モデルクラス名>）|（<アプリケーション名> + '.' + <モデルクラス名>）|

<br>

### 第10章： 設定オブジェクトと設定ファイル(settings.py)

|ページ|該当箇所|誤|正|
|:--|:--|:--|:--|
|p.102|表 10.1 3段目|STATICFILES_DIR|STATICFILES_DIRS|
|p.103|6行目|STATICFILES_DIR = [os.path.join(BASE_DIR, 'static')]|STATICFILES_DIRS = [os.path.join(BASE_DIR, 'static')]|
|p.108|30行目|「OPTIONS」にはデータベースに関するオプションの設定をすることができますが、ここにトランザクションの有効範囲についての設定をすることも可能です。|またここに、トランザクションの有効範囲についての設定をすることも可能です。|

<br>
