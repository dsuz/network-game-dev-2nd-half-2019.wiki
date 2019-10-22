# 今回のテーマ

- PRC (PunRPC)

# プロジェクトのない人は

1. 新しい 3D プロジェクトを作る
2.  [Photon のダッシュボード](https://dashboard.photonengine.com/)にアクセスして Photon Realtime のアプリケーションを作り、Application ID (AppId) をコピーする 
3.  Asset Store から [PUN2 - Free](https://assetstore.unity.com/packages/tools/network/pun-2-free-119922) をインポートする 
4. AppId の入力ダイアログが表示されるので、コピーした AppId を貼り付ける
   - この時に AppId を貼り付けなかった場合は、Project から PhotonServerSettings というアセットを探し、Inspector から設定する
5. [3rd_week_completed.unitypackage](https://github.com/dsuz/network-game-dev-2nd-half-2019/raw/master/UnityPackages/3rd_week_completed.unitypackage) をダウンロードし、プロジェクトにインポートする

# 準備

1. プロジェクトは先週のプロジェクトを引き続き使う
2. [4th_week_assets.unitypackage](https://github.com/dsuz/network-game-dev-2nd-half-2019/raw/master/UnityPackages/4th_week_assets.unitypackage) をプロジェクトにインポートする
3. GameScene を Scenes In Build を追加してビルドする
4. 2つ（以上）クライアントを起動して動作を確認する

## 期待する挙動

砲弾がタンクに当たったら、どのプレイヤーがいくつダメージを受けたかがログとして出力される。

# PunRPC

PunRPC (Photon Unity Network Remote Procedure Call) を使うことで、リモート クライアントのコンポーネントに実装された関数を呼び出すことができる。

PunRPC を使うには、以下が必要である。

- PunRPC をする（コンポーネントが追加されている）オブジェクトに PhotonView コンポーネントが追加されている
- PunRPC する関数に [PunRPC] ([Photon.Pun.PunRPC]) 属性が付けられていること
- [PunRpc] 属性が付いた関数を PhotonView.RPC 関数を使って呼び出していること

なお、PhotonView.RPC 関数を使った PunRPC では「リモートだけ呼び出す」「リモートもローカルも呼び出す」「ターゲットとなる Player(s)」を選んで呼び出すことができる。

今回のサンプルでは、[TankController](https://github.com/dsuz/network-game-dev-2nd-half-2019/blob/master/Assets/TankController.cs) に PunRPC を使った処理が使われている。RPC を使って「どのプレイヤーが」「いくつのダメージを受けたか」という情報を自分と他のクライアントに送っている。

## 参考

- [UnityでPUNを使ったオンラインマルチプレイの実装 -PunRPC編-](https://tech.pjin.jp/blog/2016/09/25/unity_pun_5/)
- [PhotonView.RPC](https://doc-api.photonengine.com/en/pun/v2/class_photon_1_1_pun_1_1_photon_view.html#ae845a1e7682ac4527c2a50a427f96df8)

その他、PunRPC で検索することで様々な記事を見つけられる。

# 課題

このアプリケーションに以下の改造をせよ。

1. Tank にライフを実装し、ダメージを受けたらライフを減らす
2. Tank のライフが 0 になったら、Tank のオブジェクトを破棄する
3. Tank のライフが見えるようにする
   - ゲージなどの UI でもよいし、数字を表示してもよい

# 発展課題

このアプリケーションに以下の改造をせよ。

- 砲弾（弾丸）を高速にする
  - 問題は、弾丸が高速だと衝突判定が発生しない（すり抜ける）ことである
  - どのようにして「当たった」かを工夫してダメージを判定しなけばならない
  - ヒント: Raycast を使う