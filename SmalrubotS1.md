> **This wiki has moved.** The documentation is now in [docs/ of smalruby3-editor](https://github.com/smalruby/smalruby3-editor/tree/develop/docs). For Mesh v2, see [docs/extension-mesh-v2](https://github.com/smalruby/smalruby3-editor/tree/develop/docs/extension-mesh-v2).
>
> **この wiki は移りました。** 説明は [smalruby3-editor の docs/](https://github.com/smalruby/smalruby3-editor/tree/develop/docs) にあります。メッシュ v2 は [docs/extension-mesh-v2](https://github.com/smalruby/smalruby3-editor/tree/develop/docs/extension-mesh-v2) をご覧ください。

# スモウルボットS1拡張機能

この拡張機能は[株式会社アーテックのStuduino](https://www.artec-kk.co.jp/studuino/ja/)をスモウルビーから使えるようにしたもので、LED、各種センサー、モーター、サーボモーターを使ったプログラムを作成できます。

## 準備

Studuinoをスモウルビーから使うにはいくつか準備が必要です。

### Studuinoにプログラムを書き込む

Windows / Mac をお使いの方は、[Arduino環境設定手順書](https://www.artec-kk.co.jp/studuino/docs/jp/Arduino_environment_setup.pdf) に従って、Arduino IDEをインストールします。そして、[Studuino用スモウルビーのプログラムの最新版](https://github.com/smalruby/smalrubot/releases)をダウンロードして、Arduino IDEで開き、Studuinoに書き込みます。

Chromebookをお使いの方は、以下の手順でOKです。

 - LINUX (ベータ版)を有効化
 - [Studuino用スモウルビーのプログラムの最新版](https://github.com/smalruby/smalrubot/releases)をダウンロードして、 それに含まれる upload.sh と sr_studu.ino.hex を LINUX ファイルにコピー
 - ChromebookにStuduinoを接続
     - 表示されたメッセージの下部の「LINUXに接続」を選択
 - LINUXを起動
 - `sh upload.sh` を実行

### スモウルボットの組み立て

[スモウルビー アーテックロボ 1.0をレンタルしてロボットアーム付きライントレーサーを組み立てる。の巻 【スモウルビー解説】](https://youtu.be/y5iVRWRg0YY)の動画を参考にして、Studuino、アーテックブロック、LED、各種センサー、モーター、サーボモーターを組み合わせてスモウルボットS1を組み立てます。

もし学校の授業で使う場合は、生徒に作ってもらうといいでしょう。また、グループで制作する場合はアーム部分とそれ以外の担当を分けて作るといいでしょう。

## 機能

![スモウルボットS1のブロック](assets/smalrubot_s1_blocks.png)

上から順に説明します。

### |[進める,バックさせる,左に曲げる,右に曲げる,止める▼]|

モーターの制御です。|止める| ブロックを実行するまで **動き続けます** 。

### |(0.5)秒 [進める,バックさせる,左に曲げる,右に曲げる,止める▼]|

モーターの制御です。指定した秒数だけモーターを動かして止めます。

### |( 1 )秒でアームを( 90 )度に曲げる|

サーボモーターの制御です。指定した秒数でアームを指定した角度にします。真後ろ(0度)から真正面(180度)まで指定できます。真上は90度です。

### ([左,右,タッチ,光,音▼]のセンサー)

各種センサーから値を取り出します。

「左」「右」はライントレーサーのためのセンサーです。黒い線の上だと100以下になります。光の加減によって値が変わるため、実際に黒い線の上においてどのような値になるか確認してから使ってください。

「タッチ」は障害物にあたった場合は0、そうでない場合は1になります。

「光」はStuduinoの **A6ポート** に光センサーを接続すれば使えます。明るいと大きな値(1000近く)になり、暗いと小さな値(100以下)になります。

「音」はStuduinoの **A7ポート** に音センサーを接続すれば使えます。大きな音にしか反応しません。音がなければ0、大声や拍手で200〜400くらいの値になります。

### |[左,右▼]のLEDをオンにする|、|[左,右▼]のLEDをオフにする|

LEDの制御です。左(青)、右(赤)のLEDを点灯させたり、消灯させたりできます。
LEDの色は自由です。左をStuduinoの **A0ポート**、右をStuduinoの **A1ポート** に接続すれば緑でも白でもかまいません。

## プログラム例

### リモートコントローラー

![リモートコントローラー](assets/smalrubot_s1_ex_control.png)

キーボードの上下左右のカーソルキーでスモウルボットを動かすことができます。

### ライントレーサー

![ライントレーサー](assets/smalrubot_s1_ex_line_tracer.png)

黒い線の上だと左右のセンサーが300より小さい値になることを利用して `<([左,右▼]センサー) < 300>` で黒い線の上かどうかをチェックしています。

 - 左と右のセンサーのどちらかが黒い線の上になるまで前に進む。
 - 左と右のセンサーの両方が黒い線の上にあればバックして、左に曲がる。
     - トレースするラインによって、バックしたあとどうするのかを工夫しないといけません。ここでは左に曲がっていますが、コースによっては右に曲がる必要があるでしょう。
 - 左のセンサーだけが黒い線の上にあれば左に曲がる。
 - 右のセンサーだけが黒い線の上にあれば右に曲がる。
