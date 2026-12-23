# インタラクティブなインスタレーションやプロダクトで音を扱う <2>

## 音に反応する作品をつくる

### 機材の構成例

- PC（+ オーディオインターフェース）
  - 一般的なノートPCでは内蔵マイクによる1ch~2chの音声入力を利用できるほか、音声出力用の3.5mmミニジャックがヘッドセットを利用可能な4極仕様に対応している場合はこの端子を外部マイクの音声入力として利用できます。
  - デスクトップPCでは、内蔵マイクは端折られていることが多く、3.5mmミニジャックの入力専用端子か、ノートPCと同様に音声出力用の3.5mmミニジャックがヘッドセットを利用可能な4極仕様に対応している場合はこの端子を外部マイクの音声入力として利用できます。
  - 出力の場合と同様、2chより多い音声入力を利用したい場合は、オーディオインターフェースなどを使用して拡張する必要があります。
- Arduino 等のマイコンボード
- 音声ケーブル
- アンプ
- マイクロフォン

![fig](20261222/fig_in.svg)

---


### PC上で音の入力を処理する：周波数・音量ベースの解析を使う

リアルタイムに入力される音声信号に対して、既存のソフトウェアの応用やプログラミングを組み合わせて、映像表現や何かしらのインタラクションとして連動させる方法について検討してみます。

#### plugdata / Pure Data

[インストールや External の追加セットアップなど](講義内で扱うソフトウェア.md#plugdata--pure-data)

<details>
<summary>

**サンプル： オーディオ入力に合わせてサーボモーターを動かす**</summary>

- `comport` External をインストール・セットアップしておく必要があります。
- オーディオ入力はラップトップPC等のマイクを使用するか、オーディオインターフェース経由で外付けマイクを使用してください。その際、 _Settings_ →  _Audio_ → _Audio Input_ → _Input Device_ が該当の設定になっていて、必要な各チャンネルがアクティブになっているかを確認してください。
- Windows で対応しているオーディオインターフェースを使用する際は _Device Type_ を `ASIO` を設定するとより細かい設定で多くのチャンネル数を扱えるようになる場合があります。
  - それ以外のケースではデフォルトの設定か、`WASAPI` のいずれかを使用してください。

![fig](20261222/ServoVU.jpg)

[サンプルファイル](https://github.com/h4us/maebashi-it-engineering-design-exercise-IVc/releases/download/2026-samples/20261222_servo-vu.zip)

＊Arduino のスケッチは解凍したサンプルファイルの中にあります。
</details>

#### TouchDesigner

[インストールや追加セットアップなど](講義内で扱うソフトウェア.md#touchdesigner)

<details>
<summary>

**サンプル： オーディオ入力に合わせて描画にエフェクトをかける**</summary>

- オーディオ入力はラップトップPC等のマイクを使用するか、オーディオインターフェース経由で外付けマイクを使用してください。その際、 _Audio Device In CHOP_ の  _Driver_、_Device_、_Input Select_ が適当な設定になっているか確認してください。
- Windows で対応しているオーディオインターフェースを使用する際は _Driver_ を `ASIO` を設定するとより細かい設定で多くのチャンネル数を扱えるようになる場合があります。
  - それ以外のケースではデフォルトの設定か、`Default (DirectSound/CoreAudio)` を使用してください。

[サンプルファイル](https://raw.githubusercontent.com/h4us/maebashi-it-engineering-design-exercise-IVc/refs/heads/main/20261222/reactive-sound-td/reactive-sound-td_main.toe)
</details>


---


### PC上で音の入力を処理する：AI / MLを応用した解析を使う

現在では映像解析と同様に、AI（LLM）や機械学習（ML / Machine Learning）を音響解析の際に使うことが増えています。

正確には、前セクションで扱ったような周波数・音量ベースの解析を行って得られた解析データを特徴量として学習させたり、大規模言語モデルに渡して言語認識などのタスクを行わせたりするようなかたちです。

[FluCoMa (Fluid Corpus Manipulation) プロジェクト](https://www.flucoma.org/)というオープンソースライブラリを用いて、比較的古典的な機械学習の方法を組み込んだ音響解析のプログラムを作ってみます。

<details>
<summary>

**サンプル： plugdata + FluCoMa ライブラリを使った音節解析プログラム**</summary>

- オーディオ入力はラップトップPC等のマイクを使用するか、オーディオインターフェース経由で外付けマイクを使用してください。その際、 _Settings_ →  _Audio_ → _Audio Input_ → _Input Device_ が該当の設定になっていて、必要な各チャンネルがアクティブになっているかを確認してください。
- Windows で対応しているオーディオインターフェースを使用する際は _Device Type_ を `ASIO` を設定するとより細かい設定で多くのチャンネル数を扱えるようになる場合があります。
  - それ以外のケースではデフォルトの設定か、`WASAPI` のいずれかを使用してください。
- その他セットアップや使い方についてはサンプルファイル同梱のREADMEを参照してください。

[サンプルファイル](https://github.com/h4us/maebashi-it-engineering-design-exercise-IVc/releases/download/2026-samples/20261222_flucoma-syllable-app.zip)
</details>


---


### Arduino 等のマイコンボード上で音の入力を処理する

[Arduino 等のマイコンボードから音を出力する](2026_using_sound_systems#arduino-等のマイコンボードから音を出力する)と同様の理由で、いわゆる「音声信号」を Arduino 等のマイコンボードで処理するのは基本的に難しいタスクになります。

ただし、音声信号を Arduino 環境の `analogRead()` 等で読み出せる一種のアナログ入力値として考えられる場合には、他のアナログ入力で扱えるセンサーと同様に扱うことは可能です。

使用するマイクやモジュールの種類とマイコンボードの電圧仕様の相性、`analogRead()` の解像度の設定やサンプリングレートなどに注意が必要な場合があります。

小型で低コストのマイクの場合は、下記のようなDCバイアス（オフセット。マイクから得られる振幅を基準電圧の1/2を中心に収まるようにできる）がかけられるモジュールを使用するのが便利です。

- https://akizukidenshi.com/catalog/g/g116573/
- https://akizukidenshi.com/catalog/g/g105757/