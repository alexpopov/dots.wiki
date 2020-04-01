# Buffers

Before we start, trust me and add `set hidden` to your vimrc.

-------------

A feature that is complementary to splits is buffers. When you split in vim and view the file at two different points, you're really looking at a single representation of it.
That is to say, if you edit in one pane,You instantly see the changes in the other one, even before saving. This is because splits are like windows into a single buffer; each buffer represents a file currently loaded into memory.

Every file you open gets its own buffer. You can **edit** a file with the `:edit` command, or just `:e` for short:

```
:e some_new_file.py
```

Your current view will be replaced with the contents of that file. Where has your previous file gone?
Nowhere, it's still there, it's just hidden right now—remember `set hidden`? We can view all buffers with the `:ls` command.

You may see something like this:

```
:ls
  1  a   "some_new_file.py"             line 1
  3  h   "previous_file"                line 15
  8 %a + "/tmp/buffers.md"              line 19
```

You can read all about the mystical markings used via `:help ls`, but for now suffice it to say
that each buffer has a number, whether it's hidden or not, whether it has unsaved changes, its name, and the line number.

You can now jump to a buffer by entering either its name or number after `:b`. In practice you can often get away with just the first few letters of the filename and tab completion.

There are two handy things to note here:

You can use `:e #` to jump back to your last used buffer. If you only jump to a buffer for a little while and don't move much, you can use <C-o> to get back to where you were before jumping too. This can be handy if you went from buffer A -> B -> C and want to get back to A; you can just spam out a couple <C-o> to get back, and <C-i> if you go too far.

This is pretty much it for this one. Buffers are good to keep in mind and they provide an easy way to have far more files open than you have room for splits, while still having an easy way to recall them.