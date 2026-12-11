To use `pyfmt` do this (CI version):
```
wget -qO- https://raw.githubusercontent.com/dbalagansky/pyfmt/refs/heads/main/patterns.txt | sed '/^\s*#/d;/^\s*$/d' | egrep -qrf - src/ && exit 1 || exit 0
```

For new Python projects you can use typing.py like this:
```
wget -q https://raw.githubusercontent.com/dbalagansky/pyfmt/refs/heads/main/typing.py
```
