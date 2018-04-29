## install sshd to Ubuntu

### uninstall existing sshd and install new with apt as a service

```
sudo apt remove openssh-server
sudo apt install openssh-server
```

### change sshd port and etc

Edit the `/etc/ssh/sshd_config` with `sudo` as the following

Change `Port` to `2222` (or any other port above 1000)
Change `UsePrivilegeSeparation` to `no`
Change `PasswordAuthentication` to `yes`. This can be changed back to no if ssh keys are setup.

save and quit

### Restart sshd

```
sudo service ssh --full-restart
```

#```
#sudo service ssh start
#```

### configure the ssh server to start without requiring password

this will show you up the file editor

```
sudo visudo
```

add this line to the end of the file

```
%sudo ALL=NOPASSWD: /usr/sbin/sshd
```

save and quit


## make sshd starting as a startup app in Windows

### create a vbs script

open notepad by Winkey + R and type notepad

copy following line

```
C:\Windows\System32\bash.exe -c "sudo /usr/sbin/sshd -D"
```

save it to \Users\xxx\sshd.bat where xxx is your windows user



### register it as a startup program

1. Winkey + r and type `shell:startup` to open Startup programs folder

2. copy the vbs file into the folder
