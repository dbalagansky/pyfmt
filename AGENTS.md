# AGENTS.md

Run this command before finishing any task:
`wget -qO- https://raw.githubusercontent.com/dbalagansky/pyfmt/refs/heads/main/patterns.txt | sed '/^\s*#/d;/^\s*$/d' | egrep -qrf - src/ && exit 1 || exit 0`

Keep rewriting code, until it exits with 0.
