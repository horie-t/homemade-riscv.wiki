# 5章 順序回路

## C-Kermintのインストール

パッケージをインストールします。

```bash
sudo apt-get install ckermit
```
~/.kermitrc ファイルを作成し、以下の内容を記述します。

```bash
set line /dev/ttyUSB1
set speed 115200
set carrier-watch off
connect
```

「ttyUSB1」は、/var/log/syslogファイルを検索して、以下のDigilent社やFDTI社の名前を探して、対応するttyの名前を探します。番号は大きい方が、UART通信用です。

```
May 23 12:46:58 XXXXXX kernel: [17192.716253] usb 1-4: Manufacturer: Digilent
May 23 12:46:58 XXXXXX kernel: [17192.716257] usb 1-4: SerialNumber: 210292696907
May 23 12:46:58 XXXXXX kernel: [17192.719025] ftdi_sio 1-4:1.0: FTDI USB Serial Device converter detected
May 23 12:46:58 XXXXXX kernel: [17192.719094] usb 1-4: Detected FT2232H
May 23 12:46:58 XXXXXX kernel: [17192.719474] usb 1-4: FTDI USB Serial Device converter now attached to ttyUSB0
May 23 12:46:58 XXXXXX kernel: [17192.721708] ftdi_sio 1-4:1.1: FTDI USB Serial Device converter detected
May 23 12:46:58 XXXXXX kernel: [17192.721771] usb 1-4: Detected FT2232H
May 23 12:46:58 XXXXXX kernel: [17192.722043] usb 1-4: FTDI USB Serial Device converter now attached to ttyUSB1
```

/dev/ttyUSB1へのアクセス権がないので、アクセスできるグループに自分自身を追加します。

```bash
sudo gpasswd -a ユーザ名 dialout
```

もしくは、ファイルへのアクセス権を全員に許可します。(この方法だとケーブルの挿入毎に必要になります)

```bash
sudo chmod a+rw /dev/ttyUSB1
```

この後、kermitコマンドを実行すれば、FPGAボートとデータを送受信できます。終了するには、「Ctrl - \」を押した後、「c」を押し、「exit」を入力します。

```bash
$ kermit
Connecting to /dev/ttyUSB1, speed 115200
 Escape character: Ctrl-\ (ASCII 28, FS): enabled
Type the escape character followed by C to get back,
or followed by ? to see other options.
----------------------------------------------------
A
(Back at XXXXX)
----------------------------------------------------
C-Kermit 9.0.302 OPEN SOURCE:, 20 Aug 2011, for Linux+SSL+KRB5 (64-bit)
 Copyright (C) 1985, 2011,
  Trustees of Columbia University in the City of New York.
Type ? or HELP for help.
(/home/XXXXXX/) C-Kermit>exit
Closing /dev/ttyUSB1...OK
```
