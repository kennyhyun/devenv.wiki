## Install ssh client

I like Kitty rather than putty

use your best terminal

https://www.putty.org/

http://www.9bis.net/kitty/


### try login

connect to localhost:2222

Don't forget we have set the port as `2222`

If it fails, make sure sshd is running

If it goes well, try reboot and do the same to make sure sshd has automatically started up

## install zsh and ohmyzsh


## setup tmux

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

