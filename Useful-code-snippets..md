Mount Owl on Emu
- `sudo mount -t cifs -o username=USERNAME //owl.fish.washington.edu/web ~/Documents/owl/`

Recursively change permissions of all subdirectories in a directory. 
- `find /path/to/base/dir -type d -exec chmod 755 {} +`

Copy files matching some pattern, including subdirectories
- `find src/ -type f -name "*.suffix" | xargs -i cp {} dst/`