> June 26 2017
## Bind Caps Lock key as Esc to work with Vim more efficiently

Create a file with the content:

```
! Swap caps lock and escape
remove Lock = Caps_Lock
keysym Escape = Caps_lock
keysym Caps_lock = Escape
add Lock = Caps_Lock
```
call it ".speedswapper". Then type in the terminal:
``` $ xmodmap ~/.speedswapper ```

> July 9 2017
## Show line number
Put this in `~/.vimrc` file

```set number```
