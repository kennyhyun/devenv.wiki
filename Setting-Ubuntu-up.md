## turn on WSL

1. Winkey + x and click `Windows PowerShell (Admin)` and run:

```
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
```

2. Restart your computer when prompted.

## Install Ubuntu

1. push Winkey once and type store and click `Microsoft Store`

2. search for Ubuntu

3. click `Get` to install

4. Once the download has completed, select `Launch`

## Setup a user for linux

put user name and password as prompted

## update apt

```
sudo apt update
```
```
sudo apt upgrade
```

You can access windows c drive in Ubuntu /mnt/c/

## Next

Wubuntu runs as an app in Windows.
But we can install sshd as a startup program
and using tmux, we can make the session non-stopping
so it would be quite like a unbuntu server.
Let's install sshd