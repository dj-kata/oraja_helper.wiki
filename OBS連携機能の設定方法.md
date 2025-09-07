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

つまり、
- プレー画面でのみ手元カメラをオンにする
- 選曲画面でプレーログを表示し、選曲画面が終了する際に消す

みたいなことが簡単にできます。

将来的には、リザルト画像の自動保存機能やプレーログビューを画像として保存する仕組みなどを追加するかもしれません。

# 設定方法
## 1. OBS(28以降)でwebsocketが使えるように設定する。
OBSwebsocketについては、  
インストールされていない場合は[ここ](https://github.com/obsproject/obs-websocket/releases)から最新のalphaってついてないバージョンの(～Windows-Installer.exe)をDLしてインストールしてください。  
```OBSのメニューバー内ツール→WebSocketサーバ設定```で以下のように設定してあればOK。  
ここで設定したポート番号とパスワードをoraja_helperに入力します。  
![image](https://github.com/dj-kata/sdvx_helper/assets/61326119/7b4fd58e-9e0c-4ffc-a875-3ec427312012)

## 2. ```メニューバー内File->settings```を開く
## 3. OBS websocketの設定を行う
```OBS連携機能を利用する```にチェックする。  
赤枠の部分に1と同じポート番号、パスワードを入力する。  
<img width="601" height="535" alt="image" src="https://github.com/user-attachments/assets/17376ddd-06c1-4066-858c-cd9d4b0f3147" />

```キャプチャ画像をファイルに保存する```設定については、
- オンの場合、out/capture.pngに取得したキャプチャ画像が逐次書き込まれる(デフォルト)
- オフの場合、オンメモリで処理される(何故かそこまで早くない & CPUによっては正しく動かない場合があります)
という感じなので、好みに合わせて変更してください。

正しく設定できていれば、メインウィンドウに戻った際に```OBS Websocket: 接続中```と表示されます。  
<img width="546" height="403" alt="image" src="https://github.com/user-attachments/assets/ad9fb9d4-4979-46a8-815b-f41273e49a44" />

## 4. ```メニューバー内File->OBS制御設定```を開く

## 5. ゲーム画面を指定する
```アクション:監視対象ソース指定```からゲーム画面を取り込むために使うソース名を指定してください。  
(beatorajaはゲームキャプチャではなく画面キャプチャにしないと取り込めない気がします)  
<img width="991" height="558" alt="image" src="https://github.com/user-attachments/assets/cc370aaf-e535-470b-8570-cf55aa88f0f5" />

以下のように追加されていればOKです。  
<img width="991" height="525" alt="image" src="https://github.com/user-attachments/assets/aba6f078-5900-4289-b3de-c0448c51a7d1" />

## 6. 各シーンの判定用画像を登録する
```判定条件を設定```ボタンをクリックすると以下のような設定ウィンドウが開きます。  
<img width="800" alt="image" src="https://github.com/user-attachments/assets/f07407a4-453a-4282-a73f-71e1612c16bf" />

各シーンの判定条件を以下のように設定してください。
- 選曲画面・プレー画面・リザルト画面のキャプチャ画像を用意しておく(beatorajaではF6キーで撮影できます)
- ```画像ファイルを選択```をクリックし、登録中の画面に応じたキャプチャ画像を選択する
- 画面上に表示される赤枠を見ながらトリミング範囲を設定する(マウスで選択できます)
- ```保存```をクリックする

トリミング範囲については、時間経過やプレー内容によって変化しない箇所のみとなるように選ぶとよいです。  
アニメーションのある背景を多く含んだりすると失敗しやすいです。 

判定しきい値は低いほど厳密に判定しますが、多少余裕を持たせて7～10ぐらいにするといいかと思います。  
大きくしすぎるとノイズの影響が増えるので注意。

以下は作者の環境での設定例です。
### 選曲画面の設定例
上部のスキンセレクトなどのボタンが並んだ部分を指定しています。  
<img width="1291" height="1026" alt="image" src="https://github.com/user-attachments/assets/f07407a4-453a-4282-a73f-71e1612c16bf" />

### プレー画面の設定例
画面下部のUI背景部分(時間経過で変化するものがない)を指定しています。  
<img width="1297" height="1028" alt="image" src="https://github.com/user-attachments/assets/275415ef-6f03-4ece-8c80-09af9ea0da10" />

### リザルト画面の設定例
判定文字の部分を指定しています。(スキン: Starseeker)
プレー内容によらず固定な部分を選びましょう。  
<img width="1295" height="1028" alt="image" src="https://github.com/user-attachments/assets/e5415520-e795-4041-a66c-0c55a9b845f5" />

## 7. OBS制御設定を行う
各画面で表示・非表示したいソースを登録することができます。  
<img width="778" height="215" alt="image" src="https://github.com/user-attachments/assets/002d24ab-5931-4b4c-a823-c1b397dede0a" />
