Instalasi raspberry pi awal bisa dilihat pada situs [ raspberry pi ] (https://www.raspberrypi.org/downloads/). Image yang digunakan kali ini adalah Raspbian Wheezy, dengan versi kernel default awal 3.18. Proses instalasi dilakukan pada PC dengan sistem operasi linux sehingga cukup dengan menggunakan command dd:

```bash
unzip 2015-09-24-raspbian-wheezy.zip -d .
sudo dd if=2015-09-24-raspbian-wheezy.img of=/dev/sdb bs=4M
```

Setelah itu pasang sd card pada raspberry pi, dan lanjutkan proses instalasi.


### Ubah repository ke kambing
Pasca instalasi,saya memutuskan untuk mengubah sources.list agar proses update bisa dilakukan di kambing.ui.ac.id:


```bash
sudo su 
vi /etc/apt/sources.list
```

Tambahkan baris berikut

```
deb http://kambing.ui.ac.id/raspbian/ wheezy main contrib non-free rpi
deb-src http://kambing.ui.ac.id/raspbian/ wheezy main contrib non-free rpi

deb http://mirrordirector.raspbian.org/raspbian/ wheezy main contrib non-free rpi
deb-src http://mirrrordirector.raspbian.org/raspbian/ wheezy main contrib non-free rpi


### Instalasi beberapa tools
```
Selanjutnya, saya menginstall beberapa hal berikut:

```bash
apt-get update && apt-get upgrade && apt-get dist-upgrade
apt-get install -y nmap curl elinks iptables tmux socat
```