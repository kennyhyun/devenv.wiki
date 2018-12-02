You can run any linux binary compiled for x86_64,
but not for system programs like kenel modules, driver, and file system.

any program runs with bash progrma and if the bash process ends, the program also ends.
but you can any apps with bash headless, with script host, do if you run sshd with bash, headless, it works like a daemon.
You can see [details on launching sshd here](Setting-up-sshd)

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


## Using file system

The root file system is actually Windows file system.
But even if you want to use windows filesystem like c:/Users it can be accessed by mounted folder in /mnt/c/Users.


## Next

Wubuntu runs as an app in Windows.
But we can install sshd as a startup program
and using tmux, we can make the session non-stopping
so it would be quite like a unbuntu server.
Let's install sshd




## Links

https://tutorials.ubuntu.com/tutorial/tutorial-ubuntu-on-windows
