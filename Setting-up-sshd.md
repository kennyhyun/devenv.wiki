## Install sshd to Ubuntu

### Uninstall existing sshd and install new with apt

```
sudo apt update
```

```
sudo apt remove openssh-server
```

```
sudo apt install openssh-server
```

### Change sshd port and etc

Edit the `/etc/ssh/sshd_config` with `sudo` as the following

Change `Port` to `2222` (or any other port above 1000)

Change `UsePrivilegeSeparation` to `no` ; this should not be done in ubuntu 1804

Change `PasswordAuthentication` to `yes`. This can be changed back to no if ssh keys are setup.

save and quit

for ubuntu1804, `sudo mkdir /run/sshd` is required

### Check sshd restarts

```
$ sudo apt remove openssh-server
 * Stopping OpenBSD Secure Shell server sshd                   [ OK ]
 * Starting OpenBSD Secure Shell server sshd                   [ OK ]
$
```

All good! but as soon as you close the ubuntu terminal, sshd will be also stopped.
We will work around this by running sshd as a startup program in Windows

### Configure the ssh server to start without requiring password

this will show you up the file editor

```
sudo visudo
```

add this line to the end of the file

```
%sudo ALL=NOPASSWD: /usr/sbin/sshd
```

save and quit


## Make sshd starting as a startup app in Windows


### Create a vbs script

open notepad by Winkey + R and type notepad

copy following line

```
C:\Windows\System32\bash.exe -c "sudo /usr/sbin/sshd -D"
```

save it to `\Users\xxx\sshd.bat` where `xxx` is your windows user

open new notepad and paste

```
Set WinScriptHost = CreateObject("WScript.Shell")
WinScriptHost.Run Chr(34) & "C:\Users\xxx\sshd.bat" & Chr(34), 0
Set WinScriptHost = Nothing
```

don't forget to change `xxx` to the windows user

save it to `\Users\xxx\sshd.vbs`

### Register it as a startup program

1. Winkey + R and type `shell:startup` to open Startup programs folder

2. move or copy the vbs file into the folder


### start the server

Double click `sshd.vbs` in the Startup programs folder

## Next

Let's try [login to sshd](Install-terminal-and-useful-tools)