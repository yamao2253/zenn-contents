---
title: "Raspberry Pi Picoの実機デバッグで知っておきたいOpenOCDとGDBの動作"
emoji: "🔧"
type: "tech"
topics: ["raspberrypi", "pico", "openocd", "gdb", "embedded"]
published: false
---

# はじめに

CQ出版社『Interface』2023年7月号の特集「ラズパイPicoで1500行 ゼロから作るOS」を題材に、Try Kernelの学習を続けています。

3周目の学習では、OpenOCDとGDBを使用して、CPUのリセット直後の動作やBoot ROMのブート処理などを実機で確認しています。

その過程で、デバッガの表示が実際のCPUの状態と一致しなかったり、指定したアドレスにブレークポイントを設定できなかったりするなど、いくつかの疑問や問題に遭遇しました。

実機デバッグでは、CPUや周辺回路の仕様だけでなく、デバッグツール自体の動作を理解しておくことも重要です。

本記事では、Try Kernelの学習を通じて遭遇した事象を題材に、OpenOCDとGDBの動作、デバッグ時の注意点、問題への対処方法をまとめます。

OpenOCDとGDBの基本的な操作については、以下の記事を参照してください。

- [OpenOCDとGDBでRaspberry Pi Picoをデバッグする](https://zenn.dev/helowota/articles/pico-openocd-gdb-debug)
- [GDBでRaspberry Pi Picoの変数をウォッチする](https://zenn.dev/helowota/articles/pico-gdb-variable-watch)

<!-- TODO: 3周目の学習を進めながら、遭遇した事象や得られた知見を本記事に蓄積する。 -->

# 使用環境

| 項目 | 内容 |
|---|---|
| OS | Windows 11 |
| ターミナル | PowerShell |
| ターゲット | Raspberry Pi Pico W（RP2040） |
| デバッグプローブ | Raspberry Pi Pico W（Debug Probe） |
| デバッガ | GDB Multiarch |
| デバッグサーバ | OpenOCD |
| 対象プログラム | Try Kernel |

開発環境の構築方法については、以下の記事を参照してください。

- [「ラズパイPicoで1500行 ゼロから作るOS」を2026年に動かす](https://zenn.dev/helowota/articles/pico-trykernel-windows-env)

<!-- TODO: 検証に使用した各ツールのバージョンを記載する。 -->

# フラッシュメモリへの書き込み

## フラッシュメモリへの書き込み方法

Raspberry Pi Picoの外部フラッシュメモリにプログラムを書き込む方法について整理します。

<!--
TODO:
- BOOTSELモードによるUF2ファイルの書き込み
- OpenOCDによるELFファイルの書き込み
- GDBのloadコマンドによる書き込み
- 書き込み後のCPUの状態
- 書き込みとリセット、実行開始の関係
- 各方法の用途と使い分け
-->

## loadコマンドとリセットの違い

GDBの `load` はELFファイルの内容をターゲットに書き込むためのデバッグ操作です。

Try Kernelの学習では、CPUのリセット直後の状態を確認しようとした際に、`load` 実行後のPCがBoot ROMではなく、Try Kernelのリセットハンドラを指していました。

今回使用したELFでは、`load` の実行時に次の出力がありました。

```text
Start address 0x100007b4, load size 7614
```

このときPCは `0x100007b4 <Reset_Handler>` を指していました。

書籍P.49では、Boot ROM上の例外ベクタテーブルと外部フラッシュメモリ上のユーザ定義の例外ベクタテーブルは別物であると説明されています。

| リセットハンドラ | 今回確認したアドレス |
|---|---|
| Boot ROM側 | `0x000000ea` |
| Try Kernel側 | `0x100007b4` |

`load` 後のPCを見ても、CPUがリセット時に最初に実行する命令のアドレスは確認できません。

リセット直後のCPUの状態を観察する際には、`monitor reset halt` の後に `load` を実行しないようにしました。

<!--
TODO:
- load実行時のログ全体を確認する。
- ELFのエントリポイントをreadelfなどで確認する。
- ELFのエントリポイントとload実行後のPCとの関係を調べる。
- GDBとOpenOCDが書き込み時に行っている処理を整理する。
- load実行前後のPC、MSP、xPSRを比較する。
-->

# CPUのリセットとレジスタ表示

## monitor reset haltの動作

CPUのリセット直後の状態を観察する際には、GDBからOpenOCDの `reset halt` コマンドを実行しています。

```gdb
monitor reset halt
```

実行結果：

```text
[rp2040.core0] halted due to debug-request, current mode: Thread
xPSR: 0xf1000000 pc: 0x000000ea msp: 0x20041f00
[rp2040.core1] halted due to debug-request, current mode: Thread
xPSR: 0xf1000000 pc: 0x000000ea msp: 0x20041f00
```

今回の環境では、core0とcore1の両方が停止し、それぞれのCPUの状態が表示されました。

<!--
TODO:
- OpenOCDのreset、reset halt、reset initの違いを調べる。
- RP2040で行われるリセットの範囲を確認する。
- リセット直後にCPUを停止させる仕組みを調べる。
-->

## GDBのレジスタキャッシュ

`monitor reset halt` を実行したにもかかわらず、GDBでPCを表示するとTry Kernel側の `Reset_Handler` を指していることがありました。

| 確認方法 | PCの表示値 |
|---|---|
| OpenOCDのリセット・停止メッセージ | `0x000000ea` |
| GDBのレジスタ表示 | `0x100007b4 <Reset_Handler>` |

OpenOCDとGDBの表示が一致していません。

そこで、GDBのレジスタキャッシュを破棄して再度レジスタを表示しました。

```gdb
monitor reset halt
maintenance flush register-cache
info registers sp msp psp pc xpsr
```

PCの表示は `0x000000ea` となり、OpenOCDの表示と整合するようになりました。

今回の現象はGDBのレジスタキャッシュによるものと考えられます。ただし、ツール内部の詳細な原因までは調査していません。

<!--
TODO:
- 現象発生時と対処後の実測ログを整理する。
- GDBがレジスタの値をキャッシュする理由を調べる。
- レジスタキャッシュが更新・破棄されるタイミングを調べる。
- monitorコマンドによるターゲットの状態変化とGDBの関係を調べる。
-->

# ブレークポイント

## ハードウェアブレークポイントとソフトウェアブレークポイント

ブレークポイントには、ハードウェアブレークポイントとソフトウェアブレークポイントがあります。

Boot ROM、外部フラッシュメモリ、SRAM上のプログラムをデバッグする際に、これらの違いを理解しておく必要があります。

<!--
TODO:
- ハードウェアブレークポイントの仕組み
- ソフトウェアブレークポイントの仕組み
- breakとhbreakの違い
- tbreakとthbreakの違い
- GDBがブレークポイントの種類を選択する仕組み
- メモリ領域による使い分け
-->

## ハードウェアブレークポイントを設定できないアドレス

Boot ROMのブート処理を調べる際、SRAM上に転送されたboot2の先頭アドレスにハードウェアブレークポイントを設定しようとしましたが、設定できませんでした。

対象のアドレスは `0x20041f00` です。

RP2040のハードウェアブレークポイントには、設定できるアドレス範囲に制約があります。

<!--
TODO:
- ハードウェアブレークポイントの設定に失敗した際のログを掲載する。
- Cortex-M0+のFPB（Flash Patch and Breakpoint）の仕様を確認する。
- RP2040で設定可能なアドレス範囲を確認する。
- ハードウェアブレークポイントの個数の制約を確認する。
-->

## SRAM上のプログラムにブレークポイントを設定する

boot2の実行を観察する際には、Boot ROMによってboot2がSRAMへ転送された後にブレークポイントを設定することで、boot2をステップ実行できました。

<!--
TODO:
- 実機検証時の操作手順と実行結果を整理する。
- SRAMへの転送前と転送後でブレークポイントの設定にどのような違いがあるかを確認する。
- ソフトウェアブレークポイントと命令の書き換えの関係を調べる。
- boot2のCRCチェックへの影響について確認する。
-->

# ウォッチポイント

## メモリへの書き込みを検出する

Boot ROMのブート処理では、外部フラッシュメモリからSRAMへboot2が転送されます。

この転送処理を調べるために、SRAM上の転送先アドレスにウォッチポイントを設定し、どの命令でメモリへの書き込みが行われるのかを確認しました。

```gdb
watch -location *(unsigned char *)0x20041f00
```

ウォッチポイントを使用することで、ソースコード上の変数だけでなく、特定のメモリアドレスへの書き込みについても調べることができます。

<!--
TODO:
- boot2の転送処理を調べた際の実測ログを整理する。
- watch、rwatch、awatchの違いを調べる。
- -locationオプションの意味を説明する。
- DWT（Data Watchpoint and Trace）の仕様を確認する。
- ウォッチポイントで停止した際のPCと、メモリを書き換えた命令の関係を確認する。
-->

# シンボル情報と逆アセンブル

## GDBで関数名が表示されない場合

Boot ROMのリセットハンドラをステップ実行すると、次のように表示されました。

```gdb
stepi
```

実行結果：

```text
0x000000ec in ?? ()
```

表示された `0x000000ec` は、命令実行後のPCの値です。

Try KernelのELFファイルにはTry Kernelのシンボル情報が含まれていますが、今回実行している命令はBoot ROM上にあります。

Boot ROMのシンボル情報をGDBに読み込んでいないため、関数名は `??` と表示されます。

シンボル情報がなくても、アドレスを指定してメモリを逆アセンブルしたり、命令単位でステップ実行したりすることは可能です。

<!--
TODO:
- シンボル情報とデバッグ情報の違いを整理する。
- symbol-file、add-symbol-fileの用途を調べる。
- Boot ROMのシンボル情報を利用する方法を検討する。
-->

# マルチコアのデバッグ

RP2040には2つのCortex-M0+コア（core0、core1）が搭載されています。

OpenOCDとGDBを使用してデバッグする際には、どちらのコアを観察しているのかを意識する必要があります。

<!--
TODO:
- OpenOCDにおけるcore0、core1の扱いを調べる。
- GDBのinfo threadsによるコアの確認
- GDBのthreadコマンドによる観察対象の切り替え
- 一方のコアを停止させた場合のもう一方のコアの動作
- ステップ実行時の各コアの状態
- ブレークポイント設定時の各コアの動作
-->

# GDBの操作時の注意点

## Enterキーによるコマンドの再実行

GDBでは、コマンドを入力せずにEnterキーを押すと、直前のコマンドが再実行されることがあります。

例えば、`stepi` を実行した後にEnterキーを押すと、さらに1命令実行されます。

CPUの状態を1命令ずつ確認している場合、意図せず命令を実行してしまうと、確認したかったレジスタやメモリの状態を観察できなくなることがあります。

<!--
TODO:
- コマンド再実行による操作ミスの実例を整理する。
- GDBのdont-repeatコマンドなど、再実行を抑制する方法を調べる。
-->

# トラブルシューティング

実機デバッグで遭遇した事象と対処方法をまとめます。

| 事象 | 確認すること・対処方法 |
|---|---|
| リセット直後のPCがBoot ROMを指していない | loadの実行有無を確認する |
| OpenOCDとGDBのレジスタ表示が一致しない | GDBのレジスタキャッシュを破棄する |
| ハードウェアブレークポイントを設定できない | 対象アドレスと設定可能なアドレス範囲を確認する |
| ステップ実行時に関数名が `??` と表示される | シンボル情報の有無を確認する |
| 意図せず複数の命令を実行してしまった | Enterキーによるコマンドの再実行に注意する |

<!-- TODO: 各項の検証結果に応じて、対処方法を追加・修正する。 -->

# まとめ

<!-- TODO: 各項の調査・実機検証が完了した段階で記載する。 -->

# 参考資料

- CQ出版社『Interface』2023年7月号「ラズパイPicoで1500行 ゼロから作るOS」
- RP2040 Datasheet
- Arm Cortex-M0+ Devices Generic User Guide
- GDB公式ドキュメント
- OpenOCD公式ドキュメント

<!-- TODO: 参照した資料のURL、章番号、ページ番号を記載する。 -->
