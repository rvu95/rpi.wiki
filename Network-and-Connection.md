### Instalasi hostapd dan isc-dhcp-server
Lakukan instalasi hostapd dan isc-dhcp-server. 

```bash
$ sudo su -
# apt-get install -y hostapd isc-dhcp-server
```

### Konfigurasi IP static
Karena mode awal setelah instalasi adalah interface eth0 dan wlan0 memiliki setting dynamic ip, selanjutnya untuk melakukan proses pembuatan akses point,  hal yang dilakukan adalah membuat ip interface wlan0 menjadi static.

``` bash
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
### Konfigurasi hostapd

Selanjutnya lakukan proses konfigurasi hostapd sebagai berikut:

```bash
# vi /etc/hostapd/hostapd.conf
interface=wlan0
driver=nl80211
ssid=sysprog-mantap
hw_mode=g
channel=6
macaddr_acl=0
auth_algs=1
ignore_broadcast_ssid=0
wpa=2
wpa_passphrase=
wpa_key_mgmt=WPA-PSK
wpa_pairwise=TKIP
rsn_pairwise=CCMP
# vi /etc/default/hostapd
```

Kemudian uncomment bagian `DAEMON`

```bash
DAEMON_CONF="/etc/hostapd/hostapd.conf"
```
Lakukan ip forwarding:

```bash
# vi /etc/sysctl.conf
```
uncomment bagian:

```
net.ipv4.ip_forward=1
```
Kemudian lakukan:

```bash
# sh -c "echo 1 > /proc/sys/net/ipv4/ip_forward"
```

Selanjutnya, lakukan setting iptables:

```bash
# iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
# iptables -A FORWARD -i eth0 -o wlan0 -m state --state RELATED,ESTABLISHED -j ACCEPT
# iptables -A FORWARD -i wlan0 -o eth0 -j ACCEPT
```
Simpan konfigurasi iptables:

```
sh -c "iptables-save > /etc/iptables.ipv4.nat"
```

Lakukan otomatisasi agar konfigurasi iptables disimpan setiap booting dengan cara:

```bash
# vi /etc/network/interfaces
```

Dan tambahkan baris berikut:

```
pre-up iptables-restore < /etc/iptables.ipv4.nat
```