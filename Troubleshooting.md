### DNS resolver
Cek `/etc/resolv.conf` di rpi untuk mengetahui domain-name-server yang digunakan pada setting isc-dhcp-server.

### Dlink firmware

Berdasarkan thread [berikut](https://github.com/raspberrypi/linux/issues/764), ternyata firmware untuk dlink yaitu rtl8188eu sudah dikeluarkan dari kernel, sehingga harus dilakukan instalasi sendiri untuk kernel 4.13, mekanisme instalasi firmwarenya tersedia di link tadi.

Untuk hostapd bagi rtl8188eu sendiri, terdapat pada link [berikut](https://jenssegers.com/43/Realtek-RTL8188-based-access-point-on-Raspberry-Pi).

### Kompiler untuk cross compile

Ketika awal masa kompilasi kernel, terdapat beberapa masalah yang ditemui, kemudian untuk melakukan troubleshooting, saya memutuskan untuk membuat sebuah program sederhana:

```bash
$vim aa.c
int main() {
    return 0;
}
```
Lakukan kompilasi program tersebut pada host dengan kompiler yang ingin dicoba dan juga pada gcc yang ada pada rasberry pi, cocokkan file executable keduanya dengan menggunakan command `file` jika sama berarti kompiler yang digunakan sudah tepat.
