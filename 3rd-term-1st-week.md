# 今回のテーマ

- Photon を使って、以下を同期するアプリケーションを作る
  - Transform（位置情報等）
  - Animator（Animator のパラメーター）
- ビルド済みアプリケーションのログを見る方法を学ぶ

# プロジェクトのセットアップ

1. 新しいプロジェクトを作る
   - プロジェクト テンプレートは 3D
2. [Photon のダッシュボード](https://dashboard.photonengine.com)にアクセスして Photon Realtime のアプリケーションを作り、Application ID (AppId) をコピーする
3. Asset Store から [PUN2 - Free](https://assetstore.unity.com/packages/tools/network/pun-2-free-119922) をインポートする
4. AppId の入力ダイアログが表示されるので、コピーした AppId を貼り付ける
   - この時に AppId を貼り付けなかった場合は、Project から PhotonServerSettings というアセットを探し、Inspector から設定する
5. [PhotonRealTime101.unitypackage](https://github.com/dsuz/2019-1st-term-network-game-development/raw/master/UnityPackages/PhotonRealTime101.unitypackage) をダウンロード、インポートする
6. GameScene を開いて実行し、WASD とスペースで操作することを確認する
7. GameScene を Scenes In Build に追加してビルドする
8. ビルドしたアプリケーションと Unity Editor 上で同時に実行して、互いに通信できることを確認する

# 仕組みを理解する

以下の重要なアセットについて学ぶ。

1. BallContoller - プレイヤーであるボールを動かすコンポーネント。ネットワーク特有の処理は何もない
2. NetworkGameManager - Photon に接続 → ロビーに参加 → 部屋の作成と入室 → プレイヤー生成 の処理を制御するコンポーネント
3. PlayerBallPrefab - プレイヤーのプレハブ。BallController が無効になっていることが重要。また、Photon 関連のコンポーネントが追加されていることも重要。

# ログを調べる

Unity Editor の Console に出力される内容は、ビルドしたアプリケーションでも実はファイルに出力されている。以下のマニュアルにその場所が説明されている。

- [ログファイル](https://docs.unity3d.com/ja/2017.1/Manual/LogFiles.html)

まず、ログファイルをテキスト エディタで開いてみる。

次に、以下の方法で、ログファイルを tail で表示する。

1. PowerShell を起動する
2. 次のコマンドを入力する
   - ```Get-Content -Wait -Tail 0 -Path "ログファイルをフルパスで指定する"```

これで、ビルドしたアプリケーションでも、Unity Editor で Console を見るのと同様にログを出力させることができる。

# 課題

1. [1st_week_excercise.unitypackage](https://github.com/dsuz/2019-1st-term-network-game-development/raw/master/UnityPackages/1st_week_excercise.unitypackage) をインポートする
2. Excercise シーンを開き、WASD とスペースで操作できることを確認する
   - Unity のバージョンによってはここで問題が起きる場合がある
3. このキャラクターの位置情報等を同期するように改造せよ

