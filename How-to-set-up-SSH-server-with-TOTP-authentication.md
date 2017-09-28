### HEY THIS IS IMPORTANT!
**Don't log out of your remote session until you're sure you have all the steps completed. Instead, open up a new terminal window to test login.**

1. Install Google Authenticator PAM.
```
sudo apt-get update
sudo apt-get install libpam-google-authenticator
```
1. Initialize the authenticator. See `google-authenticator -h` for what all the flags do.
```
google-authenticator -t -d -f -r 3 -R 30 -W
```
1. Copy down your secret key and scratch codes someplace safe.
1. Edit `/etc/pam.d/sshd`.
```
@include common-password
auth required pam_google_authenticator.so nullok # remove nullok if you want to require TOTP
@include common-auth # comment this out if you don't want to require a password 
```
1. Edit `/etc/ssh/sshd_config`.
```
ChallengeResponseAuthentication yes
AuthenticationMethods publickey,password publickey,keyboard-interactive
```
1. Restart SSH.
```
sudo systemctl restart sshd.service
```
1. Open up a new terminal window and login. You should now be prompted to provide a SSH key, enter a password, and enter a verification code.
1. Once you've logged in, remove `nullok` from the following line in `/etc/pam.d/sshd`.
```
auth required pam_google_authenticator.so
```
1. If you don't want to require password, remove the line `@include common-auth` from `/etc/pam.d/sshd`.
1. Restart SSH again to apply any changes.
```
sudo systemctl restart sshd.service
```
1. You should now be able to log in using your TOTP Authenticator!
1. If you ever need to change your authenticator, just run `google-authenticator -t -d -f -r 3 -R 30 -W` again and scan the QR or enter the secret into your TOTP authenticator. 
## References
https://www.digitalocean.com/community/tutorials/how-to-set-up-multi-factor-authentication-for-ssh-on-ubuntu-16-04
