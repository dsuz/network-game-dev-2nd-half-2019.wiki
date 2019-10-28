# 今回のテーマ

- （ネットワーク越しの）イベント

# プロジェクトのない人は

1. 新しい 3D プロジェクトを作る
2.  [Photon のダッシュボード](https://dashboard.photonengine.com/)にアクセスして Photon Realtime のアプリケーションを作り、Application ID (AppId) をコピーする 
3.  Asset Store から [PUN2 - Free](https://assetstore.unity.com/packages/tools/network/pun-2-free-119922) をインポートする 
4. AppId の入力ダイアログが表示されるので、コピーした AppId を貼り付ける
   - この時に AppId を貼り付けなかった場合は、Project から PhotonServerSettings というアセットを探し、Inspector から設定する
5. [4th_week_completed.unitypackage](https://github.com/dsuz/network-game-dev-2nd-half-2019/raw/master/UnityPackages/4th_week_completed.unitypackage) をダウンロードし、プロジェクトにインポートする

# Event の動作を確認する

1. プロジェクトは先週のプロジェクトを引き続き使う
2. [5th_week_assets.unitypackage](https://github.com/dsuz/network-game-dev-2nd-half-2019/raw/master/UnityPackages/5th_week_assets.unitypackage) をプロジェクトにインポートする
3. /Assets/Event/ にある以下の２つのプレハブをシーンに配置する（GameScene に配置してよい）
   - RaiseEventButtonCanvasPrefab
   - ReceiveEventPrefab
4. シーンを実行する
5. 入室したら Raise Event ボタンをクリックする
6. ボタンを押すたびに Console に２つのログが追加されていれば正しく動作している
   - RaiseEventButtonCanvasPrefab にボタンがある
   - ボタンを押すとイベントが発生する
   - ReceiveEventPrefab でイベントを受け取り、ログを出している
7. ビルドして 2つ（以上）クライアントを起動し、片方のクライアントで発生したイベントを他方のクライアントで受け取れることを確認する
   - [ログを調べる](https://github.com/dsuz/network-game-dev-2nd-half-2019/wiki/3rd-term-1st-week#ログを調べる) を参照して、Tail でログをウォッチするとよい

# Event の実装方法

全体的に namespace があちこちに飛んでいるのでコーディング時には注意が必要である。基本的には Photon.Realtime, ExitGames.Client.Photon, Photon.Pun の３つを参照するとよい。詳細は以下の通り。

## Event を起こす (Raise/Fire)

[RaiseEvent.cs](https://github.com/dsuz/network-game-dev-2nd-half-2019/blob/master/Assets/Event/RaiseEvent.cs) に実装されている。イベントを起こすのに必要なことは以下の通り。

1. [Photon.Pun.PhotonNetwork.RaiseEvent()](https://doc-api.photonengine.com/en/pun/v2/class_photon_1_1_pun_1_1_photon_network.html#af05461cb7a83c79bbd206bb2ed2a07b8) メソッドを呼び出すことでイベントを起こせる
2. PhotonNetwork.RaiseEvent のパラメータの型は以下になる
   - [Photon.Realtime.RaiseEventOptions](https://doc-api.photonengine.com/en/pun/v2/class_photon_1_1_realtime_1_1_raise_event_options.html) （誰に送るかはここで指定する）
   - ExitGames.Client.Photon.SendOptions（リファレンスは見つからなかった）

その他の注意事項は以下の通り。

- イベントコードは 0~199 の範囲で指定できる
- RaiseEventOptions.Receiver に  [ReceiverGroup](https://doc-api.photonengine.com/en/pun/v2/namespace_photon_1_1_realtime.html#a8058430b43015a65b81946afb4017e41) を指定することで、All, Others, MasterClient から誰がイベントを受け取るのか指定できる
- イベントコード 200 以降は Photon のシステムが利用している
  - そのため 200 以降のイベントコードは指定できない（指定すると警告が出力され、イベントは発生しない）
- イベントを起こすコンポーネントは MonoBehaviourPunCallbacks を継承する必要はないし、オブジェクトに Photon View をアタッチしたりする必要はない
  - シンプルに PhotonNetwork.RaiseEvent を呼び出せばよい

## Event を受け取る (Receive)

イベントを受け取る方法は以下の２通りのやり方がある。

### IOnEventCallback インターフェイスでコールバックを受ける

[ReceiveEventA.cs](https://github.com/dsuz/network-game-dev-2nd-half-2019/blob/master/Assets/Event/ReceiveEventA.cs) に実装されている。イベントを受け取るのに必要な事は以下の通り。

1. MonoBehaviour の代わりに Photon.Pun.MonoBehaviourPunCallbacks クラスを継承する
2. [Photon.Realtime.IOnEventCallback](https://doc-api.photonengine.com/en/pun/v2/interface_photon_1_1_realtime_1_1_i_on_event_callback.html) インターフェイスも継承し、クラスに IOnEventCallback.OnEvent(ExitGames.Client.Photon.EventData) を実装する
3. イベントが Raise されると OnEvent メソッドが呼ばれる

注）イベントコードは EventData.Code プロパティ（型は byte）で受け取れるが、これが 200 以上のイベントは Photon のシステムイベントであるためハンドルしなくてよい

### PhotonNetwork.NetworkingClient.EventReceived に「呼び出されるメソッド」を登録する

[ReceiveEventB.cs](https://github.com/dsuz/network-game-dev-2nd-half-2019/blob/master/Assets/Event/ReceiveEventB.cs) に実装されている。イベントを受け取るのに必要な事は以下の通り。

1. ExitGames.Client.Photon.EventData 型の変数をパラメータとして受け取るメソッドを定義する
2. 定義したメソッドを [PhotonNetwork](https://doc-api.photonengine.com/en/pun/v2/class_photon_1_1_pun_1_1_photon_network.html).NetworkingClient.EventReceived イベントに登録する
3. イベントが Raise されると「登録したメソッド」が呼ばれるので、呼ばれた時の処理を実装する

注）

- イベントコードは EventData.Code プロパティ（型は byte）で受け取れるが、これが 200 以上のイベントは Photon のシステムイベントであるためハンドルしなくてよい
- イベントを起こすコンポーネントは MonoBehaviourPunCallbacks を継承する必要はないし、オブジェクトに Photon View をアタッチしたりする必要はない

## 参照

- [RPCs and RaiseEvent](https://doc.photonengine.com/ja-jp/pun/v2/gameplay/rpcsandraiseevent)
- [Migaration Notes](https://doc.photonengine.com/ja-jp/pun/v2/getting-started/migration-notes) - バージョン１でできたことをバージョン２ではどのようにやるかが説明されている

それ以外では、以下のキーワードで検索するとよい

- Photon.Pun.PhotonNetwork.RaiseEvent
- Photon.Realtime.IOnEventCallback
- PhotonNetwork.NetworkingClient.EventReceived

# 課題

以下のようなタイミングでイベントを起こし、イベントを受け取って処理を実行せよ。

1. タンクが倒されたら、タンクが倒されたことと、どのタンクが倒されたのかを画面に表示する
2. 残りプレイヤーが一人になったら、ゲームが終わったことを画面に表示する