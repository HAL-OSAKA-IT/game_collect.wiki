# Webゲーム制作チュートリアル - フラッピーバード
[Webゲームの概要](https://github.com/HAL-OSAKA-IT/game_collect/wiki/Webゲーム_概要) を読まれた方向けの実践編として、フラッピーバードというゲームが完成するまでの流れを説明します。

フラッピーバードとは、ボタンを押してプレイヤーキャラクターをジャンプさせ、次々と迫る障害物を回避していくゲームのことです。  
障害物にぶつかることなく、出来るだけ長く持ちこたえることが目的となります。


## 目次
1. [キャンバスの用意](#キャンバスの用意)
2. [タイトル画面とキー入力](#タイトル画面とキー入力)
3. [プレイヤーキャラクターの実装](#プレイヤーキャラクターの実装)
4. [障害物(ゲート)の作成](#障害物(ゲート)の作成)
5. [落下によるゲームオーバー](#落下によるゲームオーバー)
6. [ゲートの当たり判定](#ゲートの当たり判定)
7. [ゲート出現位置のランダム化とスコア](#ゲート出現位置のランダム化とスコア)
8. [音楽と効果音](#音楽と効果音)


## キャンバスの用意
まずはゲーム画面となるキャンバスを配置します。  
同時にゲーム制御用のスクリプトも用意し、ページに読み込んでおきます。  
ここでの手順は[Webゲームの概要の基本の記述](https://github.com/HAL-OSAKA-IT/game_collect/wiki/Webゲーム#基本の記述)とほぼ同じですが、説明のしやすさのためにファイル構造が異なっています。  
以降のスクリプトを記述する際は、どのファイルに書くべきかの確認を忘れないでください。

### ファイル構造
```
.
├──■ index.html
├──□ image
│  └──■ bird.png
│
└──□ js
   ├──■ canvas.js
   ├──■ variable.js
   ├──■ process.js
   ├──■ input.js
   ├──■ draw.js
   └──■ main.js
```
■ はファイルを、☐ はフォルダを表しています。  
`image` フォルダ内の `bird.png` は [こちら](https://www.flaticon.com/free-icon/bird_3375739?term=bird&related_id=3375739) を使用してください(他の画像でも構いません)。

### index.html
```html
<!DOCTYPE html>
<html lang="ja">
<head>
	<meta charset="UTF-8">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
	<title>Tutorial</title>
</head>
<body>
	<!-- ゲームの画面となるキャンバス -->
	<canvas id="gameCanvas" style="background-color: lightcyan; display: block; margin: 0 auto;"></canvas>
	<!-- 制御用のJavascript -->
	<script src="js/canvas.js"></script>
	<script src="js/variable.js"></script>
	<script src="js/process.js"></script>
	<script src="js/input.js"></script>
	<script src="js/draw.js"></script>
	<script src="js/main.js"></script>
</body>
</html>
```

### canvas.js
```js
// キャンバス要素を取得
const canvas = document.getElementById("gameCanvas");
// ゲーム画面の大きさ: 960 x 640
const gameWidth = 960;
const gameHeight = 640;
canvas.width = gameWidth;
canvas.height = gameHeight;
// キャンバス操作用
const ctx = canvas.getContext("2d");
```

### 実行結果
![実行結果1](image-4.png)

横方向の中央に空色のキャンバスが表示されます。  
※これ以降、実行結果はゲーム画面のみ表示します。


## タイトル画面とキー入力
ここでは以下のことを行います。
- メインループ(描画ループ)を定義する
- キーボードの入力を判定できるようにする
- タイトル画面を表示し、キー入力で次の画面へ進めるようにする

### variable.js
```js
// ゲームの進行を管理(0:タイトル, 1:プレイ中, 2:ゲームオーバー)
var gameState = 0;
// キーボード(スペースキー)の入力を管理するフラグ
var isPressed = false;
```

### process.js
```js
// ゲームの開始処理
function gameStart() {
	// 状態をプレイ中に
	gameState = 1;
}
```

### input.js
```js
// キー入力イベントの判定
document.addEventListener("keydown", function(event) {
	if(event.key === " " && isPressed === false) {
		playerInput();
		isPressed = true;
	}
});
document.addEventListener("keyup", function(event) {
	if(event.key === " ") {
		isPressed = false;
	}
});

// スペースキーを押下した瞬間のみ呼び出し
function playerInput() {
	switch (gameState) {
		case 0:
			gameStart();
			break;
	}
}
```
ゲームの操作はスペースキーで行うようにします。  
キーの種類は `event.key === " "` で限定しています。

キーを押し続けたら連続して文字が入力されるのと同じように、 `keydown` イベントも連続して何度も呼び出される可能性があります。  
そのため `keyup` イベントと組み合わせて**押した瞬間**を判定します。

`gameState` を使った `switch`文は、今後の追記のために使用しています。

### draw.js
```js
// タイトル画面(ゲームスタート前)を描画する処理
function drawTitleScene() {
	if(gameState === 0) {
		// ゲームスタート以前に表示するテキスト
		ctx.fillStyle = "black";
		ctx.textAlign = "center";
		ctx.textBaseline = "middle";
		ctx.font = "60px Zen Kaku Gothic New";
		ctx.fillText("フラッピーバード", gameWidth*0.5, gameHeight*0.25);
		ctx.font = "20px Zen Kaku Gothic New";
		ctx.fillText("スペースキーを押してスタート", gameWidth*0.5, gameHeight*0.75);
	}
}
```

### main.js
```js
// ゲームのメインループ
function main() {
	// 描画の初期化
	ctx.clearRect(0, 0, gameWidth, gameHeight);
	// 描画系処理
	drawTitleScene();
}

// 10msごとに実行
setInterval(main, 10);
```

### 実行結果
![実行結果2](image-5.png)

スペースキーを押すと文字が消えることを確認してください。


## プレイヤーキャラクターの実装
ここでは以下のことを行います。
- プレイヤーキャラクターとして、 `bird.png` を表示する
- プレイヤーキャラクターが重力に従って落下する
- スペースキーを押すとプレイヤーキャラクターがジャンプ(羽ばたき)をする

### variable.js
フラグの定義の下に追記
```js
// プレイヤーキャラクターの画像
const playerImage = new Image();
playerImage.src = "image/bird.png";
const playerW = 60;
const playerH = 60;
// プレイヤーキャラクターの座標(xは固定)
const playerX = gameWidth * 0.18;
var playerY = gameHeight * 0.2;
// プレイヤーキャラクターの落下速度
var playerSpeed = 0;
// プレイヤーキャラクターのジャンプの初速
const playerJumpSpeed = -4;

// 重力加速度
const gravity = 9.8 / 100;
// 最大落下速度
const maxSpeed = 6;
```

### process.js
`gameStart()` に `playerSpeed = 0` を追記し、その下にも追記
```js
// ゲームの開始処理
function gameStart() {
	// プレイヤーの落下速度の初期化
	playerSpeed = 0;
	// 状態をプレイ中に
	gameState = 1;
}

// スペースキーを押したらジャンプする
function jumpPlayer() {
	playerSpeed = playerJumpSpeed;
}

// プレイヤーの落下処理
function fallPlayer() {
	// プレイ中のみ有効
	if(gameState === 1) {
		// プレイヤーを落下(負の場合上昇)させる
		playerY += playerSpeed;
		// 落下速度を加速(「加速後の速度」と「最大速度」を比較し、小さい方を代入)
		playerSpeed = Math.min(playerSpeed + gravity, maxSpeed);
	}
}
```

### input.js
`playerInput()` に追記
```js
// スペースキーを押下した瞬間のみ呼び出し
function playerInput() {
	switch (gameState) {
		case 0:
			gameStart();
			break;

		case 1:
			// ゲーム中はジャンプボタンとして機能
			jumpPlayer();
			break;
	}
}
```

### draw.js
`drawTitleScene()` の下に追記
```js
// プレイヤーキャラクターの描画
function drawPlayer() {
	// WとHで画像サイズを指定
	ctx.drawImage(playerImage, playerX, playerY, playerW, playerH);
}
```

### main.js
`main()` に `fallPlayer()` と `drawPlayer()` の呼び出しを追記
```js
// ゲームのメインループ
function main() {
	// 描画の初期化
	ctx.clearRect(0, 0, gameWidth, gameHeight);
	// 内部処理系
	fallPlayer();
	// 描画系処理
	drawTitleScene();
	drawPlayer();
}
```

### 実行結果
![実行結果3](image-6.png)

スペースキーを押すと鳥が落下し始め、さらにスペースキーを押すと鳥が羽ばたきます。


## 障害物(ゲート)の作成
ここでは以下のことを行います。
- 障害物を描画する
- 障害物を画面右から左へ流れさせる

### 障害物について
以下の画像の灰色の部分が障害物です。  
プレイヤーキャラクターは2つの障害物の間を通っていくことになります。

以降、2つの障害物を1組にしたものを `ゲート(gate)` と呼称します。

![ゲート](image-7.png)

<br>

実装する際、1つのゲートのために上下2つの障害物を管理することは煩雑なため、少し工夫をします。  
その工夫とは、ゲートの隙間のみを管理するというものです。  

![ゲートの隙間](image-8.png)

<br>

上の画像の赤の点線部分がゲートの隙間にあたります。  
この隙間の左上の点を `(x, y)` 、隙間の高さを `gateH` とすると、上下の障害物は次のように表すことができます。

![障害物の管理](image-9.png)

次に記述するプログラムにはこの考え方が使用されています。  
プログラムの意味で悩んだ場合はこれらの図を参考にしてください。

### variable.js
重力加速度などの定義の下に追記
```js
// ゲートの個数
const gateCount = 3;
// ゲートの流れる速度
const gateSpeed = 2;
// ゲートの横幅
const gateW = 30;
// ゲートの空いている高さ
const gateH = 240;
// ゲート間の距離
const gateDistance = (gameWidth + gateW) / gateCount;
// ゲートのデータ管理用配列
var gates = [];
```

### process.js
`fallPlayer()` の下に追記
```js
// ゲートの初期位置を設定
function initGate() {
	for(let i=0; i<gateCount; i++) {
		// ゲートの間隔を離して設置しておく
		const x = gameWidth + gateDistance*i;
		// ゲートの高さを設定(あとで)
		const y = 200;
		gates[i] = {x: x, y: y};
	}
}

// ゲートを左から右へ移動
function moveGate() {
	// プレイ中のみ有効
	if(gameState === 1) {
		for(let i=0; i<gateCount; i++) {
			// 移動
			gates[i].x -= gateSpeed;
			// 画面左から画面外へ行ったら、右端からもう一度流れる
			if(gates[i].x < -gateW) {
				gates[i].x += gameWidth + gateW;
			}
		}
	}
}
```
<br>

`gameStart()` に `initGate()` の呼び出しを追記
```js
// ゲームの開始処理
function gameStart() {
	// ゲートの配置を初期化
	initGate();
	// 状態をプレイ中に
	gameState = 1;
}
```

### draw.js
`drawPlayer()` の下に追記  
アルゴリズムは [障害物について](#障害物について) を参考に
```js
// ゲートの描画
function drawGate() {
	// ゲートはプレイ中とゲームオーバー時に描画
	if(gameState >= 1) {
		// 色を設定
		ctx.fillStyle = "#DD8800";
	
		for(let i=0; i<gateCount; i++) {
			// 座標や長さなど
			let x = gates[i].x;
			let y;
			let w = gateW;
			let h;
	
			// ゲートの上部分
			y = 0;
			h = gates[i].y;
			ctx.fillRect(x, y, w, h);
			// ゲートの下部分
			y = gates[i].y + gateH;
			h = gameHeight - gates[i].y - gateH;
			ctx.fillRect(x, y, w, h);
		}
	}
}
```

### main.js
`main()` に `moveGate()` と `drawGate()` の呼び出しを追記
```js
function main() {
	// 描画の初期化
	ctx.clearRect(0, 0, gameWidth, gameHeight);
	// 内部処理系
	fallPlayer();
	moveGate();
	// 描画系処理
	drawTitleScene();
	drawPlayer();
	drawGate();
}
```

### 実行結果
![実行結果4](image-10.png)

スペースキーを押すと右から障害物が流れてきます。


## 落下によるゲームオーバー
ここでは以下のことを行います。
- プレイヤーキャラクターが画面下部から画面外に出るとゲームオーバーに
- ゲームオーバー画面の作成
- ゲームオーバーからタイトル画面への遷移
- 画面最上部より上に行けないようにする

### process.js
`fallPlayer()` の落下処理の下に追記
```js
// プレイヤーの落下処理
function fallPlayer() {
	// プレイ中のみ有効
	if(gameState === 1) {
		// プレイヤーを落下(負の場合上昇)させる
		playerY += playerSpeed;

		// 画面最上部より上に行けないように
		if(playerY < 0) {
			playerY = 0;
			playerSpeed = 0;
		}
		// 画面最下部より下に落ちるとゲームオーバー
		if(playerY > gameHeight) {
			gameState = 2;
		}

		// 落下速度を加速(「加速後の速度」と「最大速度」を比較し、小さい方を代入)
		playerSpeed = Math.min(playerSpeed + gravity, maxSpeed);
	}
}
```
<br>

`moveGate()` の下に追記
```js
// ゲーム終了時の処理
function gameReset() {
	gameState = 0;
	playerY = gameHeight * 0.2;
}
```

### input.js
`playerInput()` に `gameReset()` の呼び出しを追記
```js
// スペースキーを押下した瞬間のみ呼び出し
function playerInput() {
	switch (gameState) {
		case 0:
			gameStart();

		case 1:
			// ゲーム中はジャンプボタンとして機能
			jumpPlayer();
			break;

		case 2:
			// ゲームオーバー画面で押すと初期化後タイトル画面へ
			gameReset();
			break;
	}
}
```

### draw.js
`drawGate()` の下に追記
```js
// ゲームオーバー画面を描画する処理
function drawGameover() {
	if(gameState === 2) {
		// ゲームスタート以前に表示するテキスト
		ctx.fillStyle = "black";
		ctx.textAlign = "center";
		ctx.textBaseline = "middle";
		ctx.font = "60px Zen Kaku Gothic New";
		ctx.fillText("ゲームオーバー", gameWidth*0.5, gameHeight*0.25);
		ctx.font = "20px Zen Kaku Gothic New";
		ctx.fillText("スペースキーを押してタイトルへ", gameWidth*0.5, gameHeight*0.75);
	}	
}
```

### main.js
`main()` に `drawGameover()` を追記
```js
// ゲームのメインループ
function main() {
	// 描画の初期化
	ctx.clearRect(0, 0, gameWidth, gameHeight);
	// 内部処理系
	fallPlayer();
	moveGate();
	// 描画系処理
	drawTitleScene();
	drawPlayer();
	drawGate();
	drawGameover();
}
```

### 実行結果
![実行結果5](image-11.png)
スペースキーを連打しても画面最上部にぶつかるようになります。  
また画面最下部に落下するとゲームオーバーと表示され、スペースキーを押すとタイトル画面に遷移します。


## ゲートの当たり判定
ここでは以下のことを行います。
- ゲートの当たり判定を実装する
- ゲートにプレイヤーキャラクターがぶつかるとゲームオーバー

### 当たり判定の考え方
このチュートリアルでは長方形同士の当たり判定(衝突判定)を実装します。  

プレイヤーキャラクターとゲートがぶつかっているかを検知するためには、プレイヤーキャラクターとゲートそれぞれの、座標や大きさについて考える必要があります。

プレイヤーキャラクターの座標 `(playerX, playerY)` が表しているのは、表示している画像の左上の点です。  
この座標に `playerW` と `playerH` も併せて考えることで、当たり判定を実装します。

次の2枚の画像は、当たり判定をx軸方向とy軸方向に分けて表したものです。

![x軸方向の当たり判定](image-12.png)

次の条件を**両方**満たしているとき、x軸方向でぶつかっている
- プレイヤーキャラクターの右端 `playerX + playerW` が、ゲートの左端 `gateX` より右にある  
- プレイヤーキャラクターの左端 `playerX` が、ゲートの右端 `gateX + gateW` より左にある

<br>

![y軸方向の当たり判定](image-13.png)

次の条件の**いずれかを**満たしているとき、y軸方向でぶつかっている
- プレイヤーキャラクターの上端 `playerY` が、ゲートの上端 `gateY` より上にある  
- プレイヤーキャラクターの下端 `playerY + playerH` が、ゲートの下端 `gateY + gateH` より下にある

ゲートの座標については [障害物について](#障害物について) も参考にしてください。

### process.js
`gameReset()` の下に追記
```js
// ゲートとぶつかっているか調べる処理
function checkCollision() {
	// 各ゲート毎に調べる
	for(let i=0; i<gateCount; i++) {
		// x軸方向
		let isCollisionX = playerX + playerW > gates[i].x && playerX < gates[i].x + gateW;
		// y軸方向
		let isCollisionY = playerY < gates[i].y || playerY + playerH > gates[i].y + gateH;

		if(isCollisionX && isCollisionY) {
			return true;
		}
	}
	return false;
}
```
<br>

`fallPlayer()` に `checkCollision()` の呼び出しと判定を追記
```js
// プレイヤーの落下処理
function fallPlayer() {
	// プレイ中のみ有効
	if(gameState === 1) {
		// プレイヤーを落下(負の場合上昇)させる
		playerY += playerSpeed;

		// ゲートにぶつかっているか調べる
		let isCollision = checkCollision();

		// 画面最上部より上に行けないように
		if(playerY < 0) {
			playerY = 0;
			playerSpeed = 0;
		}
		// 画面最下部より下に落ちるか、ゲートにぶつかるとゲームオーバー
		if(playerY > gameHeight || isCollision) {
			gameState = 2;
		}

		// 落下速度を加速(「加速後の速度」と「最大速度」を比較し、小さい方を代入)
		playerSpeed = Math.min(playerSpeed + gravity, maxSpeed);
	}
}
```

### 実行結果
![実行結果6](image-14.png)
ゲートにぶつかり、ゲームオーバーが表示されることを確認してください。


## ゲート出現位置のランダム化とスコア
ここでは以下のことを行います。
- ゲートが出現する高さをランダムに決める
- 生存時間をスコアとして表示する

### variable.js
ゲート関連の定義の下に追記
```js
// スコア
var score = 0;
var maxScore = 0;
// スコア計測タイマー
var scoreTimer;
```

### process.js
`checkCollision()` の下に追記
```js
// スコアを計測する
function countScore() {
	score += 1;
}
```
<br>

`gameStart()` に スコアの計測処理を追記
```js
// ゲームの開始処理
function gameStart() {
	// プレイヤーの落下速度の初期化
	playerSpeed = 0;
	// ゲートの配置を初期化
	initGate();
	// スコアの計測
	score = 0;
	scoreTimer = setInterval(countScore, 100);
	// 状態をプレイ中に
	gameState = 1;
}
```
<br>

`fallPlayer()` のゲームオーバー処理に、スコアの後処理を追記
```js
// プレイヤーの落下処理
function fallPlayer() {
	// プレイ中のみ有効
	if(gameState === 1) {
		// プレイヤーを落下(負の場合上昇)させる
		playerY += playerSpeed;

		// ゲートにぶつかっているか調べる
		let isCollision = checkCollision();

		// 画面最上部より上に行けないように
		if(playerY < 0) {
			playerY = 0;
			playerSpeed = 0;
		}
		// 画面最下部より下に落ちるか、ゲートにぶつかるとゲームオーバー
		if(playerY > gameHeight || isCollision) {
			// スコア計測タイマー停止
			clearInterval(scoreTimer);
			// ハイスコア更新
			maxScore = Math.max(score, maxScore);

			gameState = 2;
		}

		// 落下速度を加速(「加速後の速度」と「最大速度」を比較し、小さい方を代入)
		playerSpeed = Math.min(playerSpeed + gravity, maxSpeed);
	}
}
```
<br>

`initGate()` のゲートの高さを決める処理を編集
```js
// ゲートの初期位置を設定
function initGate() {
	for(let i=0; i<gateCount; i++) {
		// ゲートの間隔を離して設置しておく
		const x = gameWidth + gateDistance*i;
		// ゲートの高さを設定
		const y = Math.random() * (gameHeight - gateH);
		gates[i] = {x: x, y: y};
	}
}
```

### draw.js
`drawTitleScene()` と `drawGameover()` に スコアを表示する処理を追記
```js
// タイトル画面(ゲームスタート前)を描画する処理
function drawTitleScene() {
	if(gameState === 0) {
		// ゲームスタート以前に表示するテキスト
		ctx.fillStyle = "black";
		ctx.textAlign = "center";
		ctx.textBaseline = "middle";
		ctx.font = "60px Zen Kaku Gothic New";
		ctx.fillText("フラッピーバード", gameWidth*0.5, gameHeight*0.25);
		ctx.font = "20px Zen Kaku Gothic New";
		ctx.fillText("スペースキーを押してスタート", gameWidth*0.5, gameHeight*0.75);
		ctx.fillText("スコア: " + score, gameWidth*0.5, gameHeight*0.5);
		ctx.fillText("ハイスコア: " + maxScore, gameWidth*0.5, gameHeight*0.55);
	}
}
```
```js
// ゲームオーバー画面を描画する処理
function drawGameover() {
	if(gameState === 2) {
		// ゲームスタート以前に表示するテキスト
		ctx.fillStyle = "black";
		ctx.textAlign = "center";
		ctx.textBaseline = "middle";
		ctx.font = "60px Zen Kaku Gothic New";
		ctx.fillText("ゲームオーバー", gameWidth*0.5, gameHeight*0.25);
		ctx.font = "20px Zen Kaku Gothic New";
		ctx.fillText("スペースキーを押してタイトルへ", gameWidth*0.5, gameHeight*0.75);
		ctx.fillText("スコア: " + score, gameWidth*0.5, gameHeight*0.5);
		ctx.fillText("ハイスコア: " + maxScore, gameWidth*0.5, gameHeight*0.55);
	}	
}
```
<br>

`drawGameover()` の下に追記
```js
// スコアの表示
function drawScore() {
	if(gameState === 1) {
		ctx.fillStyle = "black";
		ctx.font = "40px Zen Kaku Gothic New";
		ctx.fillText(score, gameWidth*0.5, gameHeight*0.1);
	}
}
```

### main.js
`main()` に `drawScore()` の呼び出しを追記
```js
// ゲームのメインループ
function main() {
	// 描画の初期化
	ctx.clearRect(0, 0, gameWidth, gameHeight);
	// 内部処理系
	fallPlayer();
	moveGate();
	// 描画系処理
	drawTitleScene();
	drawPlayer();
	drawGate();
	drawGameover();
	drawScore();
}
```

### 実行結果
![実行結果7](image-15.png)
![実行結果8](image-16.png)
![実行結果9](image-17.png)
タイトル画面とゲームオーバー画面にスコアの表記が加わりました。  
またプレイ中は上部にカウントアップされていくスコアが表示されます。


## 音楽と効果音
後日追記予定
