# 今回のテーマ

- Photon を使って、以下を同期するアプリケーションを作る
  - Transform（位置情報等）
  - Animator（Animator のパラメーター）
- Rigidbody を同期するアプリケーションをつくる

# 課題

1. プロジェクトは先週のプロジェクトを引き続き使う
2. [1st_week_excercise.unitypackage](https://github.com/dsuz/2019-1st-term-network-game-development/raw/master/UnityPackages/1st_week_excercise.unitypackage) をプロジェクトにインポートする
3. Excercise シーンを開き、WASD とスペースで操作できることを確認する
   - Unity のバージョンによってはここで問題が起きる場合がある
4. このキャラクターの位置情報等を同期するように改造せよ

# 同期の制限を確認する

現在は Transform を同期しているが、「ローカルではない」ネットワークオブジェクトの Tranform を操作しても同期されないことを確認しておくこと。

確認方法としては、ビルドしたものと Unity Editor 上でアプリを実行し、Photon View コンポーネントの Controlled locally にチェックが入っていないオブジェクトの Transform を操作する。この操作をもう一方のウィンドウをみながらやってみる。

逆に Controlled locally なオブジェクトの Transform を操作し、それが同期されることも確認しておくこと。

# Rigidbody を同期する

1. [2nd_week_assets.unitypackage](https://github.com/dsuz/network-game-dev-2nd-half-2019/raw/master/UnityPackages/2nd_week_assets.unitypackage) をダウンロード・インポートする
2. ビルドして実行し、ネットワークアプリケーションとして実行できることを確認する
3. このアプリケーションは弾を発射することができる。弾を当てて挙動を確認する
4. このプレハブは Photon Transform View ではなく、Photon Rigidbody View を使っている
   - Photon Transform View での動作確認もできるとよい
5. 弾を発射して同期したり、発射された弾を破棄したりしている
   - この部分で Photon の API を使っている

## 課題

このアプリケーションに以下のような改造を試みよ。

1. 台から落ちたらゲームオーバーとする
   - 画面表示や画面遷移などを作る
2. タンクにライフを設定し、弾が当たるとライフが減り、0 になるとゲームオーバーとする
   - 周囲を壁で囲ってもよいでしょう
3. その他、自由に改造してみるとよいでしょう