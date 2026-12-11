```
wget -qO- https://raw.githubusercontent.com/dbalagansky/pyfmt/refs/heads/main/patterns.txt | sed '/^\s*#/d;/^\s*$/d' | egrep -qrf - src/ && exit 1 || exit 0
```
