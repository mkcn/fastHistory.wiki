#### user data folder

`$HOME/.local/share/fastHistory`

`$HOME/.local/share/fastHistory/fh_v1.db` (database file)

`$HOME/.local/share/fastHistory/fh.log` (log file)

#### code folder (pip3)
`$HOME/.local/lib/pythonX.Y/site-packages/fastHistory/` 

#### code folder (installer.sh)
`$HOME/.fastHistory/` 

#### bash (zsh) hook in `$HOME/.bashrc` (`$HOME/.zshrc`)
```
...
source "/home/USER/.local/lib/pythonX.Y/site-packages/fastHistory/bash/f.sh"
```