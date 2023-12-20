# PHP

- PHPは`.php`という拡張子でファイルを作ります。
- **HTMLファイル**に**プログラムを書ける**ようにしたファイルという認識でOKです！

# 実行方法

- クローンしたリポジトリ（`game_collect`）を、`xampp/`フォルダ内の`htdocs/`フォルダに移動させます
  - Webサーバー(Apache)が`htdocs/`フォルダを**公開ディレクトリ**として指定しているため、ここで作る必要があります！
  - 他の場所に保存していると、Webブラウザからはアクセスできません。
  - Apacheの設定を変えることで、公開ディレクトリを変えることができるようです。
- `XAMPP Control Panel`を起動します
- apacheとmysqlをstartします
- ブラウザを開いてURLに`http://localhost/game_collect/`と入力します

これで`game_collect/index.php`が表示できます！

URLの`game_collect`の部分はフォルダ名になっていて、**リポジトリのフォルダ名が違う人はそのフォルダ名に変えてください**！

ファイル名が指定されていなければ`index.php`が表示されます。

`game_collect/test.php`を表示したい場合は`http://localhost/game_collect/text.php`で表示できて、  
`game_collect/member/index.php`を表示したい場合は`http://localhost/game_collect/member/`でOKです！

# PHPの表記

- `<?php`と`?>`で囲んだ部分がphpとして認識されます！
- 上で書いた**HTMLファイルに直接書ける**の意味を、実感してみましょう！

`index.php`

```php
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>テスト</title>
</head>
<body>

</body>
</html>
```

まずは変数を使ってみます。

## 変数

変数は`$変数名`という記述になります。

```php
<?php
$variable = '変数';  // $変数名=値
?>
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>テスト</title>
</head>
<body>

</body>
</html>
```

これはただ変数を定義しただけなので次は出力してみましょう！

## 出力


`echo`を使って出力します

出力は**HTMLファイルに出力される**というイメージを持っておくといいです！

```php
<?php
$variable = '変数';  // $変数名=値
?>
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>テスト</title>
</head>
<body>
    <?php echo $variable; ?>    // 出力
</body>
</html>
```

これをブラウザで表示すると`変数`と表示されているはずです！

## 文字の連結

`.`でつなぐと文字列の連結になります！

では、連結してみましょう。

```php
// 省略
<body>
    <?php echo '<h1>'.$variable.'</h1>'; ?>
</body>
```

`.`でつなぐことで文字列の連結ができるので、上の内容を置き換えると

```php
echo '<h1>変数</h1>';
```
になります。

ちなみに、先ほど

> 出力はHTMLファイルに出力されるというイメージを持っておくといいです！

と書きましたが、これをブラウザで表示するとこの意味が分かると思います。

ブラウザ表示すると、**h1の**`変数`という文字が出力されました！

つまり、

1. PHPのプログラム
2. HTMLファイルに出力
3. ブラウザがタグを識別して表示

の順番に出力されたことになります！

## データベース

### DBを使うための呪文

データベースを使うために最初に決められた構文を書く必要があります。

```php
// データソースネーム
$dsn = 'mysql:dbname=game_collect;host=localhost;charset=utf8mb4'; // mysql:dbname=データベース名;host=ホスト名;charset=文字コード
$user = 'root';     // DBのユーザー名
$password = '';     // DBのパスワード
$options = [
    PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    PDO::ATTR_EMULATE_PREPARES   => false,
];

// データベースハンドル
$dbh = new PDO($dsn, $user, $password, $options);
$dbh -> query('SET NAMES utf8');
```

この記述ですが**データベースを使う全ページに書く必要があります**。

でも面倒だし覚える必要がない（都度調べればいい）ものなので、今回のプロジェクトでは関数化して簡単に書けるようにしておきましょう！

### 関数化

