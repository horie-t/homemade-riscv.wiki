# 「3章 はじめてのFPGA」の各種ツールインストール

## OpenJDKのインストール

```bash
sudo apt install openjdk-8-jdk
```

## sbtのインストール

```bash
echo "deb https://dl.bintray.com/sbt/debian /" | sudo tee -a /etc/apt/sources.list.d/sbt.list
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2EE0EA64E40A89B84B2DF73499E82A75642AC823
sudo apt-get update
sudo apt-get install sbt
```

## Verilatorのインストール

最初に、Verilatorが依存するパッケージをインストールします。
```bash
sudo apt-get install git make autoconf g++ flex bison
```

VerilatorのGitリポジトリをcloneして、3.922のタグをチェックアウトします。
```bash
git clone http://git.veripool.org/git/verilator
cd verilator
git pull
git checkout -b verilator_3_922 refs/tags/verilator_3_922
```

Verilatorをビルドし、インストールします。
```bash
unset VERILATOR_ROOT
autoconf
./configure
make
sudo make install
```

## Vivadoのインストール

Xilinx社の[ダウンロード・ページ](https://japan.xilinx.com/support/download.html)から、Vivadoをダウンロードします。

インストーラを実行可能にしてから、インストーラを実行します。

```bash
cd ~/ダウンロード
chmod +x Xilinx_Vivado_SDK_Web_2018.2_0614_1954_Lin64.bin
sudo ./Xilinx_Vivado_SDK_Web_2018.2_0614_1954_Lin64.bin
```

インストールが完了したら、~/.bachrcファイルに以下を追記します。

```bash
source /opt/Xilinx/Vivado/2018.2/settings64.sh
alias xsdk='env SWT_GTK3=0 xsdk'
alias vivado='env SWT_GTK3=0 vivado'
```

最後にドライバーを、インストールします。
```bash
cd /opt/Xilinx/Vivado/2018.2/data/xicom/cable_drivers/lin64/install_script/install_drivers/
sudo ./install_drivers
```

## FPGAボード・ファイルのインストール

Nexys4 DDRのボートに関する定義ファイルがDigilent社より出ているので、 [ダウンロード](https://github.com/Digilent/vivado-boards/archive/master.zip) して、Vivadoのボード定義ファイルのディレクトリにコピーします。

```bash
cd ~/ダウンロード/
unzip vivado-boards-master.zip
cd vivado-boards-master/new/board_files/
sudo cp -r * /opt/Xilinx/Vivado/2018.2/data/boards/board_files/
```

## FPGAの制約ファイル・テンプレートのダウンロード

DIGILENT社より[GitHub](https://github.com/Digilent/digilent-xdc/)で提供されていますので、Nexys-4-DDR-Master.xdcのファイルをダウンロードしておきます。

## Chisel開発プロジェクトの作成

Chiselでのハードウェア開発プロジェクトのテンプレートが[GitHub](https://github.com/ucb-bar/project-template)にあるので、それをCloneして流用します。

```bash
mkdir ~/ChiselProjects
cd ~/ChiselProjects
git clone https://github.com/ucb-bar/chisel-template.git LightLED
cd LightLED
```

