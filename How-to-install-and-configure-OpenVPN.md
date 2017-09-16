# On Raspbian (Jessie)
Install OpenVPN.
```
sudo apt-get install openvpn -y
```
Edit `/etc/openvpn/auth.txt`. This isn't necessary if you have certificate-based authentication.
```
YOUR_VPN_SERVER_USER
YOUR_VPN_SERVER_PASSWORD
```
Edit `/etc/openvpn/myserver.conf` to connect to your VPN server. You can change `myserver` to something more descriptive, but you need to keep the `.conf` extension. Your VPN service should be able to provide you with the exact configuration, but here's an example.
```
client
dev tun
proto udp
remote YOUR_VPN_SERVER_URL YOUR_VPN_SERVER_PORT
remote-cert-tls server
auth SHA256
setenv CLIENT_CERT 0
resolv-retry infinite
nobind
cipher AES-128-CBC
auth-user-pass auth.txt
comp-lzo adaptive
tun-mtu-extra 32
<ca>
-----BEGIN CERTIFICATE-----
YOUR_VPN_SERVER_CA_CERTIFICATE
-----END CERTIFICATE-----
</ca>
<tls-auth>
-----BEGIN OpenVPN Static key V1-----
YOUR_VPN_SERVER_STATIC_KEY
-----END OpenVPN Static key V1-----
</tls-auth>
key-direction 1
```
If you have certificate-based authentication, add a few more lines:
```
<key>
-----BEGIN PRIVATE KEY-----
YOUR_VPN_SERVER_PRIVATE_KEY
-----END PRIVATE KEY-----
</key>
<cert>
-----BEGIN CERTIFICATE-----
YOUR_VPN_SERVER_CERTIFICATE
-----END CERTIFICATE-----
</cert>
```
OpenVPN is a little different than a usual systemd service in that it's instantiated. Edit the main OpenVPN service configuration `/etc/systemd/system/multi-user.target.wants/openvpn.service`.
```

# This service is actually a systemd target,
# but we are using a service since targets cannot be reloaded.

[Unit]
Description=OpenVPN service
After=syslog.target network.target

[Service]
PrivateTmp=true
Type=forking
PIDFile=/var/run/openvpn/%i.pid
ExecStart=/usr/sbin/openvpn --daemon --writepid /var/run/openvpn/%i.pid --cd /etc/openvpn --config %i.conf

[Install]
WantedBy=multi-user.target
```
Enable the service, specifying the configuration you created earlier. Change `myserver` if you used something else earlier.
```
sudo systemctl enable openvpn@myserver.service
```
Reboot.
```
sudo reboot now
```
When your system comes back up, you should have a `tun0` interface with an IP address from your VPN server.
```
ifconfig tun0
```
You can check that interface is using your VPN as a gateway.
```
netstat -r
```