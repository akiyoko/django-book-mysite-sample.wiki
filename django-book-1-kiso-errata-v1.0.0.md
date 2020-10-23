# 「現場で使える Django の教科書《基礎編》」正誤表（v1.0.0）

### 第2章： アーキテクチャ

|ページ|該当箇所|誤|正|
|:--|:--|:--|:--|
|p.15|28行目|URLディスパッチャが例外をハンドリングする|URLディスパッチャがレスポンスや例外をハンドリングする|

<br>

### 第3章： プロジェクト構成

|ページ|該当箇所|誤|正|
|:--|:--|:--|:--|
|p.22|17行目|この配置をするためには「10.4. 静的ファイルパス関連の設定」および「10.6.1. TEMPLATES（テンプレートに関する設定）」の設定をおこなう必要があります。|この配置をするためには「10.4. 静的ファイルパス関連の設定」および「10.8.1. TEMPLATES（テンプレートに関する設定）」の設定をおこなう必要があります。|
|p.23|表3.1 <設定ディレクトリ>/wsgi.py の説明|WSGI（ウィズギー）インタフェースに対応したWebサーバから Django サイトを起動するためのエンドポイントとなるモジュール|WSGI（ウィズギー）インタフェースに対応したアプリケーションサーバから Django サイトを起動するためのエントリポイントとなるモジュール|

<br>

### 第4章： URLディスパッチャと URLconf

|ページ|該当箇所|誤|正|
|:--|:--|:--|:--|
|p.30|表4.3 の path コンバータと等価な正規表現の例|[^/]+|.+|

<br>

### 第5章： ビュー（View）

|ページ|該当箇所|誤|正|
|:--|:--|:--|:--|
|p.40|リスト5.6|下記参照|下記参照|
|p.41|リスト5.8|下記参照|下記参照|

#### ※ p.40　リスト5.6（誤）
```
urlpatterns = [
    ...
    path(r'^$', TemplateView.as_view(template_name='index.html'), name='index'),
    ...
]
```
#### ※ p.40　リスト5.6（正）
```
urlpatterns = [
    ...
    path('', TemplateView.as_view(template_name='index.html'), name='index'),
    ...
]
```

#### ※ p.41　リスト5.8（誤）
```
urlpatterns = [
    ...
    path(r'^$', RedirectView.as_view(url='/accounts/login/'), name='index'),
    ...
]
```
#### ※ p.41　リスト5.8（正）
```
urlpatterns = [
    ...
    path('', RedirectView.as_view(url='/accounts/login/'), name='index'),
    ...
]
```

<br>

### 第6章： モデル(Model)

|ページ|該当箇所|誤|正|
|:--|:--|:--|:--|
|p.60|18行目|7. bool() で強制的に Boolean に変換したタイミング|7. bool() で強制的に bool に変換したタイミング|

<br>

### 第8章： フォーム（Form）

|ページ|該当箇所|誤|正|
|:--|:--|:--|:--|
|p.86|2番目のリストの 1～3行目|下記参照|下記参照|

#### ※ p.86　2番目のリストの 1～3行目（誤）
```
def clean(self):
    username = self.cleaned_data['username']
    password = self.cleaned_data['password']
```
#### ※ p.86　2番目のリストの 1～3行目（正）
```
def clean(self):
    username = self.cleaned_data.get('username')
    password = self.cleaned_data.get('password')
```

<br>

### 第13章： 管理サイト（Django Admin）

|ページ|該当箇所|誤|正|
|:--|:--|:--|:--|
|p.138|リスト13.1|下記参照|下記参照|

#### ※ p.138　リスト13.1（誤）
```
urlpatterns = [
    path(r'^admin/', admin.site.urls),
]
```
#### ※ p.138　リスト13.1（正）
```
urlpatterns = [
    path('admin/', admin.site.urls),
]
```
