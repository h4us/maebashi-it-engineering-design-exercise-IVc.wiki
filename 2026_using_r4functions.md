# Arduino UNO R4 （& UNO R4 WiFi） の独自機能を使ってみる

Arduino UNO R4 （& UNO R4 WiFi） の MCU 組み込み機能やボード上に搭載されているハードウェアの機能を使用してみます。


## ボード上のLEDマトリクスを使用する （UNO R4 WiFi のみ）

1. Arduino IDE の _*ファイル → スケッチ例 → Arduino UNO R4 WiFi のスケッチ例*_ から _*LED_Matrix →  LivePreview*_ を開いて、ボードにアップロード
2. ウェブブラウザで https://ledmatrix-editor.arduino.cc/ にアクセス
   - **Google Chrome 推奨**
3. 画面上部のボードのアイコンをクリックしてブラウザのアプリケーションとボードを接続する
   ![fig](./2026_using_r4functions/fig0.png)
   ![fig](./2026_using_r4functions/fig1.png)
   ![fig](./2026_using_r4functions/fig2.png)
   ![fig](./2026_using_r4functions/fig3.png)
     - 接続されている Arduino UNO R4 WiFi のポートを指定すること
1. グリッドに何か描いてみて、ボード上のLEDマトリクスに反映されているか確認

その他のAPI等については、本家のチュートリアルを参考に

https://docs.arduino.cc/tutorials/uno-r4-wifi/led-matrix/


## WiFi 経由で Arduino をコントロールしてみる（UNO R4 WiFi のみ）

1. [サンプルスケッチ](https://github.com/h4us/maebashi-it-engineering-design-exercise-IVc/blob/main/20261013/2026_sample_wifi-ap-server/2026_sample_wifi-ap-server.ino)を開く
2. スケッチの 26 - 29 行目にある ```SECRET_SSID``` の内容を人と被らないユニークなもの（自分の学籍番号を使ったIDにする、など）に変更する。必要なら ```SECRET_PASS``` も変更する
    ```c
    // 例
    #define SECRET_SSID 2111001_inafuku
    #define SECRET_PASS pswd0123
    ``` 
3. ボードにアップロード
4. シリアルモニタを開き、表示されるIPアドレスを確認する
    ```bash
    # 例
    SSID: inafuku_arduino_ssid
    IP Address: 192.48.56.2
    To see this page in action, open a browser to http://192.48.56.2
    ```
5. 自分のスマートフォンのネットワーク設定で、先ほど指定した ```SECRET_SSID``` を探し、同様に指定したパスワード（ ```SECRET_PASS``` ）を使ってアクセスポイントに接続する。
6. 先ほどシリアルモニタで確認したIPアドレスをウェブブラウザから開く 

本家のチュートリアル

https://docs.arduino.cc/tutorials/uno-r4-wifi/wifi-examples/


## 静電容量タッチセンサーを使用する （UNO R4 / UNO R4 WiFi）

1. ライブラリマネージャーで、 [**Arduino_CapacitiveTouch**](https://github.com/arduino-libraries/Arduino_CapacitiveTouch) を検索・インストール
2. [サンプルスケッチ](https://github.com/h4us/maebashi-it-engineering-design-exercise-IVc/blob/main/20261013/2026_sample_captouch/2026_sample_captouch.ino)を開いてボードにアップロード
3. 2番ピン（D2）にジャンパーを接続し、導体になるものとジャンパーピンを組み合わせてタッチ部分をつくる
4. 導体を変えてみたり、使用するピンを複数にして閾値を別々に指定したりしてみる
   - サンプルコードでは3番ピン（D3）も併せて使えるようにコメントアウトしてあります。
   - 静電容量タッチセンサーとして使用可能なピン一覧はチュートリアル内に記載があります。

本家のチュートリアル

https://docs.arduino.cc/tutorials/uno-r4-wifi/touch/
