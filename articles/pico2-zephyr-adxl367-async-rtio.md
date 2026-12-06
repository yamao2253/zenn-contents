---
title: "物理デバイス（センサ）を使うなら、キミにきめた！ Zephyr RTOSを選んだ理由"
emoji: "🎛️"
type: "tech"
topics: ["zephyr", "rtos", "raspberrypi", "devicedriver", "embedded"]
published: false
---

:::message
この記事は執筆中です。実機で確認できた事項と、原因を切り分けている途中の事項を区別して記載しています。
:::

## 1. はじめに ― なぜZephyrなのか

センサからデータを取得するプログラムを書くのは、それほど難しくありません。SPIやI2Cでレジスタを読み出せば、まずは値が得られます。

しかし、「決められた周期で取得する」「ほかの処理と共存させる」「取得したデータを取り逃さない」となると、話は変わります。割込み、FIFO、バッファ管理、タスク間の受け渡しなど、考えることが増えていきます。

今回は、物理センサの非同期取得をOSの共通インタフェースとして扱える **Zephyr RTOS** を選びました。とくに注目したのは、非同期Sensor APIとRTIOです。

単に動かすだけではなく、実機で何が起こるかを調べてみます。ところが、実際にはドライバの不具合に遭遇し、動いた後にも「サンプルを取り逃していないのか？」という疑問が残りました。

その過程も含めて記録します。

## 2. Pico 2とADXL367による実験環境

| 項目 | 使用したもの |
| --- | --- |
| マイコンボード | Raspberry Pi Pico 2（RP2350／Cortex-M33） |
| OS | Zephyr RTOS v4.5.0 |
| 加速度センサ | ADXL367（3軸加速度センサ） |
| センサとの通信 | SPI |
| データ取得 | FIFO＋割込み＋非同期Sensor API／RTIO |
| 開発環境 | Windows 11、PowerShell 7、west |
| デバッグ | SWD、Debug Probe、OpenOCD、GDB |
| ログ出力 | UART0（GP0/GP1）→ Debug Probe → Tera Term |

ADXL367を選んだ理由は、FIFO、割込み、ODR（Output Data Rate：出力データレート）の変更に対応していることです。今回のような「連続してデータを取得する」実験に向いています。

<!-- TODO: 実機配線写真と回路図を追加する。実際の写真を登録したら以下の形式を使用。
<img src="/images/pico2-zephyr-adxl367-async-rtio/sensor-wiring.png"
     alt="Pico 2とADXL367の接続"
     width="700">
-->

<!-- TODO: app.overlay、prj.conf、配線、ビルド・書込み手順を検証済みソースと突き合わせて記載する。 -->

## 3. 非同期Sensor APIとRTIOの仕組み

最初に整理しておきたいのは、「非同期APIを使う」ことと「SPI転送そのものがハードウェアで非同期実行される」ことは、同じではないという点です。

今回注目した役割分担は次のとおりです。

- **アプリケーション**：取得条件を指定し、完了したデータを受け取る。
- **Sensor API**：センサの種類に依存しにくい共通の読み出しインタフェースを提供する。
- **ADXL367ドライバ**：FIFO、割込み、センサ固有のレジスタ操作やデータ変換を担当する。
- **RTIO**：I/O要求と完了通知、バッファの受け渡しを扱う。

FIFOや割込みはZephyr独自の機能ではありません。私がZephyrに興味を持ったのは、こうした機能をセンサごとのアプリケーション処理に閉じ込めず、OSの共通モデルから利用できる点です。

一方で、抽象化の層が増えると、問題が起きたときにどこを調べるべきかも重要になります。そのことを、次の実験で思い知りました。

<!-- TODO: アプリ→Sensor API→ADXL367ドライバ→RTIO→SPI／FIFOの処理経路を図示する。 -->

## 4. 動かない！ ADXL367ドライバのバグを追う

同期読み出しによる動作確認から、非同期Sensor APIを使ったFIFOストリーミングに進みました。しかし、最初から期待どおりに動いたわけではありません。

GDBで実機を追跡すると、FIFO読み出し完了時に呼ばれるコールバックで、引数として受け取るポインタの対応がおかしいことが分かりました。

