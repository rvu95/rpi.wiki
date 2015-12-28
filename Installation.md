Instalasi raspberry pi awal bisa dilihat pada situs [ raspberry pi ] (https://www.raspberrypi.org/downloads/). Image yang digunakan kali ini adalah Raspbian Wheezy, dengan versi kernel default awal 3.18. Proses instalasi dilakukan pada PC dengan sistem operasi linux sehingga cukup dengan menggunakan command dd:

```bash
unzip 2015-09-24-raspbian-wheezy.zip -d .
sudo dd if=2015-09-24-raspbian-wheezy.img of=/dev/sdb bs=4M
```

Setelah itu pasang sd card pada raspberry pi, dan lanjutkan proses instalasi.

Paska instalasi,saya memutuskan untuk menginstall beberapa hal berikut:

```bash
sudo apt-get update && sudo apt-get upgrade && sudo apt-get dist-upgrade
sudo apt-get install -y nmap curl elinks isc-dhcp-server hostapd iptables tmux socat
```