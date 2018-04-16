Windows 10 + Linux WSL

- Setting WSL
- [vim8](https://github.com/kennyhyun/devenv/wiki/vim)
  - syntastic
  - ~~you complete me~~ deoplete
  - vim-plug
  - ctags
  - typescript
  - es6

- tmux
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
  - create/edit `~/.tmux.conf` and in tmux `^b:so ~/.tmux.conf`

