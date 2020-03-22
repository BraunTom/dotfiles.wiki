```
git clone --separate-git-dir=$HOME/.dotfiles https://github.com/BraunTom/dotfiles.git tmpdotfiles
rsync --recursive --verbose --exclude '.git' tmpdotfiles/ ~/
rm -r tmpdotfiles
```

Note: You have to manually replace ```~``` with the absolute path to your home directory