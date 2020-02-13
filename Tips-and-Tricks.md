Basic Text Editing
------------------

It's worthwhile reading Emacs manual section [Basic Editing Commands][].
Here are a few useful key-bindings:

- `M-c` to capitalize word
- `M-l` to downcase word
- `M-u` to upcase word
- `M-(` to   [ State ]: EDITED, shown value does not take effect until you set or save it.
ffect until you set or save it.
.g. good for inserting in dialogue)
- `M-)` to move point past parentheses and insert newline
- `M-a` and `M-e` to navigate by sentence
- `M-{` and `M-}` to navigate by paragraph
- `C-x DEL` to backward kill sentence
- `M-=` to count words in region (`C-x h` to mark the accessible buffer
  first)
- `M-/` to autocomplete (`dabbrev`)
- `M-<` to jump to beginning of buffer (add a numeric prefix to jump to
  a percentage through the buffer, e.g. `C-u 7 M-<` to jump to 70%)

[basic editing commands]: https://www.gnu.org/software/emacs/manual/html_node/emacs/Basic.html "GNU Emacs Manual"

Rebind Caps Lock to Control
---------------------------

The control key (`C-` in Emacs) is difficult to reach on many keyboards.
In macOS you can rebind caps lock to control in System Preferences >
Keyboard > Modifier Keys.

Working with Regions
--------------------

To focus on only a selected region of a screenplay, select the scene/s
and use `C-x n n` to narrow to that region. `C-x n w` will widen the
region again.

Fountain Mode comes with `fountain-outine-to-indirect-buffer` `C-c C-x b`,
which will clone the current scene/section in an indirect buffer. It's
a great way to really focus on the section you're writing.

Set Hooks
---------

You can add hooks via Customize. The default hook is
`turn-on-visual-line-mode`, which will wrap lines at word boundaries.

Change the fountain face
------------------------

Fountain Mode uses `face-remap-add-relative` to remap the `default` face
in `fountain-mode` buffers to the `fountain` face. This allows you to
set a different base-level font for writing in Fountain.

    M-x customize-face RET fountain

One font you might like to try is [Courier Prime][].

[courier prime]: https://quoteunquoteapps.com/courierprime/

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
horizontally with `C-x 2` or vertically with `C-x 3`.

Use Version Control
-------------------

The way I work is to start a screenplay as a single `.fountain` file in
its own `git` repository:

    ~/Documents/My Script/My Script.fountain

I commit with each major change or pass on the script, and tag the
history when I share with someone, so I can always reference exactly
what they read.
