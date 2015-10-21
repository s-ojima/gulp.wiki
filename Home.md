# gulpインストール
### Homebrewのインストール
[http://brew.sh/index_ja.html](http://brew.sh/index_ja.html)

既にインストール済みの場合は以下コマンドでHomebrewを最新にしとく。

`brew update`

### node.jsのインストール
下記コマンド実行

`brew install node`

下記コマンド実行してバージョンが表示されれば正常にインストールされている。

`node -v`

### グローバルでgulpをインストール

下記コマンド実行。

`sudo npm install gulp -g`

### プロジェクトフォルダの作成
Gulpはプロジェクトごとに使うことが出来るため、Gulpを使いたいフォルダを作る。
既にプロジェクトがある場合は必要なし。

### package.jsonの作成
以下コマンドで、node.js用プロジェクトファイルを作成する。いろいろ聞かれるが、基本YESで大丈夫。

`npm init`

### ローカルでgulpをインストール
次にgulpを使いたいプロジェクトのフォルダ内で下記コマンド実行

`npm install --save-dev gulp`

そうするとフォルダ内に下記のようなフォルダが作られる
***
/node_modules　←　gulpを動かすためのnode.jsのフォルダ

_/gulp　←　gulpが入ってるフォルダ
***
#### gulpがグローバルとローカル両方に入っているか確認
`gulp -v`

以下のようなCLIなんちゃらとLocalなんちゃらという結果が出てくればOK

> [10:02:46] CLI version 3.8.10

> [10:02:46] Local version 3.8.11

### プラグイン（パッケージ、モジュール）のインストール
gulpで行いたいタスクによってプラグイン（パッケージとかモジュールとも言う）をインストールしていく。


***
* browser-sync・・・   ブラウザを自動リロードさせる

* gulp-autoprefixer・・・  cssのベンダープレフィックスをCan I Useを元にいい感じにつけてくれる

* gulp-csso・・・   cssの軽量化

* gulp-if ・・・・　gulpのタスクの処理で、条件指定でいろいろできるようになる

* gulp-imagemin・・・  画像の軽量化

* gulp-jshint・・・    jsの構文チェック

* gulp-load-plugins・・・  gulp-XXX系のプラグインをまとめてロードできる

* gulp-minify-html・・・   htmlの軽量化

* gulp-ruby-sass・・・・  sass

* gulp-uglify・・・    jsの軽量化

* gulp-useref・・・    html内のcssやjsの読込み部分を変更

* jshint-stylish・・・ gulp-jshintの出力をスタイリッシュにする

* rimraf・・・ nodeのためのrm -rf ディレクトリの削除に使用

* run-sequence・・・   gulpタスクの実行順序を指定できる

***

例えば、gulpでStylus（CSSプリプロセッサ）を入れたい場合、下記コマンドをプロジェクトフォルダ内で実行

`npm install gulp-stylus`

そうするとプロジェクトフォルダ内に下記のようなフォルダが作られる。

***
/node_modules　←　gulpを動かすためのnode.jsのフォルダ

_/gulp　←　gulpが入ってるフォルダ

_/gulp-stylus　←　Stylusプラグインのフォルダ
***

このようにプラグインを追加すると/node_modulesの中にプラグインごとのフォルダが作られ、そこにプラグインのプログラムが入っている

***
/node_modules　←　gulpを動かすためのnode.jsのフォルダ

_/gulp　←　gulpが入ってるフォルダ
***

### インストールしたプラグインを使えるようにgulpfile.jsファイルに記述
下記のような形でプロジェクトフォルダ内にgulpfile.jsファイルを新規作成。

***
/プロジェクトフォルダ
_gulpfile.js　←　新規作成

_/node_modules　←　node.jsのやつ。gulpとか入ってる。
***

下記はStylusプラグインを入れた場合の例

    ##取り込みたいプラグインをインポートする

    gulp = require 'gulp' ##gulpを使う場合、必ず書く（インポートする）もの

    stylus = require('gulp-stylus') ##Stylusプラグインを入れる場合

    ##Stylusの設定

    gulp.task 'stylus', () -> ## gulp.task(“タスク名”,function() {});でタスクの登録

    return gulp.src 'stylus/*' ## gulp.src(“MiniMatchパターン”)で読み出したいファイルを指定

      .pipe stylus() ## pipe(行いたい処理)でsrcで取得したファイルに処理を施す

      .pipe gulp.dest('css/') ## gulp.dest(“出力先”)で出力先に処理を施したファイルを出力

.pipe()でgulpに行わせたい処理を連結させていく事が出来る。
（今回の例だとstylusのコンパイルを行った後、css/配下にファイルを出力している）

### MiniMatchパターンの例
    “sass/style.scss”
    sass/style.scssだけヒット

    “sass/*.scss”
     sassディレクトリ直下にあるscssがヒット

     “sass/**/*.scss”
     sassディレクトリ以下にあるすべてのscssがヒット

     [“sass/**/.scss”,"!sass/sample/**/*.scss]
     sass/sample以下にあるscssを除くsassディレクトリ以下のscssがヒット
