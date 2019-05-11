## Mount SMB share on Ubuntu
Install `cifs-utils`.
```
sudo apt-get update
sudo apt-get install cifs-utils -y
```
Create a user group so you don't have to mount as root all the time. Change `user` to your username.
```
sudo groupadd samba
sudo adduser user samba
```
Give the `samba` group privileges to mount using `visudo`.
```
sudo visudo
```
Edit the "group" section.
```
## Members of the admin group may gain root privileges
%admin ALL=(ALL) ALL
%samba   ALL=(ALL) /bin/mount,/bin/umount,/sbin/mount.cifs,/sbin/umount.cifs
```
Create a mount point and mount that puppy! Change `samb_user` to your username on the server.
```
mkdir /mnt/myserver/myshare
sudo mount -t cifs //myserver_ip_address/myshare /mnt/myserver/myshare -o username=samb_user,noexec
```
It'll ask you for your Samba user password. Enter that and you're done!
```
ls /mnt/myserver/myshare
```
If you want to mount it at boot time, add a line to `/etc/fstab`:
```
//myserver/myshare /mnt/myserver/myshare cifs rw,soft,uid=1000,gid=1000,file_mode=0770,dir_mode=0770,credentials=/etc/samba/credentials.conf 0 0
```
Don't forget to add your SMB credentials to `/etc/samba/credentials.conf` and lock those permissions down:
```
username=me
password=P@ssw0rd!
```
```
chmod 600 /etc/samba/credentials.conf
```
## Troubleshooting
1. You might need to add `vers=2.0` to your options if the SMB server doesn't support v3.
2. If you're using a Pi, you might need to use `raspi-config` to set up `Wait for Network at Boot` option.