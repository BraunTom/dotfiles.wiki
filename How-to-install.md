```
git clone --separate-git-dir=~/.dotfiles https://github.com/anandpiyer/.dotfiles.git tmpdotfiles
rsync --recursive --verbose --exclude '.git' tmpdotfiles/ ~/
rm -r tmpdotfiles
```