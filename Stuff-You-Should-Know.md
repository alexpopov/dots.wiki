This will mostly be an unorganized collection of things that will make vim slightly better and more efficient to use.

The reason I like to switch terminals to use a "block" instead of a "line" is to show where I am is because it makes more sense in the context of vim;
let's see what I mean.

We know that `i` enters **Insert Mode** at the cursor. With a block cursor this means it'll be on the left side of the block.

Conversely, `a` will enter Insert Mode **after** the current letter. With a line cursor this is a little jarring but with a block it's
easy to see that we just start editing on the right side of the block.

This idea of `i` going left and `a` going right also works when we capitalize them, but it becomes line-based:

  - `I` will **insert** at the start of the current line.
  - `A` will **append** to the current line.

Both are handy because they save us from having to use movement commands.
Speaking of movement commands:

  - `$` moves to the end of a line; this symbol also means "end" in regex
  - `^` moves to the start of a line, on a non-whitespace character; similar in regex
  - `0` goes to the very first character of the line, even if it's whitespace

Because these are movement commands they work with many other text manipulation commands:

  - `v` selects text in **visual mode**. Combined with e.g. `$` it will select to the end of the line
  - `c` will **change** text. Though usually used with word motions/objects it can also work with e.g. `^`
  - `d` **deletes** (but really cuts) text. Although we could do something like `d$` to delete to the end of the line, there is a handy shortcut instead:
  - `D` will **cut** to the end of the line

`d` works really well with numbers, where it becomes a line-based cut. I don't know why, but it looks kinda weird:

  - `d2d` will cut two lines
  - `d5d` will cut five lines
  - `dd` will cut the entirety of the current line

Do not underestimate the usefulness of `dd`. Half of refactoring is just moving lines around, which I usually do with `dd` and `p`.

Speaking of `p` and **pasting**...

Using our usual text motions we can **yank** text with `y`; this is basically "copy".
It's really handy with visual selection, especially `V` which does line-based selection.

`y` has all the same logic as `d` with respect to being a line-based operation that can accept numbers

  - `y2y` will yank this line and the next one
  - `yy` will yank the current line; so will `Y`
  - `p` pastes the contents of the default register.
  - `P` pastes before the cursor. This is great for pasting lines above the current line
  - `"{char}` accesses a register.
  - `"{char}p` will paste the thing in register `{char}`
  - `"{char}y` will yank the current selection into register `{char}`.
  - specifying registers is awkward so I don't use them except when doing a tedious refactor

But let's back up to simple editing commands again:

  - `x` will delete the character under the cursor and move forward; stays in normal mode
  - `X` will delete the character before the cursor, basically like backspace in normal programs
  - `s` will start **substituting** at the current character; basically `xi`
  - `S` will start **substituting** the entire line; it deletes the whole line and starts insertion mode where the first non-whitespace character was
  - `c` changes text, as we know. The most common uses are `ciw` and `caw`. Go read the article on that one, it's a must-know
  - `C` will delete to the end of the line and enter insertion mode, basically `d$i` or `c$`
  - `o` is amazing, it **opens** a new line under the current one and enters insertion mode
  - `O` **opens** a new line above and enters insertion mode
  - `r` will **replace** the character under the cursor without leaving normal mode; handy for typos
  - `R` kind of niche mode where you replace multiple characters in a row as you type.

Some handy movement commands:
  - `f` will **find** the next character on the line matching what you specify, e.g. `f,` will find the next comma
  - `F` will **find** but backwards
  - `t` will jump **to** just before a specified character, e.g. `t)` will stop right before the next close-paren on the line
  - `T` jumps **to** a letter backwards,
  - `;` will jump to the next previously-searched character on this line, works with these four commands
  - `,` reverse of `;`

Why do we care about `f` and `t` when arrows or `hjkl` are faster?
Because Vim is beautiful damn it, and we can combine these with everything else we know from every time I've mentioned "motions":

  - `ct,` will "change text up to the first comma", deleting everything until the comma and entering insertion mode right before it. Why is this useful? Refactoring a single argument or paremeter in a function.
  - `df.` will "delete up to and including the next period"; useful for deleting part method/accessor chains like  `x.foo().bar().zoop_zoop()`
  - `yf)` will "yank everything up-to-and-including the closing paren", which is nice for copy-pasting e.g. parameter lists
  - `vfg;;` "visually select everything until g" and then move to the next "g" and then the "g" after that.

Other handy stuff:

  - `gg` will go to the top of the file
  - `G` will go to the bottom
  - `{number}G` will go to that line number. Can also just use `:{number}` as a command that does the same.
  - these are motions so `ggdG` will go to the top and cut everything to the bottom
  - `=` tries to indent things correctly, so `gg=G` will re-indent the whole file. We can also indent small portions using visual mode

Speaking of indenting:
  - we can use `<` and `>` to mmanually indent and outdent(?) lines
  - `>>` will indent the current line one level
  - often we will visually select text and then specify a certain number of indention levels, e.g. `3<`
  - the period key (somewhat arbitrarily) repeats commands, so if we use `>>` to indent a line, we can indent further by just pressing `.`

And some arbitrary concluding commands:
  - `~` changes the case of the currently-selected letter; great for typos
  - `zt` moves the screen so that your cursor is at the top
  - `zb` moves the screen so that cursor is bottom
  - `zz` centers it
  - `L` jumps to the last **visible** line on screen
  - `M` jumps to the middle line of the screen
  - `<C-o>` jumps "out" (back) after performing an arbitrarily large movement (like `gg` or `L`)
  - `<C-i>` jumps "in" (opposite of back?) undoing a `<C-o>`
  - `-` jumps to the first character of the last line
  - `+` jumps to the first character of the next line




