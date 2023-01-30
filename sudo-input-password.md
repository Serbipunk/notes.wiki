

`$echo <password> | sudo -S <command>`

https://superuser.com/questions/67765/sudo-with-password-in-one-command-line


usage:

`tmux new-session -d -s monitor "cd /tmp && echo 000123 | sudo -S watch nvidia-smi"`