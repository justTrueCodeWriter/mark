# Script
```bash
title=$(curl -s $1 | grep -oP '(?<=<title>).*?(?=</title>)')
echo "[title:${title}]" $1 >> ~/.symlinks/web-bookmarks
```
## Requirements
- curl
- grep

> NOTE: you can change path `~/.symlinks/web-bookmarks` to your preferred, but I just prefer to use symlinks for my syncable endpoints
# Unix
I prefer to place this script in `~/.local/bin/mark`
# Termux
Termux support default action for url opening so you can put this script in `~/bin/termux-url-opener` and when you want to share some link you can call termux action and this link will be saved by file path automatically just like you used default browser bookmarking functions but with option to use any file sync service

>NOTE: I also prefer to add `<tag>` for the bookmark to jump by tags in the file
