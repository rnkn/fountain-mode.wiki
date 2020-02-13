There are six possible levels of outline subtrees. Section headings
count as the first five levels and scene headings count as the sixth
level, e.g.:

~~~
# section level 1

## section level 2

### section level 3

#### section level 4

##### section level 5

###### invalid section level

INT. LEVEL 6 - DAY

An obese man (40s) with a large mustard stain on his shirt exits the elevator.
~~~

Cycle an individual subtree visibility with `TAB`. Cycle global outline visibility
with `S-TAB` (shift-tab) or `C-u TAB`. More navigation and structure
editing commands are:

~~~

<remap> <backward-list>         fountain-outline-previous
<remap> <backward-sexp>         fountain-outline-backward-same-level
<remap> <backward-up-list>      fountain-outline-up
<remap> <beginning-of-defun>    fountain-beginning-of-scene
<remap> <end-of-defun>          fountain-end-of-scene
<remap> <forward-list>          fountain-outline-next
<remap> <forward-sexp>          fountain-outline-forward-same-level
<remap> <mark-defun>            fountain-outline-mark
<M-down>        fountain-shift-down
<M-up>          fountain-shift-up
~~~
