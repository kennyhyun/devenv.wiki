## Install node by nvm

nvm give you a separated node versions and global packages and you can easily switch between them

I like installing node by nvm

### install nvm

https://github.com/creationix/nvm#install-script

```
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.11/install.sh | bash
```

### set zsh to know about nvm

add following lines to the end of .zshrc

```
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm bash_completion
```

check `nvm list` after reconnecting ssh

```
➜  ~  nvm list
            N/A
node -> stable (-> N/A) (default)
iojs -> N/A (default)
nvm_list_aliases:23: no matches found: /home/kenny/.nvm/alias/lts/*
```

### install node

```
➜  ~ nvm install 8
Downloading and installing node v8.11.1...
Downloading https://nodejs.org/dist/v8.11.1/node-v8.11.1-linux-x64.tar.xz...
######################################################################## 100.0%
Computing checksum with sha256sum
Checksums matched!
Now using node v8.11.1 (npm v5.6.0)
Creating default alias: default -> 8 (-> v8.11.1)
➜  ~ node -v
v8.11.1
➜  ~
```


