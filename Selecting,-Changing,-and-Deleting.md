So you know how to move more efficiently across your code, but we do a lot more than just append text and move across it.
A large portion of our day-to-day work involves editing code.

### Selecting _Visually_

Suppose we have the following text:

```
for neighbour in graph.get_vertex_neighbours(current):
```

We know that we can move through this line on a word-wise basis, based on how vim thinks of words.
Well we can do the same thing in visual mode.

Now, if you weren't aware, visual mode is just vim's terminology for selecting text.
We can enter visual mode by pressing `v` and then using any movement options we know.
This includes the tried-and-true `hjkl`, as well as the new word motions we learned.

Suppose we start on the first letter of `graph`:

```
for neighbour in graph.get_vertex_neighbours(current):
                 ^
```

We could then enter visual mode with `v` and move to the **end** of `graph` by pressing `e`.


```
for neighbour in graph.get_vertex_neighbours(current):
                 ~~~~~
```

Great! We've selected the word `graph`; now we can do all sorts of things, many of which we'll learn in the future,
such as search for other uses of it, upper-case it, change it, or in more advanced setups, possibly even find out its type and jump to its definition.

But for now we'll just delete it.

No, not with the backspace key, and not with the delete key (though at least one of those should actually work), but by pressing the `d` key.

Great, now there's no more `graph`. We could now enter insertion mode and insert a different name, such as `tree`, resulting in:


```
for neighbour in tree.get_vertex_neighbours(current):
```

This process of deleting and inserting is a common one: it's one of _changing_ text.
Luckily for us, vim has a shortcut: we can press `c` to **change** text.

So if we go back to the start of `graph` and select the whole word:


```
for neighbour in graph.get_vertex_neighbours(current):
                 ~~~~~
```

We could just press `c` and instantly start typing its replacement.

Consider the case where we wanted to rename the entirety of what's being iterated over.
We could select all of it by just pressing `E` instead of `e` to go to the end of this chunk of text until the next whitespace (which is the end of the line) and hit `c` to start editing.


```
for neighbour in graph.get_vertex_neighbours(current):
                 ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
```

### Words, words, words (again)

But suppose we weren't at the start of `graph`---suppose we were in the middle.
We could hit `b` to go to the start, `v` to start selecting and then `e` to go to the end, but there is (of course) a better way.
Let's talk about _text-objects_ and _object-selects_.

We know that vim has a concept of "words", so why can't we just select an entire word, regardless of where in its bounds we are?
Well, as it turns out, we can.

Suppose we were in the middle of `graph`:


```
for neighbour in graph.get_vertex_neighbours(current):
                   ^
```

We can select the _inner_ word, by modifying the selection with `i`.
So we press `v` to go into visual selection mode, then press `iw` to select just the "inner word" `graph`.


```
for neighbour in graph.get_vertex_neighbours(current):
                 ~~~~~
```

We can now operate on the selection as we want, e.g. using `c` or `d` or `~` (try it out).

The other modifier we can apply is `a`, which really just stands for "a". `aw` is thus "a word" and `iw` is "inner word".
`aw` represents the word and _surrounding whitespace_.
The exact logic of which whitespace and how much is selected is complicated to explain but natural to use in practice.
Take the following example:

```
for neighbour in graph.get_vertex_neighbours(current):
         ^
```

The "inner word" would just be neighbour with no whitespace. `viw`


```
for neighbour in graph.get_vertex_neighbours(current):
    ~~~~~~~~~
```

Whereas "a word" would include the space after. `vaw`:

```
for neighbour in graph.get_vertex_neighbours(current):
    ~~~~~~~~~~

```

While the distinction may seem arbitrary, consider what happens if we then delete either of these selections.
`viwd` will delete just `neighbour`, leaving the spaces on either side intact, yielding a double space.
Meanwhile, `vawd` will also select and delete a space. Which is probably the behaviour we want.
However, if we were changing `neighbour` to `friend` we would want to preserve whitespace to not have to retype it. Thus `viwc` is our friend. 

In general, I end up mostly using `iw` "inner word" when editing text, but it's worth it to know about `aw` for when you'll need it.

------

Vim, much like programming, is all about composability. Let's apply what we learned last lesson in this one.
Suppose we were somewhere in `graph.get_vertex_neighbours` and we just wanted to delete the whole expression and replace it with a variable.

Well, we learned that there was a distinction between "words" and "WORDS", and you bet your ass this distinction also works with `i` and `a`.


```
for neighbour in graph.get_vertex_neighbours(current):
                            ^
```

We can enter visual selection mode and select the "inner WORD" to get the entire white-space delimited chunk. `viW`

```
for neighbour in graph.get_vertex_neighbours(current):
                 ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
```

And now we can hit `c` to change it and instantly enter edit mode.
The same thing will work with `a`; it'll just hook on a whitespace as well. `vaW`

```
for neighbour in graph.get_vertex_neighbours(current):
                ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
```

### Moving Past Selection

This may seem like it's going on forever, but I swear this part isn't worth its own lesson.

We keep doing things in visual select mode---and that is a good place to start learning about text objects and motions.
But we can actually cut `v` out entirely.

Let me describe an action we may want to do: "go to graph and change it to tree"

Let's formalize this a bit:

"go to `graph` and **change** the **inner word** to `tree`"

We will cover ways of getting to graph in the future, but once we're anywhere inside we can just:

`c`hange `i`nner `w`ord to `tree`.

To go from

```
for neighbour in graph.get_vertex_neighbours(current):
                   ^
```
to
```
for neighbour in tree.get_vertex_neighbours(current):
                    ^
```

That's right, commands like `c` and `d` (and `v` if you think about it) need an argument to operate on.
If there is no obvious argument, the commands will wait until an unambiguous one is supplied, e.g. a motion or text object.

So when we press `c` it waits to figure out what needs to be changed.
We when supply it with the argument, e.g. `iw` to delete the inner word and enter insertion mode.

This cuts out an entire keystroke from one of the most common editing operations we perform.
You can whip around a document such as this one, throwing out `daw` and `ciw` as you please, without having to manually select the entire word and associated whitespace from start to finish.

Think about it:

  - fixing typos
  - renaming functions
  - removing redundant words in doc strings
  - factoring out entire expressions (with a few extra commands)

All of these are handled by `c`/`d` and `i`/`a` and `w`/`W`.
These are basically the double-click of the Vim world, with extra white-space control and no reason to leave the keyboard. 