# 今回のテーマ

- NCMB を利用したログイン・ユーザー認証・ユーザー管理の機能について学ぶ

# 準備・動作確認

1. 先週まで作業していたプロジェクトがある人はそれを開く
   - ない人は新たにプロジェクトを作る
2. [NCMB のログインページ](https://console.mbaas.nifcloud.com/login) から NCMB にログインし、アプリケーションがあれば「アプリ設定」から 「API キー」の「アプリケーションキー」と「クライアントキー」をコピーできる状態にする
   - アプリケーションがなければ新しく作る
3. [NCMB の SDK ダウンロードページ](https://mbaas.nifcloud.com/doc/current/introduction/sdkdownload_unity.html) から「github 上のリリースページ」を開き、最新版の SDK をダウンロードしてプロジェクトにインポートする
   - SDK は zip でダウンロードされてくるので、展開して .unitypackage ファイルをインポートすること
4. [7th_week_assets.unitypackage](https://github.com/dsuz/network-game-dev-2nd-half-2019/raw/master/UnityPackages/7th_week_assets.unitypackage) をダウンロードしてプロジェクトにインポートする
5. /Assets/UserManagement/Scene シーンを開き、以下の設定をする
   - NCMBSettings オブジェクトに追加されている NCMBSettings コンポーネントの Application Key, Client Key に、NCMB のアプリ設定からアプリケーションキーとクライアントキーをコピペする
   - NCMB ではこのコンポーネントを「NCMBSettings」という名前のオブジェクトに追加しなければならない
     - 従ってオブジェクト名を変更してはいけない
   - ![](https://user-images.githubusercontent.com/4126881/68544210-1fe98780-0404-11ea-9707-d194d7702bbe.png)
6. Console を見ながら以下の操作をする
   1. Registration ボタンを押してユーザー登録 (Register) をする
   2. 左ペインの Login ボタンを押してログイン (Login) する
   3. User Information ボタンを押してメールアドレス（実在のもの）とカスタムデータを更新（Update）する
   4. Logout ボタンを押してログアウトする
   5. 左ペインの Login ボタンを押してログイン (Login) する
   6. Reset Password ボタンを押してパスワードをリセットするためのリンクを送る（Send Email）
   7. メールを受信してパスワードをリセットする
7. 一通り操作したら、NCMB のアプリの設定から「会員管理」にナビゲートする
   - 登録した会員情報が見られることを確認する

# 仕組み・用語について

1. ユーザー管理の仕組みはすべて [UserManager.cs](https://github.com/dsuz/network-game-dev-2nd-half-2019/blob/master/Assets/UserManagement/UserManager.cs) に実装されており、各ボタンを押すとそれぞれに対応したメソッドを呼び出している
2. この機能は [会員管理 - 基本的な使い方](https://mbaas.nifcloud.com/doc/current/user/basic_usage_unity.html) の内容を実装している
3. 各クラス・メソッド等の細かい仕様は [SDK リファレンス](https://mbaas.nifcloud.com/assets/sdk_doc/unity/Help/index.html) に載っている

# 課題１

現在のユーザー管理のシーンに「退会処理（ユーザー情報を削除する）機能」を追加せよ。

ヒント: [NCMBUser.DeleteAsync()](https://mbaas.nifcloud.com/assets/sdk_doc/unity/Help/classNCMB_1_1NCMBUser.html#ac2ea1c993d78e751831176897ef89369) を使う

# 課題２

現在のシーンでは、「ユーザー名・パスワードでの認証」を行っている。これを NCMB でいう「メールアドレス認証」を使って認証するように修正せよ。

NCMB の「メールアドレス認証」とは、以下の流れでユーザー登録を行う仕組みのことである。

1. メールアドレスを入力してユーザーを登録する
2. メールアドレスに会員登録のための URL が送信される
3. URL にアクセスして会員登録を完了する
4. メールアドレス + パスワードの組み合わせでログインする

ヒント: まず [メールアドレス認証](https://mbaas.nifcloud.com/doc/current/user/authorize_email_unity.html) のページを見て、NCMB のダッシュボードからアプリの「メールアドレス認証」を有効にすること。実装方法についてはその後に説明がある。

# 課題 3

facebook 認証を実装せよ。

## ガイド

1. facebook App ID は私に聞いてください
   -  https://developers.facebook.com/ に登録していて facebook App を既に作れる場合は自分の App ID を使いましょう
2. [Facebook連携](https://mbaas.nifcloud.com/doc/current/sns/facebook_unity.html) を参考に NCMB ダッシュボードから NCMB アプリの facebook 連携を有効にする
3. [Facebook SDK for Unity Downloads](https://developers.facebook.com/docs/unity/downloads) から SDK をダウンロードし、プロジェクトにインポートする
4. メニューの Facebook > Edit Settings から Facebook App Id を設定する
5. [7th_week_exercise.unitypackage](https://github.com/dsuz/network-game-dev-2nd-half-2019/raw/master/UnityPackages/7th_week_exercise.unitypackage) をプロジェクトにインポートする
6. Assets/UserManagement/Facebook シーンを開き、NCMBSettings オブジェクトに Application Key, Client Key を設定する
7. Scenes In Build の 0 版に Facebook シーンを追加し、**WebGL アプリケーションとして**ビルドする（Unity Editor, Windows Application からは facebook 認証はできない）
8. ビルドしたら、javascript コンソールを見ながら（Chrome の場合は Developer Console (F12) の Console に出力されている）Login with facebook ボタンをクリックする
9. ログインできたら、NCMB ダッシュボードからユーザー情報を確認する
   - ユーザーが追加され、facebook のメールアドレスがユーザー情報に追加されていれば期待通りに動作している

## 参考

- [Facebook連携 - NCMB ドキュメント](https://mbaas.nifcloud.com/doc/current/sns/facebook_unity.html)
- [Getting Started with the Facebook Unity SDK](https://developers.facebook.com/docs/unity/gettingstarted)
- [Facebook SDK for Unity - Examples](https://developers.facebook.com/docs/unity/examples)
- [Facebook SDK for Unity Reference](https://developers.facebook.com/docs/unity/reference/current)