`templates/function.php`
```php
<?php
// データベースの接続関数
function db_connect(){
    try{
        // データソースネーム
        $dsn = 'mysql:dbname=ec-app;host=localhost;charset=utf8mb4';    
        $user = 'root';
        $password = '';
        $options = [
            PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
            PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
            PDO::ATTR_EMULATE_PREPARES   => false,
        ];
        
        // データベースハンドル
        $dbh = new PDO($dsn, $user, $password, $options);
        $dbh -> query('SET NAMES utf8');

        return $dbh;
    } catch (PDOException $e){
        print "エラー：" . $e->getMessage() . "<br/>";
        die();
    }
}
```

`try`,`catch`を使ってエラーがでた場合の処理を書いています！

使うときは

```php
include 'templates/function.php';   // 関数を記述したファイルの読み込み
$dbh = db_connect();                // データベース接続
```

これでデータベースが使えるようになります！

### 使用例

では実際にSELECT文を実行してみましょう！

```php
include 'templates/function.php';   // 関数を記述したファイルの読み込み
$dbh = db_connect();                // データベース接続
$sql = "
        SELECT *
        FROM テーブル名
        WHERE 条件
    ";
$stmt = $dbh -> prepare($sql);
$stmt -> execute();
$array = $stmt -> fetchAll();
```

これでSELECT文を実行して、[連想配列](#連想配列)を返します。

- `fetchAll()`は当てはまるものすべてを取得します。
- `fetch()`にすると、はじめに抽出された1つを取得します。

INSERT文なども同じようにSQLで書きます。

```php
// $_POSTについては後ほど触れます！
$id = $_POST['id'];
$name = $_POST['name'];

include 'templates/function.php';   // 関数を記述したファイルの読み込み
$dbh = db_connect();                // データベース接続
$sql = "
        INSERT INTO テーブル名(id, name)
        VALUE($id, $name)
    ";
$stmt = $dbh -> prepare($sql);
$stmt -> execute();
```

INSERT文は値を返す必要がないので**fetch**は必要ないです！

これでも動きますが・・・

入力フォームに`1, 'test') -- `のようなものが入っていたらすでにある情報を壊されてしまいます！（SQLインジェクション）

これを防ぐために[プレースホルダー](#プレースホルダー)というものを使います。

```php
$id = $_POST['id'];
$name = $_POST['name'];

include 'templates/function.php';   // 関数を記述したファイルの読み込み
$dbh = db_connect();                // データベース接続
$sql = "
        INSERT INTO テーブル名(id, name)
        VALUE(:id, :name)
    ";
$stmt = $dbh -> prepare($sql);
$stmt -> bindValue(':id', $id, PDO::PARAM_INT);
$stmt -> bindValue(':name', $name, PDO::PARAM_STR);
$stmt -> execute();
```

- `:id`や`:name`が名前付きプレースホルダーの書き方です。
- 名前は自由に決められるのでわかりやすい名前を付けてください！

## プレースホルダー

- プレースホルダーはSQL文の中の「変動する箇所」に使用する
- プレースホルダ部分はあくまで「値」として処理され、不正な値が入力されても、SQL命令に関わるような「特殊文字」は無効化（エスケープ処理と言います）される
- プレースホルダーには`名前付きプレースホルダー`と`疑問符プレースホルダー`がある
- 個人的には名前付きの方が好きなので今回は名前付きプレースホルダーで統一します！

## 連想配列

pythonでいう辞書型のようなもの

## $_POST

`$_POST['名前']`でPOST通信のデータを取得できます。

## セッション

[セッションが必要な理由](https://github.com/HAL-OSAKA-IT/game_collect/wiki/セッションが必要な理由)

```php
session_start();
```

と書くことで、`$_SESSION`というスーパーグローバル変数を使うことができます。

セッションへ変数を登録するには

```php
<?php
session_start();
$_SESSION['username'] = 'test';
?>
```

のように書いて、中身を取り出して出力したいときは

```php
echo $_SESSION['username'];
```

のように書きます。

### 今回つかうセッション

今回はログインしているときのみ、セッション名user_idを持つようにします。

なので今回使うセッションは`$_SESSION['user_id']`のみになります
