# センサー類の紹介 / Arduino をPC上のアプリケーションと連携させる


## Arduino ボードとの通信の基礎

Arduino IDE のシリアルモニタやシリアルプロッタはデバッグ用途や、センサーからの値をとりあえず表示させたい時などに活用できます

### シリアルプロッタ

`Serial.print()` `Serial.println()` で送った数値として認識可能な値をリアルタイムに更新するグラフとして表示できます

- 特定の値の時間遷移をモニターするのに便利
- 値を既定のフォーマットに従って送ると、ラベル付きの複数のグラフとしてプロットできる
  ```cpp
  // 基本は「ラベル1:値1,ラベル2:値2,ラベル3...」というフォーマット
  Serial.print("Label 1");
  Serial.print(":");
  Serial.print(val1);
  Serial.print(",");
  Serial.print("Label 2");
  Serial.print(":");
  // 最後のデータは println() を使用して改行処理を行う 
  Serial.println(val2);
  ```
---


## センサーやアクチュエーターの紹介 - 1

### 可変抵抗器

一般的に「ボリューム」「スライドボリューム」などの名称で製造・販売されている、つまみやスライドの操作で抵抗値を一定範囲変化させることができるタイプの抵抗器です

- 例: https://akizukidenshi.com/catalog/c/cvolume/
- Arduino の `analogRead()` をとりあえず試すときに便利
- 電圧が変化するタイプの他のセンサーの感度調整などにも使える
- 物理的な機構と組み合わせることで、回転角度検出や移動距離検出にも使用されることがある
  - 例: サーボモーター

### センサー：圧力・力

特殊な素子を使用した、曲げる動きや押す力に反応させるセンサーです

- 感圧センサー
  - https://akizukidenshi.com/catalog/g/g116409/
- 曲げセンサー
  - https://akizukidenshi.com/catalog/g/g116411/
- どちらも抵抗値が変化する（曲げたり押したりすると抵抗値が減少）

### アクチュエーター：様々なモーターとモータードライバー

#### 単純に回転運動するもの：DCモーター / ACモーター（シンクロナスモーター）

- ACモーター（シンクロナスモーター）
  - https://www.monotaro.com/g/05252540/
  - 交流電源の周波数にあわせて回転するため、多くの場合速度が一定で正確、基本的に回転方向が単一方向
  - 速度制御や回転方向の制御には特殊な回路を必要とするため
- DCモーター
  - 電圧によって速度を調整することができる
  - 電流の向きによって回転方向を調整することができる

#### 特殊な構造によって複雑な運動・制御を実現するもの：サーボモーター / ポンプ

- サーボモーター
  - 一般的なDCモーター、回転角度を検出するセンサー（ポテンショメーターなど）、制御回路をひとつにまとめたもの
- より複雑な制御を行えるデジタルサーボモーター（= シリアル通信で直接制御可能なサーボモーター）などもあります
  - 例: https://www.switch-science.com/products/7489?srsltid=AYCX9vJCe3FIz88s0yjN48Czdh08--aYzr8mmJXUqHm_4XsLq67PH__3

#### モータードライバーを使う

モータドライバICやボードと外部電源を使うと、Arduino 単体では動かせない、強力なモーターを動かすことができます


### センサーからどう情報を読み取るか・やアクチュエーターをどう制御するか

ここまで紹介したセンサーやアクチュエーターは、基本的にはGPIO（デジタル / アナログイン・アウト、PWM制御等。`digitalWrite()`, `analogRead()`、`analogWrite()`）を操作して機器をコントロールするものです

対して、GPIOの直接的な操作ではなく、決められたプロトコルに従って通信し、コントロールするものもあります

#### シリアル通信（Arduino ボード <> センサー・アクチュエーター）

- UART
  - 非同期。 基本的に同期信号を必要とせず、通信速度を機器間で決めて通信を行う
  - 電源以外に送信用・受信用の信号線をそれぞれ必要とする
  - 基本的に１対１での通信
  - 例: USB
- SPI
  - 同期。同期信号を送るための配線を必要とし、この信号を基準としてデータを送受信する
  - 基本的に１対１での通信
  - マスター / スレーブ方式
- I2C
  - 同期
  - 電源用の配線以外に２本の信号線しか必要としない
  - マルチマスター・マルチスレーブの構成を取れる
  - バスとアドレスという概念をうまく使うことで、同じ配線を複数の機器で共用できる


---


## Arduino ボードを Arduino IDE 以外のPC上のソフトウェアと連携させる

- [plugdata導入](./講義内で扱うソフトウェア#plugdata)
- [TouchDesigner導入](./講義内で扱うソフトウェア#touchdesigner)

### シリアル通信（UART）を用いた有線接続での連携（Arduino ボード <> PC）

#### 単純なデータ送信

`Serial.print()` / `Serial.println()` / `Serial.write()` ..他

- 送信時と受信時ののデータ型に留意する必要あり
  -  `string`：文字列 、 `int`：整数、`float`：浮動小数点 などなど
  - 送信：単純な文字列で送る・数値として送る・バイナリとして送る
  - 受信：データ長（何バイトがをひとかたまりとして認識する、etc）、受信したデータをどう解釈するか

#### 単純なデータ受信

`Serial.abailable()` `Serial.read()` ..他

#### 構造化されたデータ

- Firmata
  - 標準の Arduino コア に含まれる Firmata は UNO R4 系のボードだと使用できない
  - [後継として開発されているライブラリ](https://github.com/firmata/ConfigurableFirmata)を使う
- その他
  - 

### OS が提供するドライバーに応じた有線接続での連携

ボード自体にUSBの機能が組み込まれている Arduino ボードでは、一般的なUSBデバイス（マウスやキーボード、その他の入力インターフェースなど）のエミュレーターとして動かすことができます。 

USB HID (USB Human Interface Device、キーボードやマウスといった人が操作する一般的な入出力デバイス) として認識させるスケッチ例がIDEにあるので、それらを使用してみます
 
#### マウス

[オリジナルのexample](https://docs.arduino.cc/built-in-examples/usb/ButtonMouseControl/)

使用するボタンの数が多いので、これをもとにボタンを3個に減らしたバージョン

![fig1](20251125/fig1.png)

[サンプルスケッチ（3btn-mouse.ino）](https://github.com/h4us/maebashi-it-engineering-design-exercise-IVc/blob/main/20251125/3btn-mouse/3btn-mouse.ino)

#### キーボード

- https://docs.arduino.cc/built-in-examples/usb/KeyboardLogout/
- https://docs.arduino.cc/built-in-examples/usb/KeyboardMessage/
- https://docs.arduino.cc/built-in-examples/usb/KeyboardReprogram/
- https://docs.arduino.cc/built-in-examples/usb/KeyboardSerial/