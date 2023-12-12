
# Webゲームの概要 - Canvas API
Web上で遊ぶことができるゲームの多くはJavascriptで制作されています。  
ここでは2Dゲームの制作に向いた、もっとも簡単なAPIである`Canvas API`を使った方法を説明します。

## 基本の記述

### index.html
```html:index.html
<!DOCTYPE html>
<html lang="ja">
<head>
	<meta charset="UTF-8">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
	<title>title</title>
</head>
<body>
	<!-- ゲームの画面となるキャンバス -->
	<canvas id="gameCanvas"></canvas>
	<!-- 制御用のJavascript -->
	<script src="js/script.js"></script>
</body>
</html>
```
htmlファイルにはゲーム画面の基本となる`canvas`と、制御用のスクリプトを用意します。

### script.js
```js
// キャンバス要素を取得
const canvas = document.getElementById("gameCanvas");
// ゲーム画面の大きさ
canvas.width = 800;
canvas.height = 600;
// キャンバスのグラフィックコンテキスト(描画操作用の変数と解釈してOK)
const ctx = canvas.getContext("2d");
```
jsファイルにゲーム中のすべての制御を記述します。  
つまり、今後の記述のほとんどはjsファイル上に追記されることになります。


# 画面への描画
ゲーム画面へ何かを表示する際、キャンバスに対して描画命令を行います。  
これ以降、「ゲーム画面」と「キャンバス」は同義であると解釈してください。

