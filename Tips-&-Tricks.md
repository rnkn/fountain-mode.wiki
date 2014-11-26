Basic Text Editing
------------------

It's worthwhile reading Emacs manual section [Basic Editing Commands][].
Here are a few useful key-bindings:

- `M-c` to capitalize word
- `M-l` to downcase word
- `M-u` to upcase word
- `M-(` to insert double parentheses (e.g. good for inserting in dialog)
- `M-)` to move point past parentheses and insert newline
- `M-{` and `M-}` to navigate by paragraph
- `M-=` to count words in region (`C-x h` to mark the accessible buffer
  first)
- `M-/` to autocomplete (`dabbrev`)
- `M-<` to jump to beginning of buffer (add a numeric prefix to jump to
  a percentage through the buffer, e.g. `C-u 7 M-<` to jump to 70%)

[basic editing commands]: https://www.gnu.org/software/emacs/manual/html_node/emacs/Basic.html "GNU Emacs Manual"

Working with Regions
--------------------

To focus on only a selected region of a screenplay, select the scene/s
and use `C-x n n` to narrow to that region. `C-x n w` will widen the
region again.

The same applies if you want to only export a region of your screenplay.
You can also set `fountain-export-include-title-page` to `nil` to omit a
title page.

Set Hooks
---------

You can now add hooks via Customize. The default hook is
`turn-on-visual-line-mode`, which will wrap lines at word boundaries.

Change the fountain-scene-heading Face
--------------------------------------

On the default level of syntax highlighting (2), scene headings are
highlighted in `font-lock-function-name-face`. It will probably make for
a nicer writing experience if you just make it bold or underlined.

    M-x customize-face RET fountain-scene-heading

Use Olivetti
------------

[Olivetti][] is a minor mode I created for a nice writing environment.
You set a desired text body width to automatically resize window margins
to keep the text comfortably in the middle of the window. Also,
optionally hide the mode-line. Install Olivetti with:

    M-x package-install RET olivetii

You can turn on Olivetti every time you start Fountain Mode by adding
the hook `turn-on-olivetti-mode`, in which case you can remove the
default `turn-on-visual-line-mode` since Olivetti does this.

This functionality was initially built in to Fountain Mode, but I found
it useful in other modes, hence Olivetti was born!

[olivetti]: https://github.com/rnkn/olivetti "Olivetti"

Use Multiple Windows
--------------------

Emacs is relatively unique in its abilty to have multiple windows open
at separate parts of a file (and how easy this is). Just split the frame
horizontally with `C-x 2` or vertically with `C-x 3`.

Use Vi Mode
-----------

If most of the time you spend writing a screenplay is rereading it
then you will want to navigate easily. This is where Vim beats Emacs.
Bind `vi-mode` to something simple, like `ESC ESC`:

    (gloabl-set-key (kbd "ESC ESC") 'vi-mode)

Use Version Control
-------------------

The way I work is to start a screenplay as a single `.fountain` file in
its own `git` repository:

    ~/Git/Koreatown/Koreatown.fountain

I commit with each major change or pass on the script, and tag the
history when I share with someone, so I can always reference exactly
what they read.
