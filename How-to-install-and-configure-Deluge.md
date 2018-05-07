Configure Deluge to run as `deluge` user in `/etc/systemd/system/deluged.service`:
```
[Unit]
Description=Deluge Bittorrent Client Daemon
After=network-online.target

[Service]
Type=simple
User=deluge
Group=deluge
UMask=007

ExecStart=/usr/bin/deluged -d

Restart=on-failure

# Configures the time to wait before service is stopped forcefully.
TimeoutStopSec=300

[Install]
WantedBy=multi-user.target
```
# Configure Deluge to use VPN
Download the package and read the instructions at [https://github.com/bendikro/deluge-vpn](https://github.com/bendikro/deluge-vpn).

Add the following to your OpenVPN script `/etc/openvpn/<MY_VPN>.conf`:
```
up "/var/lib/deluge/deluge-vpn/link_up_user_filter.sh"
```
Configure `/etc/systemd/system/multi-user.target.wants/openvpn.service` to run OpenVPN with `--script-security 2`.
```
# This service is actually a systemd target,
# but we are using a service since targets cannot be reloaded.

[Unit]
Description=OpenVPN service
After=syslog.target network.target

[Service]
PrivateTmp=true
Type=forking
#RemainAfterExit=yes
PIDFile=/var/run/openvpn/%i.pid
ExecStart=/usr/sbin/openvpn --daemon --writepid /var/run/openvpn/%i.pid --cd /etc/openvpn --config %i.conf --script-security 2
#ExecReload=/bin/true
#WorkingDirectory=/etc/openvpn

[Install]
WantedBy=multi-user.target
```
Configure `/etc/systemd/system/multi-user.target.wants/openvpn@client.service` to run OpenVPN with `--script-security 2`.
```
[Unit]
Description=OpenVPN connection to %i
PartOf=openvpn.service
ReloadPropagatedFrom=openvpn.service

[Service]
Type=forking
ExecStart=/usr/sbin/openvpn --daemon ovpn-%i --status /run/openvpn/%i.status 10 --cd /etc/openvpn --config /etc/openvpn/%i.conf --script-security 2
ExecReload=/bin/kill -HUP $MAINPID
WorkingDirectory=/etc/openvpn

[Install]
WantedBy=multi-user.target
``` 