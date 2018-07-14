Configure `/etc/network/interfaces`:
```
auto lo
iface lo inet loopback
iface eth0 inet dhcp
allow-hotplug wlan0
auto wlan0
iface wlan0 inet dhcp
pre-up wpa_supplicant -Dwext -i wlan0 -c /etc/wpa_supplicant/wpa_supplicant.conf -B
```
Add an encrypted PSK to `/etc/wpa_supplicant/wpa_supplicant.conf` for each WPA2-encrypted access point:
```
wpa_passphrase <ssid> <passphrase> | sudo tee -a /etc/wpa_supplicant/wpa_supplicant.conf
```
Each entry should look something like:
```
network={
        ssid="CommunityLab"
        #psk="LAMakers3"
        psk=e6c19f192804d127164e86d3a50efac624f231efd34fb259fcef4cecf9842a85
}
```
For added security, you could delete the plaintext PSK from that file. (Just make sure to write it down somewhere.) Now, reboot your machine to test it automatically connects to one of your defined access points.
```
sudo reboot now
```
## Troubleshooting
Check `ifconfig` and `iwconfig` to make sure you're connected the access point and have an IP address.

```
$ iwconfig
wlan0     IEEE 802.11  ESSID:"CommunityLab"
          Mode:Managed  Frequency:2.462 GHz  Access Point: 1A:A6:F7:26:BE:17
          Bit Rate=72.2 Mb/s   Tx-Power=31 dBm
          Retry short limit:7   RTS thr:off   Fragment thr:off
          Power Management:on
          Link Quality=59/70  Signal level=-51 dBm
          Rx invalid nwid:0  Rx invalid crypt:0  Rx invalid frag:0
          Tx excessive retries:0  Invalid misc:0   Missed beacon:0

lo        no wireless extensions.

$ ifconfig wlan0
wlan0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.1.42  netmask 255.255.255.0  broadcast 192.168.1.255
        inet6 fe80::ba27:ebff:fe91:3eb4  prefixlen 64  scopeid 0x20<link>
        inet6 fd68:a432:7869:0:ba27:ebff:fe91:3eb4  prefixlen 64  scopeid 0x0<global>
        ether b8:27:eb:91:3e:b4  txqueuelen 1000  (Ethernet)
        RX packets 24028  bytes 1867476 (1.7 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 649  bytes 101703 (99.3 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```
Check `/var/log/messages` and `/var/log/syslog` for error messages related to networking.
```
$ grep wlan0 /var/log/messages
Jun 27 01:09:29 raspberrypi kernel: [    9.940366] IPv6: ADDRCONF(NETDEV_UP): wlan0: link is not ready
```
Check networking is enabled.
```
$ systemctl status networking
* networking.service - Raise network interfaces
   Loaded: loaded (/lib/systemd/system/networking.service; enabled; vendor preset: enabled)
   Active: active (exited) since Fri 2018-07-13 18:50:09 MDT; 14h ago
     Docs: man:interfaces(5)
  Process: 280 ExecStart=/sbin/ifup -a --read-environment (code=exited, status=0/SUCCESS)
  Process: 161 ExecStartPre=/bin/sh -c [ "$CONFIGURE_INTERFACES" != "no" ] && [ -n "$(ifquery --read-environment --list --exclude=
 Main PID: 280 (code=exited, status=0/SUCCESS)
   CGroup: /system.slice/networking.service

Jul 13 18:49:52 smartcap systemd[1]: Starting Raise network interfaces...
Jul 13 18:50:01 smartcap ifup[280]: ifup: waiting for lock on /run/network/ifstate.wlan0
Jul 13 18:50:09 smartcap systemd[1]: Started Raise network interfaces.
```

## References
http://www.geeked.info/raspberry-pi-add-multiple-wifi-access-points/8