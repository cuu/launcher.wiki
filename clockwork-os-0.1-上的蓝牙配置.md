
[安装wiki](https://github.com/clockworkpi/bluetooth/wiki)

### 剩下配置： ###

```
sudo su

cat <<EOF >/etc/rc.local
#!/bin/sh -e
sleep 15
brcm_patchram_plus --patchram /lib/firmware/brcm/bcm43438a0.hcd --enable_hci --bd_addr B0:F1:EC:2D:07:5B --no2bytes --tosleep 5000 /dev/ttyS1 &
EOF
chmod +x /etc/rc.local
systemctl daemon-reload
systemctl start rc-local
systemctl status rc-local

systemctl enable bluetooth
reboot

```

use rc.local to auto set bluetooth everytime rebooted

rc.local is being deprecated in debian9 ,so first get it back


加两行  `/etc/systemd/system/dbus-org.bluez.service` 
```
Restart=always
RestartSec=3
```

[Service] 部分
`ProtectSystem=full`  这行之后 

clockwork os 0.1 debian9的 blueZ 在某些时候有极小概率crash
