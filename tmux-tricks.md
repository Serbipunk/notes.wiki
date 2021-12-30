## change default dir

`Ctrl+b :`

`attach -c /ddd/eee`


## kill all sessions

`pkill -f tmux`

`tmux kill-session -a`

https://askubuntu.com/questions/868186/how-to-kill-all-tmux-sessions-or-at-least-multiple-sessions-from-the-cli

## sz

no solution

https://v2ex.com/t/379440

## resize when other session opened

`set-window-option -g aggressive-resize on`


## enable mouse

https://stackoverflow.com/questions/7798103/how-to-enable-scrolling-in-tmux-panels-with-mouse-wheel

`set -g mouse on`

`:setw -g mouse`

`setw -g mouse off`

mouse selection

https://superuser.com/questions/505737/tmux-any-way-to-enable-scrolling-but-not-selection

mouse mode copy:  shift

https://blog.jasonmeridth.com/posts/copying-text-with-mouse-in-tmux/

## rename

`ctrl + b, $`

https://superuser.com/questions/428016/how-do-i-rename-a-session-in-tmux