## 長方形を描画する
以下の例は、ゲーム画面に赤の正方形を描画します。  
※変数`ctx`は[基本の記述](#scriptjs)で定義しています。

### script.js
```js
ctx.fillStyle = "#FF0000"; // 塗りつぶしの色を赤に
var x = 200;
var y = 400;
var width = 50;
var height = 50;
// 指定した座標に指定した大きさの四角形を描画
ctx.fillRect(x, y, width, height); 
```

### 実行結果
![実行結果1](image.png)
※分かりやすいようにキャンバスを黒で塗りつぶしています。

## キャンバスの座標
キャンバスの左上の角が (x, y) = (0, 0) の原点であり、そこから右がx軸の正方向、下がy軸の正方向となります。  
つまり[先ほど](#実行結果)描画した赤の正方形は、(x, y) = (200, 400) の点で描画したことになります。

また、横の長さ(width)と縦の長さ(height)を共に50と設定しました。  
これは描画の起点(200, 400)から、x軸方向に50、y軸方向に50という設定になります。

ここまでをまとめたものが以下の画像です。

![キャンバスの座標](image-1.png)

## パス
長方形の描画は、起点と大きさのみを指定すれば可能でした。  
では、三角形やL字の図形などはどうでしょうか。  
長方形とは違い、これらの図形には頂点の座標や各辺の長さを指定する必要があります。

長方形以外の図形の描画には、 **パス**(Path) というものを使用します。  
パスとは「経路」などの意味をもつ言葉で、その名の通り経路を指定し、点つなぎのように図形を描画します。

### script.js
```js
// 赤い三角形
ctx.fillStyle = "#FF0000";
ctx.beginPath(); // パスの開始
ctx.moveTo(100, 20); // パスの開始点
ctx.lineTo(150, 70); // (100, 20)から(150, 70)へのパスを追加
ctx.lineTo(50, 70); // (150, 70)から(50, 70)へのパスを追加
ctx.closePath(); // パスを閉じる(開始点と繋げる)
ctx.fill(); // パスを塗りつぶす

// 青いL字
ctx.strokeStyle = "#0000FF"; // 線の色を青に
ctx.lineWidth = 4; // 線の太さ
ctx.beginPath();
ctx.moveTo(250, 50);
ctx.lineTo(250, 200);
ctx.lineTo(350, 200);
ctx.lineTo(350, 150);
ctx.lineTo(300, 150);
ctx.lineTo(300, 50);
ctx.closePath(); // パスを閉じる
ctx.stroke(); // パスを線として描画
```

### 実行結果
![実行結果2](image-2.png)

### パスの生成の手順
1. `beginPath()` によってパスの生成を開始する。
2. `moveTo(x, y)` でパスの開始点を指定。  
   キャンバスに筆を置き、これから描き始めるイメージ。
3. `lineTo(x, y)` でパスを生成していく。  
   キャンバスに置いている筆を、この座標に向かって移動させるイメージ(通った経路が線になる)。
4. `closePath()` によってパスを閉じ、図形として成立させる。  
   開始点と終了点が自動で結ばれる。
5. 完成したパスを `fill()` で塗りつぶすか、 `stroke()` で線のみ描画する。


# アニメーションフレーム
これまでの内容は、実物のキャンバスに絵を描いたようなもので、その内容を動かすことは出来ませんでした。  
ゲームとして描画したオブジェクトを動かすには `setInterval()` や `requestAnimationFrame()` を使って描画ループを定義します。

## ボールを右へ移動させる
以下はボールオブジェクトをを右へ動かす例です。

### script.js
```js
// ボールの定義
var ballX = 50;
var ballY = 50;
var ballRadius = 10;
ctx.fillStyle = "#FF0000";

function drawScene() {
	// ボールの描画開始
	ctx.beginPath();
	// (ballX, ballY) に半径 ballRadius、0～2πラジアンの円弧(つまり円)
	ctx.arc(ballX, ballY, ballRadius, 0, Math.PI * 2);
	ctx.fill();
	ctx.closePath();
	// ボールを右へ動かす
	ballX += 5;
}
setInterval(drawScene, 10); // 10ms毎のループ
```

### 実行結果
![実行結果3](image-3.png)
実行すると、赤の太い線が右に伸びていく様子が見られます。

先ほど「これまでの内容は、実物のキャンバスに絵を描いたようなもので...」
と説明したように、  一度描いた内容はキャンバスにインクとして染みついており、**次の描画をしたからといって前の描画が消えることはありません**。  
これを解決するには、これまでの描画を削除する処理を、描画の前に加えねばなりません。

### script.js
```js
var ballX = 50;
var ballY = 50;
var ballRadius = 10;
ctx.fillStyle = "#FF0000";

function drawScene() {
	// (0, 0) から (canvas.width, canvas.height)までを削除
	ctx.clearRect(0, 0, canvas.width, canvas.height);

	ctx.beginPath();
	ctx.arc(ballX, ballY, ballRadius, 0, Math.PI * 2);
	ctx.fill();
	ctx.closePath();

	ballX += 5;
}
setInterval(drawScene, 10);
```
`clearRect()`によってキャンバスの左上から右下までを一度削除し、まっさらな状態からもう一度描画を行っています。  
ぱらぱら漫画をイメージすると理解しやすいかもしれません。


# リファレンス

## よく使うメソッドやプロパティ
- fillStyle
  - プロパティ
  - `"#FF0000"`や`"red"`のような色を代入することで、**塗りつぶし**の色を指定する
- strokeStyle
  - プロパティ
  - `"#FF0000"`や`"red"`のような色を代入することで、**線**の色を指定する
- lineWidth
  - プロパティ
  - 線の太さを整数で指定する
- fillRect(x, y, w, h)
  - メソッド
  - `(x, y)` を起点に、横`w`、縦`h`の長方形を塗りつぶしで描画する
- strokeRect(x, y, w, h)
  - メソッド
  - `(x, y)` を起点に、横`w`、縦`h`の長方形の枠を描画する
- beginPath()
  - メソッド
  - パスの生成を開始する
- moveTo()
  - メソッド
  - パスの開始点を指定する(キャンバスに筆を置くイメージ)
- lineTo()
  - メソッド
  - パスを伸ばしていく(キャンバス上の筆をこの点に向かって移動させるイメージ)
- closePath()
  - メソッド
  - パスを閉じ、開始点と終了点を結ぶ
- fill() / stroke()
  - メソッド
  - 完成したパスを塗りつぶす / 線として描画する
- arc(x, y, r, startAngle, endAngle [, counterclockwise])
  - メソッド
  - `(x, y)` を中心に半径`r`の円弧の**パス**を追加する
  - `startAngle` から `endAngle` までの角度で弧を描く
  - 角度はラジアンで指定し、0は時計の3時の方角
  - 回転は既定で時計回りで、`counterclockwise` を `true` にすると反時計回りになる
- drawImage(image, x, y)
  - メソッド
  - `(x, y)` に `image` で指定した画像を描画する
  - `image = new Image()` などのようにして imageインスタンスを得た後、`image.src = [ファイルパス]` のように画像を指定するとよい
- fillText(text, x, y) / strokeText(text, x, y)
  - メソッド
  - `text` で指定した文字列を `(x, y)` を起点に描画する
- textAlign
  - プロパティ
  - テキストを揃える位置を指定する
  - `"left"` `"right"` `"center"` などが指定できる
- textBaseline 
  - プロパティ
  - テキストを描画する際の基準線を指定する(縦方向)
  - `"top"` `"middle"` `"bottom"` `"alphabetic"` `"ideographic"` など
  - `"ideographic"` は日本語、中国語、韓国語で意味を持つ
- font
  - プロパティ
  - `font = "bold 48px serif"` などのように使用し、テキストのフォントファミリーなどを指定する

## 参考
[mdn web docs](https://developer.mozilla.org/ja/docs/Web/API/CanvasRenderingContext2D)
