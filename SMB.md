## Mount SMB share on Ubuntu
Install `cifs-utils`.
```
sudo apt-get install cifs-utils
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