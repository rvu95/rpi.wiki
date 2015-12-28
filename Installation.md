Instalasi raspberry pi awal bisa dilihat pada situs [ raspberry pi ] (https://www.raspberrypi.org/downloads/). Image yang digunakan kali ini adalah Raspbian Wheezy, dengan versi kernel default awal 3.18. Proses instalasi dilakukan pada PC dengan sistem operasi linux sehingga cukup dengan menggunakan command dd:

```
$ unzip 2015-09-24-raspbian-wheezy.zip -d .
$ sudo dd if=2015-09-24-raspbian-wheezy.img of=/dev/sdb bs=4M
```

Setelah itu pasang sd card pada raspberry pi, dan lanjutkan proses instalasi.