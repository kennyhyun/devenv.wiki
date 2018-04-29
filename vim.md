  - ~~you complete me~~ deoplete
  - vim-plug
  - ctags
  - typescript
  - es6

## vim 8

```sh
sudo add-apt-repository ppa:jonathonf/vim
sudo apt update
sudo apt install vim
```

### vim plug

https://github.com/junegunn/vim-plug

```
curl -fLo ~/.vim/autoload/plug.vim --create-dirs \
    https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
```

### .vimrc

```vim
set encoding=utf-8
set expandtab tabstop=2 shiftwidth=2 smarttab

syntax enable


" Specify a directory for plugins
" - For Neovim: ~/.local/share/nvim/plugged
" - Avoid using standard Vim directory names like 'plugin'
call plug#begin('~/.vim/plugged')

Plug 'vim-syntastic/syntastic' " syntastic

" deoplete
if has('nvim')
  Plug 'Shougo/deoplete.nvim', { 'do': ':UpdateRemotePlugins' }
else
  Plug 'Shougo/deoplete.nvim'
  Plug 'roxma/nvim-yarp'
  Plug 'roxma/vim-hug-neovim-rpc'
endif
let g:deoplete#enable_at_startup = 1


" Initialize plugin system
call plug#end()





set tags=./tags,../tags,../../tags,../../../tags,tags;$HOME
let python_highlight_all=1

set backupdir=~/.vim/.backup//,../.backup,.,/tmp
set background=dark
"let g:solarized_termcolors=256
"colorscheme solarized8_dark "solarized
colorscheme solarized
set laststatus=2
au BufRead,BufNewFile *.ts,*.tsx    set filetype=typescript
au BufRead,BufNewFile *.coffee    set filetype=coffee
set nocompatible              " be iMproved, required
filetype off                  " required

```

#### plugins

- https://github.com/vim-syntastic/syntastic
  gives autoindent and so on
- https://github.com/Shougo/deoplete.nvim
  gives autocomplete