Mode awal setelah instalasi adalah interface eth0 dan wlan0 memiliki setting dynamic ip, selanjutnya untuk melakukan proses pembuatan akses point,  hal yang dilakukan adalah membuat ip interface wlan0 menjadi static.

``` bash
$ sudo su
# cp /etc/network/interfaces /etc/network/interfaces.bak
# vi /etc/network/interfaces
```

Kemudian lakukan perubahan pada bagian interface wlan0 menjadi:

```
allow-hotplug wlan0
iface wlan0 inet static
address 192.168.42.1
mask 255.255.255.0
```