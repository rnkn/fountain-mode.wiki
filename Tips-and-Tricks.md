Basic Text Editing
------------------

It's worthwhile reading Emacs manual section [Basic Editing Commands][].
Here are a few useful key-bindings:

- <kbd>M-c</kbd> to capitalize word
- <kbd>M-l</kbd> to downcase word
- <kbd>M-u</kbd> to upcase word
- <kbd>M-(</kbd> to insert double parentheses (e.g. good for inserting in dialogue)
- <kbd>M-)</kbd> to move point past parentheses and insert newline
- <kbd>M-a</kbd> and <kbd>M-e</kbd> to navigate by sentence
- <kbd>M-{</kbd> and <kbd>M-}</kbd> to navigate by paragraph
- <kbd>C-x DEL</kbd> to backward kill sentence
- <kbd>M-=</kbd> to count words in region (<kbd>C-x h</kbd> to mark the accessible buffer
  first)
- <kbd>M-/</kbd> to autocomplete (`dabbrev`)
- <kbd>M-<</kbd> to jump to beginning of buffer (add a numeric prefix to jump to
  a percentage through the buffer, e.g. <kbd>C-u 7 M-<</kbd> to jump to 70%)

[basic editing commands]: https://www.gnu.org/software/emacs/manual/html_node/emacs/Basic.html "GNU Emacs Manual"

Rebind Caps Lock to Control
---------------------------

The control key (<kbd>C-</kbd> in Emacs) is difficult to reach on many
keyboards.

Working with Regions
--------------------

To focus on only a selected region of a screenplay, select the scene/s
and use <kbd>C-x n n</kbd> to narrow to that region. <kbd>C-x n w</kbd> will widen the
region again.

The same applies if you want to only export a region of your screenplay.
You can also set `fountain-export-include-title-page` to `nil` to omit a
title page.

Fountain Mode now comes with `fountain-outine-to-indirect-buffer` <kbd>C-c C-x
b</kbd>, which will clone the current scene/section in an indirect buffer. It's
a great way to really focus on the section you're writing.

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

Customize recenter-positions
----------------------------

I've found it nice to have C-l reposition the text to about 0.2 of the way down
the screen. This keeps the last block on screen while leaving a comfortable
amount of space below.

    M-x customize-option RET recenter-positions RET

Use Olivetti
------------

[Olivetti][] is a minor mode I created for a nice writing environment.
You set a desired text body width to automatically resize window margins
to keep the text comfortably in the middle of the window. Also,
optionally hide the mode-line. Install Olivetti with:

    M-x package-install RET olivetti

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
horizontally with <kbd>C-x 2</kbd> or vertically with <kbd>C-x 3</kbd>.

Use Version Control
-------------------

The way I work is to start a screenplay as a single `.fountain` file in
its own `git` repository:

    ~/Git/The Enormous Obviate/The Enormous Obviate.fountain

I commit with each major change or pass on the script, and tag the
history when I share with someone, so I can always reference exactly
what they read.
