Berikut adalah sumber yang dapat digunakan untuk mempelajari [boot sequence](http://www.thegeekstuff.com/2011/02/Linux-boot-process/). Berikut merupakan contoh bootscript yang kami kerjakan:

```bash
#!/bin/bash

echo " ---- Starting INIT SEQUENCE ----"
/etc/init.d/mountkernfs.sh start
/etc/init.d/mountall.sh start
/etc/init.d/fake-hwclock start
/etc/init.d/hostname.sh start
/etc/init.d/udev start
/bin/mount -t proc none /proc
/bin/mount -t sysfs none /sys
/etc/init.d/procps start
/etc/init.d/networking start # turn on network interfaces

/etc/init.d/hostapd start
/etc/init.d/isc-dhcp-server start
/sbin/dhclient
/sbin/sulogin

/etc/init.d/isc-dhcp-server stop
/etc/init.d/hostapd stop
/etc/init.d/networking stop
/etc/init.d/fake-hwclock stop

/etc/init.d/halt stop

```

Letakkan di bagian `/root`, kemudian edit `/boot/cmdline.txt`:

```
dwc_otg.lpm_enable=0 console=ttyAMA0,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline rootwait init=/root/boot.sh quiet rw
```

## Troubleshooting

Letakan `bootscript` di dalam folder yang nantinya di-`mount` terlebih dahulu dalam proses `booting`. Misalnya saja di folder `/root`.