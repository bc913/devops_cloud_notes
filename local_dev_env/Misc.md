# Misc


## Font setup for terminal and terminal tools

1. Download and Extract Hack font
```bash
mkdir -p ~/.local/share/fonts/HackNerdFont
wget -P /tmp https://github.com
unzip /tmp/Hack.zip -d ~/.local/share/fonts/HackNerdFont
rm /tmp/Hack.zip
```

2. Rebuild font cache
```bash
fc-cache -fv
```

3. Verify and Select the font
```bash

fc-list | grep -i "Hack"
```


## MAnaging dotfiles
- Consider using [`chezmoi`](https://www.chezmoi.io/) and syncing your dotfiles with VM