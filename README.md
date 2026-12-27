ProjectPi (Samsung Galaxy J7 2017 / SM-J730X exynos7870) 

this OS (or rom or distro idk) is based on Alpine Linux aarch64, Xfce4, Pipewire.

it has a custom kernel (Linux 3.18.140-projectpi) with some fixes to get wifi and audio working.

WHAT DOES WOOOOOOOOOORK:

Display, Touchscreen, Wifi, audio, hardware keys (only volume keys used), ssh, usb, battery

bleutooth, haptics, sensors

and maybe more.

note: all sensors untested but magnet and light sensor tested.

OK AND...

what dos no work :(
 
camera (needs libexynoscamera stuff (fixable?), modem (needs cpboot-daemon and libsec-ril (fixable?)

what untested?:

gpu, nfc, gps

Q&A&Q&A&Q&Q&A&A&Q&&A&Q&A&&Q&A (or in simpler terms "Q&A")

AND WHAT IS THIS:

this is a distro or rom or an OS idk, that makes your samsung into a great rasberry pi, but
im working on this alone with gemini (plz dont hate and i know what im doing) and updates
can be rare or frequent depending on me. well kernel is stayin on 3.18.140 and i can fix 
some CVEs or port some syscalls or idk what but it comes very fresh like a stock android
AOSP. and if u want to port this to ur device read README.PORT.  

sir why did u make this ROM

the backstory: well, the idea shooted into my head and it shooted and i started doing this project
and i believed in myself that it will work.


dude is this piece of linux usable.

sure, why not, but we will never know when its finished...to be continued


i wanna install this samnux distro (samnux means samsung-type linux) 

WARNING IM NOT RESPONSIBLE FOR BAD CODE NOT EVERYRHING WILL WORK

sure buddy,

## LETS GOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOO INSTALLLLLLLLLLLLLLLLLLLL

> ULTRA WARNING, EVEYTHING MIGHT NOT WORK SO BACKUP EVERYHTING
> IM NOT RESPONSIBLE FOR BRICKS

#1st IS TIS REAL?????

code (bash):
```bash
sha256sum -c SHA256SUMS.txt
```

#2 FORMATTTTTTT
WARNING WARNING THIS WILL WIPE /data, /system, AND internal storage.

code (bash):
```bash
adb shell "umount -l /sdcard /data/media /data /system 2>/dev/null; \
mke2fs -t ext4 -F /dev/block/platform/13540000.dwmmc0/by-name/SYSTEM && \
mke2fs -t ext4 -F /dev/block/platform/13540000.dwmmc0/by-name/USERDATA && \
mount /dev/block/platform/13540000.dwmmc0/by-name/SYSTEM /system && \
mount /dev/block/platform/13540000.dwmmc0/by-name/USERDATA /data"
```

#3 NOW ROOTFS TIMEEEEEEEEEEEEEE!!!!11!!!!1111!!!1
sorry guyz but ai did stuff

WAAARRRNINGGG: THIS CODE WILL REBOOT DEVICE


code (bash):
```bash
# Set up UID/GID mapping in TWRP so tar preserves root (0) and pi (1000)
adb shell "printf 'root:x:0:0:root:/root:/bin/sh\npi:x:1000:1000:pi:/home/pi:/bin/sh\n' > /etc/passwd && \
printf 'root:x:0:\nwheel:x:10:root,pi\npi:x:1000:\n' > /etc/group"

# Stream system & data archives directly over USB (uses 0 MB of /tmp RAM)
cat system.tar.gz | adb shell "tar --numeric-owner -xzpf - -C /system"
cat data.tar.gz.part_* | adb shell "tar --numeric-owner -xzpf - -C /data"

# Enforce exact permissions, setuid bits, and hostname
adb shell "chown -R 0:0 /system /data/usr && \
chown -R 1000:1000 /data/home/pi && \
chown 0:102 /data/usr/libexec/dbus-daemon-launch-helper && \
chmod 4750 /data/usr/libexec/dbus-daemon-launch-helper && \
chmod 755 /system /system/bin /system/sbin /system/lib /system/etc /data /data/usr /data/usr/bin /data/usr/sbin /data/home && \
chmod 4755 /system/bin/busybox /data/usr/bin/sudo /data/usr/bin/su /data/usr/bin/passwd /data/usr/bin/pkexec 2>/dev/null; \
chmod 1777 /system/tmp /data/tmp && \
echo '127.0.0.1 localhost projectpi' > /system/etc/hosts && \
chmod 644 /system/etc/hosts"

# Flash boot.img & reboot
adb push boot.img /tmp/boot.img
adb shell "dd if=/tmp/boot.img of=/dev/block/platform/13540000.dwmmc0/by-name/BOOT && sync && rm -f /tmp/boot.img"
adb reboot
```

#4 THE LOGIIIIIIIN

USE WPA_SUPPLICANT AND USER: pi AND PASSWORD: 1234
SUDO IS NON-PASSWD

(if u dont know how connect wifi):
code (sh):
```sh
  wpa_passphrase "UR SSID" "UR PASSWD" | sudo tee -a /etc/wpa_supplicant/wpa_supplicant.conf
  sudo rc-service wpa_supplicant restart
  sudo rc-service dhcpcd restart
  ```
#5 THE ����� ��!!1!
code (�):
```
  ��������� "��" | �� � /����/��
```