調査対象はZephyr v4.5.0の [`drivers/sensor/adi/adxl367/adxl367_stream.c`](https://github.com/zephyrproject-rtos/zephyr/blob/v4.5.0/drivers/sensor/adi/adxl367/adxl367_stream.c) です。

問題があったのは、FIFO読み出し完了時のコールバックを登録する処理でした。

```c
/* Zephyr v4.5.0の元のコード（該当箇所） */
rtio_sqe_prep_callback(
    complete_op,
    adxl367_fifo_read_cb,
    current_sqe,
    (void *)dev);
```

一方、コールバック関数は、`arg`をデバイスポインタとして、`sqe->userdata`をI/O要求のポインタとして扱います。

```c
/* 同ファイルのコールバック関数（関連部分） */
static void adxl367_fifo_read_cb(struct rtio *rtio_ctx,
                                const struct rtio_sqe *sqe,
                                int result, void *arg)
{
    ARG_UNUSED(result);

    const struct device *dev = (const struct device *)arg;
    const struct adxl367_dev_config *cfg =
        (const struct adxl367_dev_config *)dev->config;
    struct rtio_iodev_sqe *iodev_sqe = sqe->userdata;

    adxl367_sqe_done(cfg, iodev_sqe, 0);
}
```

呼び出し側と受け取り側で、`dev`と`current_sqe`の渡し先が逆になっていました。GDBでポインタの状態を確認し、ここが原因と判断しました。

<!-- TODO: 実際の障害時ログ／GDBの停止位置／ポインタ表示の記録を追加する。未確認のレジスタ値やスタックトレースは作らない。 -->

## 5. 1行の修正で動き出したFIFOストリーミング

修正は引数の順序を入れ替える1行です。

```diff
- rtio_sqe_prep_callback(complete_op, adxl367_fifo_read_cb, current_sqe, (void *)dev);
+ rtio_sqe_prep_callback(complete_op, adxl367_fifo_read_cb, (void *)dev, current_sqe);
```

これにより、コールバックの`arg`には`dev`が、`sqe->userdata`には`current_sqe`が渡されるようになります。

この修正後、ADXL367からのFIFOデータを、Zephyrの非同期Sensor API／RTIO経由で連続取得できました。12.5 Hzで低速動作を確認した後、400 Hzでも動作を確認しています。

たった1行とはいえ、発見までには、アプリケーションからSensor API、ドライバ、RTIOのコールバックへと処理を追う必要がありました。共通APIで扱える便利さと、実装の中身を理解する必要性の両方を感じた場面です。

ここで述べた不具合は、**調査対象のZephyr v4.5.0で確認したもの**です。後続のバージョンに同じ問題があるとは断定しません。

<!-- TODO: ローカルパッチの保存場所と、実験コードの公開URLを追記する。 -->

## 6. 400 Hzで10秒間、加速度データを取得してみる

次は、取得処理が動くことだけでなく、どれくらいのデータを受け取れたかを調べます。

400 Hz、10秒間の測定では、次の結果が得られました。

```text
*** Booting Zephyr OS build v4.5.0 ***
ADXL367 ready
CAPTURE_BEGIN,duration_ms=10000,odr_hz=400,max_samples=4400
CAPTURE_END,samples=3940,batches=31,fifo_overrun=0,cqe_errors=0,shift=5,first_ns=141669053,last_ns=10139927033
```

| 項目 | 結果 |
| --- | ---: |
| 設定ODR | 400 Hz |
| 取得時間 | 10秒 |
| 取得サンプル数 | 3,940 |
| FIFOバッチ数 | 31 |
| ログ上のFIFOオーバラン報告 | 0 |
| アプリケーション側のCQEエラー | 0 |

CSVには`index`、`elapsed_ns`、XYZ各軸のQ31値を保存しました。3,940行のインデックスは0から3,939まで連続し、ログの途中欠落やCSVの書式異常は見つかりませんでした。

ただし、インデックスが連続していることは、**アプリケーションが保存したデータの整合性**を示すだけです。センサが生成した全サンプルが失われずに届いたという証明にはなりません。

<!-- TODO: 10秒間のXYZ波形をグラフ化し、図を挿入する。 -->

## 7. 本当に全サンプルを取得できたのか？

400 Hzで10秒なら、単純計算では4,000サンプルです。しかし実際には3,940サンプル。差は60サンプルでした。

そこで、CSVのタイムスタンプを調べました。

- FIFOバッチ内のサンプル間隔は、公称400 Hzに対応する**2.5 ms**。
- バッチ境界では、約**7.5 ms**の間隔が現れる。
- この現象は30か所のバッチ境界すべてで発生した。
- 1バッチは主に129サンプルで、31バッチ目は70サンプルだった。

境界の間隔は平均7.525 ms。通常の2.5 msより、平均約5.025 ms長くなっています。

興味深いことに、境界での余分な時間を、センサ内部クロックの誤差として説明すると、実効ODRは約**393.86 Hz**になります。約394 Hzで10秒取得したと考えると、実測の3,940サンプルとよく一致します。

しかし、別の説明も可能です。400 Hzで2サンプルを取り逃すと5 ms分の差になります。それが30か所の境界で起きたとすると、ちょうど60サンプルです。

つまり、現段階では次の両方が候補です。

1. **実際のODRが公称400 Hzより低い**ため、バッチ内の公称周期とバッチ間の実時刻がずれる。
2. **バッチ境界でサンプルが欠落している**ため、実際の時間差が生じている。

さらに、Zephyr v4.5.0の[`adxl367_stream.c`](https://github.com/zephyrproject-rtos/zephyr/blob/v4.5.0/drivers/sensor/adi/adxl367/adxl367_stream.c)では割込み処理時に時刻を取得し、[`adxl367_decoder.c`](https://github.com/zephyrproject-rtos/zephyr/blob/v4.5.0/drivers/sensor/adi/adxl367/adxl367_decoder.c)ではFIFO内の各サンプルの時刻を公称ODRから逆算しています。タイムスタンプの算出方法も検討する必要があります。

`fifo_overrun=0`や`cqe_errors=0`だけで「欠落ゼロ」と断定できないのも重要な点です。FIFOモードやステータスビットの仕様と照らして判断する必要があります。

ここは、まだ結論を出さずにおきます。次はODRを200 Hzに変えて比較し、可能であればロジアナで割込み信号やData Readyの周期を独立して測定する予定です。

<!-- TODO: バッチ境界の拡大グラフを追加する。 -->

## 8. Zephyrを選んで分かったこと、残った課題

今回の実験で、Zephyrの非同期Sensor APIとRTIOを使って、実際の加速度センサのFIFOデータを連続取得できました。

一方、ドライバの不具合を追跡するには、共通APIの下にある処理経路を読む必要がありました。また、データが取れたからといって、すべてのサンプルを取り逃していないとは限りません。取得数、タイムスタンプ、センサの仕様を突き合わせるところまでが、連続取得の評価だと感じています。

Zephyrを選んだ理由は「FIFOや割込みが使えるから」ではありません。それらは別の環境でも使えます。アプリケーションからセンサを扱うための共通API、I/O要求と完了を管理するRTIO、個別のセンサ処理を担うドライバという役割分担を、実装と実測の両方から確かめられることに魅力を感じています。

今回の残課題は、バッチ境界の時間差が実ODRの違いによるものか、データ欠落によるものかを切り分けることです。さらに、同期ポーリング方式や割込み同期方式との比較も行い、非同期Sensor API／RTIOを選ぶ価値を実測で評価したいと考えています。

ひとまず、実機で動かし、ドライバを直し、出てきた数字を疑うところまで。これが今回のZephyrとの付き合い始めです。

## 参考資料

- [Zephyr RTOS v4.5.0 ADXL367ストリーミングドライバ](https://github.com/zephyrproject-rtos/zephyr/blob/v4.5.0/drivers/sensor/adi/adxl367/adxl367_stream.c)
- [Zephyr RTOS v4.5.0 ADXL367デコーダ](https://github.com/zephyrproject-rtos/zephyr/blob/v4.5.0/drivers/sensor/adi/adxl367/adxl367_decoder.c)
- [Zennfes Autumn 2026「物理デバイスを使った開発」](https://zenn.dev/contests/zennfes-autumn-2026-device)

<!-- TODO: ADXL367の公式データシートURL、実験コードのGitHub URL、確定した実験条件を追記する。 -->
