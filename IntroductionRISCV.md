# RISC-V入門

## QEMUのインストール

まず、QEMUが依存するパッケージをインストールします。

```bash
sudo apt-get install pkg-config libglib2.0-dev zlib1g-dev libpixman-1-dev
```

次に、ソースコードをクローンして、ビルド、インストールします。

```bash
git clone --recursive https://github.com/riscv/riscv-qemu.git
cd riscv-qemu
./configure \
    --target-list=riscv64-softmmu,riscv32-softmmu,riscv64-linux-user,riscv32-linux-user
make -j4
sudo make install
```
## RISC-V ツールチェーン

RISC-V用のソフト・ウエアを開発するには、RISC-V用のコンパイラ等のツールチェーンと呼ばれるものが必要になります。

まず、ツールチェーンが依存するパッケージをインストールします。

```bash
sudo apt-get install autoconf automake autotools-dev curl libmpc-dev libmpfr-dev libgmp-dev libusb-1.0-0-dev gawk build-essential bison flex texinfo gperf libtool patchutils bc zlib1g-dev device-tree-compiler pkg-config libexpat-dev
```

次に、ソースコードをクローンして、ビルド、インストールします。

```bash
git clone https://github.com/riscv/riscv-tools.git
cd riscv-tools/
git submodule update --init --recursive
export RISCV=/usr/local/share/riscv
sudo -E ./build.sh
```

最後に、$HOME/.bashrcファイルに以下の内容を追加します。

```bash
export PATH=$PATH:/usr/local/share/riscv/bin
```
