## Find

So you can move around your immediate area. Good job! Now let's find exactly what we're looking for. 

While in Normal Mode, you can type `/` to start doing a regular expression search. 
At its most basic, after you type `/` you can type a string you want to find and then hit enter to jump there. 

Now you can hit `n` to go to the **next** match. How do we go to a previous match? Well, vim seems to mix its input metaphors occasionally, so in this case we do the opposite by pressing Shift. That is, `n` is next and `Shift-n` is the opposite. 

This basic search method isn't great: if you type something that matches nothing, you won't find out until after you hit enter. To fix this, we type `:set is` for "Incremental Search". From now on, searches will update as we type them. If as we type our search stops yielding results, we'll know it's either not here or we misspelled it. We can save this behavior by putting it into our `.vimrc` or `init.vim`:

```
set incsearch  " incremental search
```

Let's step it up a notch further by adding two more options to our config file:

```
set ignorecase " ignores case
set smartcase  " lowercase searches will match all 
```

Combined, these two options have some desirable properties:
  - if we type all lowercase, it'll match _any_ case, e.g. `lower` will match `lower`, `Lower` and `LOWER`. 
  - if include a capital it'll treat the whole string as depending on case, so that `loWer` will only match `loWer`. 

This is handy when searching camel-cased codebases because we can save ourselves some mistakes by just typing `xmlst` since we can't remember if Java prefers acronyms to be capitalized (`XMLStream`) or treated as a single word (`XmlStream`)—it's the latter by the way. 

If we ever do want to search for an explicitly lower-case string, we can preface our search with `\C`, e.g. `/\Cxml` will only match `xml` and not `Xml`. Why `\C`? This actually follows the same convention as moving between next and previous matches: `\c` makes a search case-insensitive, so the capitalized (shifted?) version does the opposite. 

## Regex 

But why the backslash? As you may already know, backslashes are used to "escape" metasymbols. For example, if we think of strings as being delimited by quotes `"`, how would we write a string that contained a quote? Almost always, as following `"\"To be, or not to be...\", he said to himself"`. 

Well, similarly we can imbue characters with special properties, such as the `c` above. Usually, the letter `c` is unassuming, but with a backslash it becomes metadata about our search. 

These special search strings are called [regular expressions](https://en.wikipedia.org/wiki/Regular_expression) (regex for short).  There is a mathematical definition of what a regex is, but most tools permit a looser but more powerful form, which is the one we'll be using. There are also different flavors of regex. Vim has its own flavor. [It can get really complicated](http://vimregex.com).

Here are the basics: 
`*` matches 0 or more of something 