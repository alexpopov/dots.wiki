While vim seems jam-packed with features, it's actually fairly small compared to the universe of plugins that are available for it.

There are half a dozen different plugin managers, but we're going to use [Vim-Plug](https://github.com/junegunn/vim-plug).
It's fairly well behaved, supports everything, and has nice customization features as you become a more advanced vim user.

To start, inside of our vim configuration folder (probably `~/.vim`) we're going to create a folder called `autoload`.
Next, we're going to download `plug.vim` and put it in that folder. From the official instructions:

```
curl -fLo ~/.vim/autoload/plug.vim --create-dirs \
    https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
```

Feel free to use `man` and [Explain Shell](https://explainshell.com) to figure out what exactly this does.

Now let's open up our vim config file and add the following anywhere.

```
call plug#begin()

call plug#end()
```

We won't get into the weeds with what all this means, but suffice it to say that we're calling new functions `begin` and `end` provided by `plug.vim` which we just downloaded and set to autoload on vim startup.

A good first plugin is one called [Nerd Commenter](https://github.com/preservim/nerdcommenter).
Installation instructions are provided by the plugin creator but the form will almost always be the same:

```
Plug 'preservim/nerdcommenter'
```

Anywhere between the `begin` and `end`.
Vim-Plug automatically assumes that the source will be github so `<user>/<repo>` is the standard way of looking up plugins.

Now we need to reload our vim configuration file. The easiest way to do so is to quit vim and relaunch it.
Afterwards, enter command mode and type `:PlugInstall`. This should open a split as Nerd Commenter is installed.

If we take a look at Nerd Commenter's README we'll find two pertinent subsections under "Usage": "Settings" and "Mappings".

## Configuration


"Settings" are typically handled by setting variables. These will change the behaviour of the plugin.

The first setting in the documentation is pretty self explanatory:

```
" Add spaces after comment delimiters by default
let g:NERDSpaceDelims = 1
```

Vim isn't particularly principled as a programming language, so a lot of the time you'll have to infer the types of things.
Here, the variable `g:NERDSpaceDelims` appears to be a boolean; 1 for True and 0 for False.
So if you want to change the behaviour to *not* insert spaces after comment markers you can change this value to be 0:

```
" Don't add spaces after comment delimiters by default
let g:NERDSpaceDelims = 0
```

This setting often won't take effect until a full reload, though sometimes `:source ~/.vimrc` will do the trick.

Popping down to the "Mappings" subsection, we see some unfamiliar syntax:

```
[count]<leader>cc
```

This has two componenets.
  1. The `count` is optional as evidenced by the square brackets. In theory we could comment out 2 or 3 lines by providing a number before doing the command.
  2. There is a `<leader>` key, following which pressing `cc` will be comment out the code.

Let's take a brief diversion to understand the `<leader>` key.

## Leader


When in Vim's normal mode, many of the letters do something magical, possibly in combinations with other keys.

Just in the top-left of the keyboard, `qwertyy` will start a macro named 'w', move to the end of the current word, replace the letter with `t`, and finally copy that to the clipboard. That's a lot!

I suspect just about every letter is bound to something, often with its uppercased variant, and in conjunction with the Ctrl key.
The leader key is your own special namespace of keyboard bindings. If you press your own `<leader>` key, any keys you press afterwards will be interpreted as your own custom bindings first, and then as vim builtin commands if they don't resolve to anything.

We can set the `<leader>` key to be `,` as follows:

```
let mapleader=","
```

Easy peasy. Just don't forget to reload your vim.

Other common choices for the `<leader>` key include `;` and `<space>`. It's your call.


-----------------

Now let's look back at Nerd Commenter and ignore [count] for a second:

```
<leader>cc
```

In our case this will be `,cc`.

Nerd Commenter provides two more bindings I use all the time:

```
[count]<leader>c<space>
# Toggles the comment state of the selected line(s).
# If the topmost selected line is commented, all selected lines are uncommented and vice versa.

[count]<leader>cu
# Uncomments the selected line(s)
```

Currently these bindings (without a count) will do a single line at a time. If we go into visual mode we can select as many lines as we want and then comment/uncomment those as we wish. 

### Namespaces

The Nerd Commenter plug does something quite intelligent: it namespaces all of its commands with the `c` key. Here's one way to think about a command like `<leader>cu`:

    1. You press `<leader>` any time you want your own bindings
    2. `c` has something to do with commenting
    3. In this context, `u` means "uncomment".

Now `<leader>cc` is easy to remember: "my bindings for **c**omments; **c**ommenting out code".

And `<space>` is just used for convenience to toggle the commenting. This is probably the behaviour closest to an IDE (often on `ctrl-/`)

As you add more plugins or your own commands, you can namespace them separately.
Maybe search-related commands will be prefixed with `<leader>s` while movement commands with `<leader>g`.
Make mnemonics out of them.

## More Plugins

Now the sky is the limit. A plugin exists for just about everything you could want.

There are [language-specific plugins](https://github.com/sheerun/vim-polyglot).
[Indentation plugins](https://github.com/Vimjas/vim-python-pep8-indent).
[Rainbow plugins](https://github.com/luochen1990/rainbow).
[Git integration plugins](https://github.com/airblade/vim-gitgutter).

I have plugins for [fuzzy-searching searching across the contents of open buffers, all files, or the current file](https://github.com/junegunn/fzf.vim).

And plugins for [jumping to any letter anywhere on the sreen with 4 or 5 key presses](https://github.com/easymotion/vim-easymotion).

Hell, there are plugins that provide a [full Python IDE experience with tab completion, go-to-definition, document outlines, and type-checking/linting](https://github.com/dense-analysis/ale).

Start small, supplementing vim only when it refuses to help (e.g. commenting). Gradually you will build your own set of must-have plugins and zip through files at the speed of your fingers. 
