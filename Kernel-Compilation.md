### Getting Started

Sebelum melakukan kompilasi kernel, proses update kernel dan firmware rpi dilakukan terlebih dahulu dengan menggunakan:

```bash
sudo su -
rpi-update
```
Sebelum melakukan proses kompilasi, lihat versi kernel dengan menggunakan `command` berikut `uname -a`

Hal pertama yang dilakukan adalah melakukan clone terhadap repository [raspberrypi/linux](https://github.com/raspberrypi/linux) dan [raspberrypi/tools](https://github.com/raspberrypi/tools) pada host yang akan digunakan untuk melakukan cross compile.

```bash
cd
mkdir tmp
cd tmp
git clone https://github.com/raspberrypi/linux.git
git clone https://github.com/raspberrypi/tools.git
```
Selanjutnya dilakukan set up environment path untuk tools yang digunakan untuk melakukan cross compile dengan cara menambahkan baris berikut pada file .bashrc

```bash
vi .bashrc
export CCPREFIX=~/tmp/tools/arm-bcm2708/arm-bcm2708-linux-gnueabi/bin/arm-bcm2708-linux-gnueabi-
```

Simpan file tersebut dan lakukan `exec bash`

###Konfigurasi Kernel Awal

Untuk versi kernel 4.1.y ini, config default didapatkan dengan cara melakukan `modprobe configs`, selanjutnya file konfigurasi dalam bentuk `config.gz` dapat dilihat pada folder `/proc`. Ambil file konfigurasi tersebut dengan menggunakan `scp` ke host yang akan digunakan untuk proses cross compile.

Secara default juga terdapat konfigurasi kernel di dalam folder `linux/arch/arm/config` gunakan `command` berikut untuk mengambil konfigurasi tersebut:

 ```bash
cd ~/tmp/linux
cp arch/arm/configs/bcmrpi_defconfig .config
```

###Kompilasi Kernel Awal

Proses kompilasi awal dilakukan dengan menggunakan command berikut: (pastikan branch saat ini sama dengan versi kernel yang digunakan, jika belum git checkout `<branch yang sama dengan versi kernel>`)

```bash
zcat config.gz > .config
sudo apt-get install bc
cd linux
make ARCH=arm CROSS_COMPILE=$CCPREFIX zImage modules dtbs -k -j4
```

Opsi `-k` maksudnya adalah proses kompilasi tetap dilakukan meskipun ada error. Dan `-j4` adalah proses kompilasi dilakukan dengan menggunakan 4 job parallel. Angka 4 didapat dengan cara menggunakan command `nproc` untuk mengetahui unit komputasi yang tersedia pada host.

###Kustomisasi Kernel

Proses kustomisasi kernel kali ini menggunakan opsi `xconfig` yaitu graphical based Linux compilation utility berbasis Qt. 

```bash
sudo apt-get install libqt4-dev pkg-config
make ARCH=arm CROSS_COMPILE=$CCPREFIX xconfig
make ARCH=arm CROSS_COMPILE=$CCPREFIX zImage modules dtbs -k -j4
```
Opsi `-k` maksudnya adalah proses kompilasi tetap dilakukan meskipun ada error. Dan `-j4` adalah proses kompilasi dilakukan dengan menggunakan 4 job parallel. Angka 4 didapat dengan cara menggunakan command `nproc` untuk mengetahui unit komputasi yang tersedia pada host.

###Instalasi Kernel Baru

Proses instalasi kernel baru dapat dilakukan dengan proses berikut:

```bash
lsblk
sudo mkdir -p /tmp/mnt/fat32
sudo mkdir -p /tmp/mnt/ext4
sudo mount /dev/mmcblk0p1 /tmp/mnt/fat32
sudo mount /dev/mmcblk0p2 /tmp/mnt/ext4
sudo make ARCH=arm CROSS_COMPILE=$CCPREFIX INSTALL_MOD_PATH=/tmp/mnt/ext4 modules_install
sudo cp mnt/fat32/$KERNEL.img /tmp/mnt/fat32/$KERNEL.img.bak
sudo scripts/mkknlimg arch/arm/boot/zImage /tmp/mnt/fat32/$KERNEL.img
sudo cp arch/arm/boot/dts/*.dtb /tmp/mnt/fat32/
sudo cp arch/arm/boot/dts/overlays/*.dtb* /tmp/mnt/fat32/overlays/
sudo cp arch/arm/boot/dts/overlays/README /tmp/mnt/fat32/overlays/
sudo umount /tmp/mnt/fat32
sudo umount /tmp/mnt/ext4
```

### Troubleshooting

Buat sebuah program sederhana di both of RPI dan PC, misalnya:

```c
int main() {
  return 0;
}
```

Lakukan kompilasi program ini baik di RPI maupun PC, kemudian lihat dengan menggunakan `command` `file` apakah kedduanya sama atau tidak (kompilasi di PC menggunakan compiler yang akan dipakai untuk kompilasi kernel, misalnya saja program tadi diberi nama `nyan.c` maka kompilasinya sebagai berikut `$CCPREFIX"gcc" -o nyan nyan.c` dimana `CCPREFIX=~/tmp/tools/<compiler>`.

