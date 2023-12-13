<!-- omit in toc -->
# Gitの使い方

## 1. クローンの手順

[クローンの説明はこちら](https://github.com/HAL-OSAKA-IT/game_collect/wiki/Gitについて#541-cloneクローン)

### 1.1. リモートリポジトリのURLを取得

リポジトリのトップページに表示されている`Code`からURLをコピー 
 
<img src="https://github.com/HAL-OSAKA-IT/game_collect/assets/109594862/407f75f6-625c-47d4-a0aa-294a976e9924" width="700px">

### 1.2. ソースツリーでクローン

ソースツリーでクローンを選んで`コピーしたURL`と`クローン先のディレクトリ`を入力

<img src="https://github.com/HAL-OSAKA-IT/game_collect/assets/109594862/5a5aa286-6dd4-4bd1-ac1d-5c6145601a7b" width="700px">

ソースツリー上でリポジトリが開けたら成功！

<img src="https://github.com/HAL-OSAKA-IT/game_collect/assets/109594862/5680db95-6b41-429a-bf30-75406c8ff78d" width="700px">

## 2. コミットの手順

[コミットの説明はこちら](https://github.com/HAL-OSAKA-IT/game_collect/wiki/Gitについて#31-commitコミット)

ソースツリーで**作業をしたブランチ**を選択して**ファイルステータス**を表示する

<img src="https://github.com/HAL-OSAKA-IT/game_collect/assets/109594862/972956ba-0ddc-4eac-9e7a-bf8b196b5827" width="700px">

<img src="https://github.com/HAL-OSAKA-IT/game_collect/assets/109594862/e3040f25-bfd4-4572-b49b-56b5239abc31" width="700px">

ドラッグ&ドロップでステージングしたいファイルを移動させる

<img src="https://github.com/HAL-OSAKA-IT/game_collect/assets/109594862/06389633-09ac-4991-967e-c1579aa3937a" width="700px">

コメントを書いてコミット

<img src="https://github.com/HAL-OSAKA-IT/game_collect/assets/109594862/0eea7e4a-a775-4b84-9eb2-f074ec16eb48" width="700px">

## 3. プッシュの手順

[プッシュの説明はこちら](https://github.com/HAL-OSAKA-IT/game_collect/wiki/Gitについて#542-pushプッシュ)

コミットが完了すると画像のような表示になると思います。

<img src="https://github.com/HAL-OSAKA-IT/game_collect/assets/109594862/75f404be-93ae-4feb-af5a-d436b2b5fd99" width="700px">

赤枠にはコミットの履歴と、どのリポジトリがどこにいるのかが表示されています。

ここの`origin/`とついているものが**リモートリポジトリ**で、ついていないものが**ローカルリポジトリ**です。

今はコミット(ローカルの変更)をした段階なので、**リモートに反映されていない**ことが確認できます。

ではプッシュをして反映させてみましょう。

上のプッシュをクリックします。

<img src="https://github.com/HAL-OSAKA-IT/game_collect/assets/109594862/4f7449cf-a1ce-4cbe-bc3c-2cc78169fabb" width="700px">

すると下のような画面がでるので、**プッシュ先のリポジトリ**と**プッシュ元のブランチ**、**プッシュ先のブランチ**を確認して右下のプッシュをクリック

<img src="https://github.com/HAL-OSAKA-IT/game_collect/assets/109594862/e94e3a02-f881-416a-a798-8e31a6c9bde3" width="700px">

## 4. プルの手順

[プルの説明はこちら](https://github.com/HAL-OSAKA-IT/game_collect/wiki/Gitについて#543-pullプル)

画面上部のプルをクリック

<img src="https://github.com/HAL-OSAKA-IT/game_collect/assets/109594862/9198b601-b925-467e-b64d-acbf85ff9c1c" width="700px">

<img src="https://github.com/HAL-OSAKA-IT/game_collect/assets/109594862/b9f0c0ee-1620-4b09-8dd0-dac27e588f82" width="700px">

## 5. コンフリクトの解消手順

[コンフリクトの説明はこちら](https://github.com/HAL-OSAKA-IT/game_collect/wiki/Gitについて#6-conflictコンフリクト)

コンフリクトが発生するとこのようなエラーがでます。

<img src="https://github.com/HAL-OSAKA-IT/game_collect/assets/109594862/f5bfc308-595b-4cda-8883-7400dc0bc0e2" width="700px">

解消したい時は一度この画面をとじてリモートリポジトリの最新の状態をプルしましょう。

<img src="https://github.com/HAL-OSAKA-IT/game_collect/assets/109594862/331050aa-9bca-4a5b-bb0f-49335853070d" width="700px">

するとこのような表示が出ると思います。

<img src="https://github.com/HAL-OSAKA-IT/game_collect/assets/109594862/301b3776-87b2-4839-a31b-991ab3b4dee5" width="700px">

この画面を閉じてエディター(VSCode)を開くとコンフリクトしたファイルがこのようになっています。

<img src="https://github.com/HAL-OSAKA-IT/game_collect/assets/109594862/f50d58d0-c312-428c-b2dd-e0127e375c99" width="700px">

右下の**マージエディターで解決**をクリックすると下の画面になります。  
ここでどっちの変更を優先するのか、どちらも反映させるのかなどを選択します。

今回の場合は両方を合わせた状態にしたいので両方適用させます。

<img src="https://github.com/HAL-OSAKA-IT/game_collect/assets/109594862/388be822-0623-409f-ac18-f31aa7953d18" width="700px">

下の部分を最終的になっててほしい状態に編集します。

<img src="https://github.com/HAL-OSAKA-IT/game_collect/assets/109594862/a9d4107f-2d30-4ebf-ae21-1a0efb83eb79" width="700px">

右下のマージの完了を押してコミット・プッシュをやり直すと完了です！
