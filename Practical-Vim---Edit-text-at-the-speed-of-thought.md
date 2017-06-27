> Before June 26 2017
  * `>G` increases 1 indentation
  * `A` squashes `$a` into a single keystroke: to the end of the line then switch to `INSERT MODE`
  * `C` squashes `c$`
  * `s` squashes `cl`: clear the letter then switch to INSERT MODE
  * `S` squashes `^C`: go to the head of the line, clear the line then switch to INSERT MODE 
  * `I` squashes `^i`: go to the head of the line, switch to INSERT MODE
  * `o` squashes `A<CR>`
  * `O` squashes `ko`: go to the upper line, insert an empty line then switch to INSERT MODE
  * `;` repeats last `f/F{char}` command
  * `,` reverse of `;`
  * `t{char}` like `f{char}` but the cursor stands before the matched character
  * `*` perform a search for the word under the cursor
  * `daw` delete the word where the cursor stands in, `aw` is the text object for selecting current word
  * `w` moves the cursor to the first character of a word
  * `b` is `w` in reversed direction
  * `<C-a>` increases the nearest ahead number by 1(default)
  * `<C-x>` same as `<C-a>` but with substraction
  * `dap` delete an entire paragraph, `p`-`{motion}` is for paragraph
  * `gU{motion}` uppercase - `gUU` short for uppercase a line
  * `gu{motion}` downcase -`guu` short for downcase a line
  * `g~{motion}` reverse the case - `g~~` reverse case of a line
  * when an operator command is invoked (with no motion), it acts upon the current line
  * `==` autoindent
  * `<C-o>` switch to Insert Normal mode
  * `<C-h>` delete back one character
  * `<C-w>` delete back one word
  * `<C-u>` delete to start of line
  * `t{char}` motion - till character
* `<C-r>{num}` - in INSERT MODE - paste the register{num}
