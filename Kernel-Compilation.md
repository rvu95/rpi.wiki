### Getting Started

Sebelum melakukan kompilasi kernel, proses update kernel dan firmware rpi dilakukan terlebih dahulu dengan menggunakan:

```bash
sudo su -
rpi-update
```

Hal pertama yang dilakukan adalah melakukan clone terhadap repository [raspberrypi/linux](https://github.com/raspberrypi/linux) dan [raspberrypi/tools](https://github.com/raspberrypi/tools) pada host yang akan digunakan untuk melakukan cross compile.

```bash
mkdir tmp
cd tmp
git clone https://github.com/raspberrypi/linux.git
git clone https://github.com/raspberrypi/tools.git
```
Selanjutnya dilakukan set up environment path untuk tools yang digunakan untuk melakukan cross compile dengan cara menambahkan baris berikut pada file .bashrc

```bash
vi .bashrc
export CCPREFIX=tmp/tools/arm-bcm2708/arm-bcm2708-linux-gnueabi/bin/arm-bcm2708-linux-gnueabi-
```

Simpan file tersebut dan lakukan `exec bash`

###Konfigurasi Kernel Awal

Untuk versi kernel 4.1.y ini, config default didapatkan dengan cara melakukan `modprobe configs`, selanjutnya file konfigurasi dalam bentuk `config.gz` dapat dilihat pada folder `/proc`. Ambil file konfigurasi tersebut dengan menggunakan `scp` ke host yang akan digunakan untuk proses cross compile.

###Kompilasi Kernel Awal

Proses kompilasi awal dilakukan dengan menggunakan command berikut:

```
zcat config.gz > .config
sudo apt-get install bc
cd linux
make ARCH=arm CROSS_COMPILE=$CCPREFIX zImage modules dtbs -k -j4
```

Opsi `-k` maksudnya adalah proses kompilasi tetap dilakukan meskipun ada error. Dan `-j4` adalah proses kompilasi dilakukan dengan menggunakan 4 job parallel. Angka 4 didapat dengan cara menggunakan command `nproc` untuk mengetahui unit komputasi yang tersedia pada host.

###Kustomisasi Kernel