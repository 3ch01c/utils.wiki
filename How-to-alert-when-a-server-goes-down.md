These instructions are for Raspbian.

Install `mailutils`:
```
sudo apt-get install ssmtp mailutils -y
```
Edit config at `/etc/ssmtp/ssmtp.conf`:
```
root=postmaster
mailhub=smtp.gmail.com:587
hostname=raspberrypi
AuthUser=AGmailUserName@gmail.com
AuthPass=TheGmailPassword
FromLineOverride=YES
UseSTARTTLS=YES
```
Here's a script for alerting if a server doesn't respond to pings:
```
#!/bin/bash
myHost=$1
count=$(ping -c 4 $myHost | grep -i -o -E "[0-9]+ received" | awk -F' ' '{ print $1 }')
echo $count
if [ $count -eq 0 ]; then
  echo "THEY KILLED $myHost! THOSE BASTARDS!" | mail -s "ZOMG ALERT" somebody@example.com
else
  echo "$myHost IS ALIVE! IT'S ALIVE!" | mail -s "ZOMG ALERT" somebody@example.com
fi
```
Usage: `pingtest.sh example.com`

If you're using a Gmail account to send mail, you need to [allow less secure apps](https://myaccount.google.com/lesssecureapps). I don't recommend using your primary Gmail account, but making a service account for this script.

If you want that to run on an hourly schedule, copy that script to `/etc/cron.hourly`.