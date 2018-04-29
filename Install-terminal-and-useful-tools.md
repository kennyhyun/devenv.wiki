## Install ssh client

I like Kitty rather than putty

use your best terminal

https://www.putty.org/

http://www.9bis.net/kitty/


### Try login

connect to localhost:2222

Don't forget we have set the port as `2222`

If it fails, make sure sshd is running

If it goes well, try reboot and do the same to make sure sshd has automatically started up


## Install zsh and ohmyzsh

ohmyzsh just makes your life easier

https://github.com/robbyrussell/oh-my-zsh/wiki/Installing-ZSH


### install zsh by apt

```
sudo apt install zsh
```

### make default

```
chsh -s $(which zsh)
```

try reconnect to see zsh is active

(choose 0 if you see some questions for now)

### install ohmyzsh

```
sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"
```




## Setup tmux

tmux is very useful
you can launch a development server in the session
and it continues to work even if you close the ssh connection.

you can reconnect the session by `tmux a`. `a` means attach.

I recommend override keys

Create/edit `~/.tmux.conf` as following and if you already started tmux `^b:so ~/.tmux.conf`


- override prefix from b to a
```
  unbind C-b
  set -g prefix C-a
  bind C-a send-prefix
```

- add shortcut to switch window
```
  bind -n S-Left  previous-window
  bind -n S-Right next-window
```

### script example

You can write a script to bootstrap your dev environment
so that you can open multiple locations and windows in the tmux

```
#!/bin/bash

SESSIONNAME="mydevenv"
tmux has-session -t $SESSIONNAME &> /dev/null

if [ $? != 0 ];then
    tmux new-session -s $SESSIONNAME -d
    tmux send-keys -t $SESSIONNAME "cd /home/xxxx/Projects/sample" C-m
    tmux send-keys -t $SESSIONNAME "nvm use --delete-prefix v8.9.4" C-m
    tmux new-window -t $SESSIONNAME \; send-keys "cd /home/xxxx/Projects/sample/imports" Enter "nvm use --delete-prefix v8.9.4" Enter
    tmux new-window -t $SESSIONNAME \; send-keys "cd /home/xxxx/Projects/sample/src" Enter "nvm use --delete-prefix v8.9.4" Enter
    tmux new-window -t $SESSIONNAME \; send-keys "nvm use --delete-prefix v8.9.4" Enter
fi

tmux attach -t $SESSIONNAME

```


### Find more about tmux

https://gist.github.com/MohamedAlaa/2961058


