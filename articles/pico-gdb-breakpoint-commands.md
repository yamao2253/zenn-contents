---
title: "GDBでRaspberry Pi Picoのブレークポイントにコマンドを登録する"
emoji: "🎯"
type: "tech"
topics: ["gdb", "raspberrypi", "pico", "debug", "embedded"]
published: true
---

# はじめに

CQ出版社『Interface』2023年7月号の特集「ラズパイPicoで1500行 ゼロから作るOS」を読み進めながら、Raspberry Pi PicoでTry Kernelを動かしています。

前回の「[GDBでRaspberry Pi Picoのブレークポイントに条件を設定する](https://zenn.dev/helowota/articles/pico-gdb-breakpoint-condition)」では、条件式や通過回数を指定することで、同じ関数への複数の呼び出しの中から、調べたい呼び出しを絞り込む方法を確認しました。

一方、関数が呼び出されるたびに引数や変数の値を確認したい場合には、ブレークポイントで停止し、値を確認してから実行を再開するという操作を繰り返すことになります。GDBでは、ブレークポイントにコマンドを登録することで、こうした一連の操作を自動化できます。

今回は、Try Kernelのタスク生成処理を題材に、ソースコードを変更することなく、関数が呼び出されるたびに必要な情報を取得し、自動的に実行を再開する方法を実機で確認します。

---

**GDB関連記事**

- [変数のウォッチ](https://zenn.dev/helowota/articles/pico-gdb-variable-watch)：`print`、`display`、`watch`
- [ブレークポイントとステップ実行](https://zenn.dev/helowota/articles/pico-gdb-breakpoint-step)：`break`、`continue`、`step`、`next`、`finish`
- [ブレークポイントの設定・管理](https://zenn.dev/helowota/articles/pico-gdb-breakpoint-management)：`info breakpoints`、`clear`、`disable`、`enable`、`delete`、`tbreak`
- [ブレークポイントの条件設定](https://zenn.dev/helowota/articles/pico-gdb-breakpoint-condition)：`break ... if`、`condition`、`ignore`
- **ブレークポイントへのコマンド登録（本記事）**：`commands`、`silent`、`printf`

---

# 使用環境

| 項目 | 内容 |
|---|---|
| OS | Windows 11 |
| シェル | PowerShell 7 |
| ターゲット | Raspberry Pi Pico W（RP2040） |
| デバッグ接続 | CMSIS-DAP / SWD |
| OpenOCD | xPack OpenOCD 0.12.0-7.1 |
| GDB | MSYS2 GDB Multiarch |
| デバッグ対象 | Try Kernel（`part_4/sect_3`） |

開発環境とOpenOCD/GDBの基本的な操作については、以下の記事を参照してください。

- [「ラズパイPicoで1500行 ゼロから作るOS」を2026年に動かす](https://zenn.dev/helowota/articles/pico-trykernel-windows-env)
- [OpenOCDとGDBでRaspberry Pi Picoをデバッグする](https://zenn.dev/helowota/articles/pico-openocd-gdb-debug)
- [GDBでRaspberry Pi Picoの変数をウォッチする](https://zenn.dev/helowota/articles/pico-gdb-variable-watch)

前回と同じTry Kernelのプログラム`part_4/sect_3`を使用します。今回もTry Kernelのソースコードを変更せず、GDBから動作を調べます。

# ブレークポイント到達時の操作を自動化する

例えば、ある関数が呼び出されるたびに、その引数の値を確認したいとします。

その関数にブレークポイントを設定すれば、呼び出されるたびに停止するため、`print`で引数の値を確認し、`continue`で実行を再開するという操作を繰り返すことになります。

GDBでは、ブレークポイントに実行するコマンドをあらかじめ登録できます。値の表示や実行の再開といったコマンドを登録しておけば、ブレークポイントに到達するたびに手動で操作する必要がなくなります。

今回は、こうした操作を実現するためのコマンドを取り上げます。

| コマンド | 用途 |
|---|---|
| `commands` | ブレークポイントに実行するコマンドを登録する |
| `silent` | 通常のブレークポイント停止メッセージを抑制する |
| `printf` | 指定した書式で値を表示する |
| `continue` | プログラムの実行を再開する |

## 今回の題材：何度も呼ばれるtk_cre_tsk

前回と同様に、Try Kernelのタスク生成処理を題材とします。

著者公開ソースの`kernel/inittsk.c`と`application/usermain.c`には、初期タスク、ボタン検出タスク、LED制御タスク2個を生成するため、合計4箇所の`tk_cre_tsk()`の呼び出しが記述されています。

今回生成する4つのタスクについて、それぞれの設定値を整理します。

| 呼び出し順（ソースコード上） | 呼び出し元 | タスク | `itskpri`（優先度） | `stksz`（バイト） |
|---:|---|---|---:|---:|
| 1 | `kernel/inittsk.c` | 初期タスク | 1 | 256 |
| 2 | `application/usermain.c` | ボタン検出タスク | 10 | 1024 |
| 3 | `application/usermain.c` | LED制御タスク1 | 10 | 1024 |
| 4 | `application/usermain.c` | LED制御タスク2 | 10 | 1024 |

前回は、条件式や通過回数を指定することで、調べたいタスクの生成処理で停止しました。今回は、すべてのタスクの生成処理について、優先度とスタックサイズを取得します。

ブレークポイントにコマンドを登録し、4回分のタスク生成情報を手動で操作することなく取得できるかを確認します。

---

# デバッグの準備

まず、PowerShell 7でOpenOCDを起動します。

```powershell
openocd -f interface/cmsis-dap.cfg -c "adapter speed 1000" -f target/rp2040.cfg
```

別のPowerShell 7で`part_4/sect_3`ディレクトリに移動し、GDBを起動します。

```powershell
gdb-multiarch -q build/trykernel.elf
```

GDBからOpenOCDに接続してプログラムをロードします。

```gdb
target remote localhost:3333
monitor reset halt
load
```

以降はGDBのプロンプトでコマンドを入力します。

---

# ブレークポイントにコマンドを登録する

## 値を表示して自動的に実行を再開する

### 確認すること

`tk_cre_tsk()`が呼ばれるたびに、引数`pk_ctsk`が指す構造体から優先度とスタックサイズを取得し、GDBの画面に出力します。出力後は、自動的にプログラムの実行を再開させます。

Try Kernelのソースコードにデバッグ用の`printf()`を追加することなく、4回分のタスク生成情報を取得できることを確認します。

### 操作手順

#### ブレークポイントを設定する

まず、`tk_cre_tsk()`にブレークポイントを設定します。

```gdb
break tk_cre_tsk
```

実行結果：

```text
Breakpoint 1 at 0x10000ad0: file kernel/task_mange.c, line 18.
Note: automatically using hardware breakpoints for read-only addresses.
```

#### コマンドを登録する

続いて、`commands`を使って、ブレークポイントに到達したときに実行するコマンドを登録します。

```gdb
commands
silent
printf "tk_cre_tsk: itskpri=%d, stksz=%d\n", pk_ctsk->itskpri, pk_ctsk->stksz
continue
end
```

実行時のログ：

```text
(gdb) commands
Type commands for breakpoint(s) 1, one per line.
End with a line saying just "end".
>silent
>printf "tk_cre_tsk: itskpri=%d, stksz=%d\n", pk_ctsk->itskpri, pk_ctsk->stksz
>continue
>end
(gdb)
```

`commands`の引数には、コマンドを登録する対象のブレークポイント番号を指定します。今回は`break`でブレークポイントを設定した直後なので、番号を省略しています。番号を省略すると、最後に設定したブレークポイントが対象となります。

すでに設定されている任意のブレークポイントに対して、後からコマンドを登録することもできます。その場合は、`info breakpoints`でブレークポイントの一覧を表示し、対象のブレークポイント番号を確認します。

例えば、ブレークポイント番号1にコマンドを登録する場合は、次のように指定します。

```gdb
commands 1
```

今回は番号を省略してすでにコマンドを登録しているため、この操作は不要です。

`commands`を入力すると、プロンプトが`(gdb)`から`>`に変わります。実行するコマンドを1行ずつ入力し、最後に`end`を入力すると、通常のGDBのプロンプトに戻ります。

今回入力した各コマンドの役割は、次のとおりです。

| コマンド | 役割 |
|---|---|
| `commands` | ブレークポイントに対するコマンド列の登録を開始する |
| `silent` | 通常のブレークポイント停止メッセージを抑制する |
| `printf` | 優先度とスタックサイズをGDBの画面に出力する |
| `continue` | 出力後にプログラムの実行を再開する |
| `end` | コマンド列の登録を終了する |

`silent`はコマンド列の先頭に記述します。通常のブレークポイント停止メッセージを抑制することで、今回取得したい情報だけを表示できます。

`printf`では、C言語の`printf()`と同様に書式指定子を使って表示形式を指定できます。今回は整数値を10進数で表示するために`%d`を使用しています。ほかの変数を表示する場合は、変数の型や目的に応じて書式指定子を選択します。

また、`continue`によってプログラムの実行を再開すると、それ以降に登録されたコマンドは実行されません。そのため、値の取得や表示に必要なコマンドは`continue`より前に記述します。

#### 登録したコマンドを確認する

コマンドの登録が完了したら、`info breakpoints`で設定内容を確認します。

```gdb
info breakpoints
```

実行結果：

```text
Num     Type           Disp Enb Address    What
1       breakpoint     keep y   0x10000ad0 in tk_cre_tsk at kernel/task_mange.c:18
        silent
        printf "tk_cre_tsk: itskpri=%d, stksz=%d\n", pk_ctsk->itskpri, pk_ctsk->stksz
        continue
```

通常のブレークポイント情報に加えて、登録した`silent`、`printf`、`continue`が表示されています。

`commands`と`end`はコマンド列の登録開始と終了を指示するものであり、ブレークポイントに到達したときに実行するコマンド列には含まれません。

#### プログラムを実行する

設定内容を確認したら、ターゲットをリセットして実行します。

```gdb
monitor reset halt
continue
```

実行結果：

```text
[rp2040.core0] halted due to debug-request, current mode: Thread
xPSR: 0xf1000000 pc: 0x000000ea msp: 0x20041f00
[rp2040.core1] halted due to debug-request, current mode: Thread
xPSR: 0xf1000000 pc: 0x000000ea msp: 0x20041f00
Continuing.
tk_cre_tsk: itskpri=1, stksz=256
tk_cre_tsk: itskpri=10, stksz=1024
tk_cre_tsk: itskpri=10, stksz=1024
tk_cre_tsk: itskpri=10, stksz=1024
```

4回分のタスク生成情報が表示されました。ブレークポイントに到達するたびに登録したコマンドが実行されるため、値の確認や実行の再開を手動で繰り返す必要はありません。

#### プログラムの実行を中断する

4回分の情報が表示された後も、GDBのプロンプトには戻りません。登録した`continue`によって、プログラムの実行が継続しているためです。

`Ctrl+C`を押してプログラムの実行を中断します。

実行結果：

```text
Thread 1 "rp2040.core0" received signal SIGINT, Interrupt.
disp_020 () at kernel/dispatch.S:50
50          beq     disp_020
(gdb)
```

GDBのプロンプトに戻り、再びコマンドを入力できる状態になりました。ここで表示される停止位置は、実行を中断したタイミングによって異なります。

#### ブレークポイントへの到達回数を確認する

再び`info breakpoints`を実行し、ブレークポイントへの到達回数を確認します。

```gdb
info breakpoints
```

実行結果：

```text
Num     Type           Disp Enb Address    What
1       breakpoint     keep y   0x10000ad0 in tk_cre_tsk at kernel/task_mange.c:18
        breakpoint already hit 4 times
        silent
        printf "tk_cre_tsk: itskpri=%d, stksz=%d\n", pk_ctsk->itskpri, pk_ctsk->stksz
        continue
```

`breakpoint already hit 4 times`と表示されており、ブレークポイントに4回到達したことが分かります。

#### 登録したコマンド列を削除する方法

登録したコマンド列が不要になった場合は、ブレークポイントを残したまま、コマンド列だけを削除することもできます。

例えば、ブレークポイント番号1に登録したコマンド列を削除するには、`commands 1`に続けて、コマンドを入力せずに`end`を指定します。

```gdb
commands 1
end
```

ブレークポイント自体が不要になった場合は、`delete`でブレークポイントを削除します。この場合は、登録したコマンド列も一緒に削除されます。

### 結果と考察

4回分のタスク生成情報が出力されました。ソースコード上の呼び出し順と照らし合わせると、次のようになります。

| 呼び出し順 | 生成するタスク | 優先度 | スタックサイズ（バイト） |
|---|---|---:|---:|
| 1 | 初期タスク | 1 | 256 |
| 2 | ボタン検出タスク | 10 | 1024 |
| 3 | LED制御タスク1 | 10 | 1024 |
| 4 | LED制御タスク2 | 10 | 1024 |

なお、2回目以降の3つのタスクは優先度とスタックサイズが同じであるため、今回の出力だけでは個々のタスクを識別できません。表に示したタスクとの対応は、ソースコード上の呼び出し順に基づいています。

出力された優先度とスタックサイズは、ソースコード上の設定値と一致しています。また、`info breakpoints`で確認したブレークポイントへの到達回数も4回であり、出力された情報の件数と一致しています。

この方法を使えば、**ソースコードを変更することなく、関数に渡された値をログとして取得できます。** 今回の`printf`はC言語の関数ではなく、GDBのコマンドです。出力先もターゲット側のUARTではなく、GDBの画面です。

デバッグ用のコードを追加する必要がないため、調べたい項目を変更するたびにソースコードを修正し、ビルドし直す必要もありません。

:::message
この方法では、ブレークポイントに到達するたびにプログラムが一時停止しています。値の取得と出力が完了してから実行を再開するため、リアルタイム性が求められる処理を調べる場合は、デバッグ操作による実行タイミングへの影響に注意が必要です。
:::

#### コマンドラインでデバッグするメリット

GUIデバッガのウォッチウィンドウは、プログラムが停止した時点での変数の値を確認するのに便利です。一方、今回のように関数が呼び出されるたびに値を取得し、その経過を調べたい場合には、ログとして情報を残す方法が適しています。

GDBの`printf`では、表示する変数だけでなく、表示順序や書式も自由に指定できます。複数の変数を1行にまとめることで、必要な情報だけを見やすく表示でき、関数が呼び出されるたびに出力された値を時系列で比較することもできます。

また、登録するコマンド列はテキストとして保存しておくことができます。同じデバッグ操作を繰り返したい場合や、別の環境でデバッグ手順を再現したい場合にも便利です。

GUIデバッガにもログ出力や自動実行などの機能を備えたものがありますが、GDBではこうした操作をコマンドの組み合わせで柔軟に記述できます。

**調べたい情報だけを、調べたいタイミングで、任意の書式で取得できることは、GDBをコマンドラインで操作するメリットの一つです。**

---

# 今回分かったこと

今回は、Try Kernelのタスク生成処理を題材に、ブレークポイントにコマンドを登録し、デバッグ情報の取得を自動化する方法を調べました。

実機で確認できた内容をまとめます。

| 確認したこと | GDBコマンド | 実行結果 |
|---|---|---|
| ブレークポイントにコマンドを登録する | `commands` | コマンド列を登録できた |
| 通常の停止メッセージを抑制する | `silent` | タスク生成時の通常の停止メッセージが表示されなかった |
| 指定した値を表示する | `printf` | 優先度とスタックサイズを4回分取得できた |
| 自動的に実行を再開する | `continue` | 手動で操作することなく実行が継続した |
| 登録内容と到達回数を確認する | `info breakpoints` | コマンド列と4回の到達を確認できた |

これまでの記事では、ブレークポイントを設定する場所や停止条件を指定し、調べたい処理で停止する方法を確認してきました。

今回は、ブレークポイントに到達した後の操作もあらかじめ指定することで、情報の取得から実行の再開までを自動化できることを確認しました。

ブレークポイントは、プログラムを停止させて調べるためだけでなく、実行中の情報を収集するためにも活用できます。

今回の記事で、ブレークポイントに関する一連の記事は一区切りとします。今後も、Try Kernelの学習を進めながら、GDBを活用したさまざまなデバッグ方法を調べていきます。
