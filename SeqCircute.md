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