

```
[alias]
  dw = diff -w
  co = checkout
  ci = commit
  st = status
  br = branch
  hist = log --pretty=format:\"%h %ad | %s%d [%an]\" --graph --date=short
  type = cat-file -t
  dump = cat-file -p

  tree = log --graph --decorate --oneline --date=short            # tree view, similar to hist
  from = "!f() { git fetch && git rebase origin/master; }; f"     # fetch, rebase to, origin master
  colm = "!f() { git co master && git pull origin master; }; f"   # co to latest master

```