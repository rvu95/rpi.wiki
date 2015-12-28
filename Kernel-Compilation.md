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

###Kompilasi Kernel Awal

###Kustomisasi Kernel