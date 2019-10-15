# 今回のテーマ

- Local ともう一人ではなく、３人以上のプレイヤーを同時にプレイさせる

# 準備

1. プロジェクトは先週のプロジェクトを引き続き使う
2. [3rd_week_assets.unitypackage](https://github.com/dsuz/network-game-dev-2nd-half-2019/raw/master/3rd_week_assets.unitypackage) をプロジェクトにインポートする
3. GameScene を Scenes In Build を追加してビルドする
4. 3つ以上、あるいは５つ以上クライアントを起動して動作を確認する

# ３人以上のプレイヤーを識別するには

NetworkGameManager に以下のような修正をしている。

- [PhotonNetwork.LocalPlayer.ActorNumber](https://doc-api.photonengine.com/en/pun/v2/class_photon_1_1_realtime_1_1_player.html#ae336775e717f1f825f2955fc8b627738) を使ってプレイヤーの ID を取得している
- Transform[] m_spawnPoints として spawnPoints を配列として設定する
- RoomOptions.MaxPlayers を m_spawnPoints.Length に制限する
- プレイヤーの ID によって m_spawnPoints の中の異なる要素の場所にプレイヤーを spawn させる
- プレイヤーが一旦部屋から抜けた後に別のプレイヤーが来た場合は、中央からプレイヤーを spawn させる
  - その際にプレイヤーが向く方向はランダムとしている

ポイントは PhotonNetwork.LocalPlayer.ActorNumber を使ってプレイヤーの ID を取得するところである。これは入室順に 1 から順に振られる。

プレイヤーが途中で抜けた場合はその ID は欠番となる。（例: プレイヤー 1, 2, 3, 4 が居て、2 が抜けた後、その次に参加したプレイヤーには 5 が振られる）

プレイヤー ID は入室した時に振られるので、それ以前に取得しようとしても -1 が返ってくることに注意すること

# 課題

このアプリケーションに以下のような改造を試みよ。

1. 台から落ちたらゲームオーバーとする
   - 画面表示や画面遷移などを作る
2. タンクにライフを設定し、弾が当たるとライフが減り、0 になるとゲームオーバーとする
   - 周囲を壁で囲ってもよいでしょう
3. その他、自由に改造してみるとよいでしょう

