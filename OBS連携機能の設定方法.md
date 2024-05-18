# OBS連携機能とは？
OBS websocket経由でOBSと通信し、  
プレー画面を画像データとして取得したり、oraja_helper側からOBSを制御したりすることができます。
**OBSの自動制御をしたい方のみ**設定してください。(プレーログ表示だけなら不要です)

# 現在の機能
- 選曲画面、プレー画面、リザルト画面の判定条件を登録する機能
- 各画面及びoraja_helperの起動時・終了時にOBSを自動制御する機能
  - 指定したシーンに切り替え
  - 指定したソースを表示する
  - 指定したソースを非表示にする

# 設定方法
## 1. OBS(28以降)でwebsocketが使えるように設定する。
OBSwebsocketについては、  
インストールされていない場合は[ここ](https://github.com/obsproject/obs-websocket/releases)から最新のalphaってついてないバージョンの(～Windows-Installer.exe)をDLしてインストールしてください。  
```OBSのメニューバー内ツール→WebSocketサーバ設定```で以下のように設定してあればOK。  
ここで設定したポート番号とパスワードをoraja_helperに入力します。  
![image](https://github.com/dj-kata/sdvx_helper/assets/61326119/7b4fd58e-9e0c-4ffc-a875-3ec427312012)

## 2. ```メニューバー内File->settings```を開く
## 3. OBS設定の入力欄に1と同じポート番号、パスワードを入力する
![image](https://github.com/dj-kata/oraja_helper/assets/61326119/c1c4e36a-23b7-487d-b264-52ad0cc15512)
