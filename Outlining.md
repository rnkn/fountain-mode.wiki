There are six possible levels of outline subtrees. Section headings
count as the first five levels and scene headings count as the sixth
level, e.g.:

    # section level 1

    ## section level 2

    ### section level 3

    #### section level 4

    ##### section level 5

    ###### invalid section level

    INT. LEVEL 6 - DAY

    An obese man (40s) with a large mustard stain on his shirt exits the elevator. He holds a hotdog.

Cycle subtree visibility with <kbd>TAB</kbd>. Cycle global outline visibility
with <kbd>S-TAB</kbd> or <kbd>C-u TAB</kbd>. More navigation and structure
editing commands are:

- <kbd>C-c C-f</kbd> `fountain-outline-forward ARG`

  Move forward to the ARG'th subheading at same level as this one.

- <kbd>C-c C-b</kbd> `fountain-outline-backward ARG`

  Move backward to the ARG'th subheading at same level as this one.

- <kbd>C-c C-n</kbd> `fountain-outline-next ARG`

  Move to the next visible heading line.

- <kbd>C-c C-p</kbd> `fountain-outline-previous ARG`

  Move to the previous heading line.

- <kbd>C-c C-u</kbd> `fountain-outline-up ARG`

  Move to the visible heading line of which the present line is a subheading.

- <kbd>C-c C-v</kbd> `fountain-outline-shift-down ARG`

  Move the current subtree down past ARG headings of same level.

- <kbd>C-c C-^</kbd> `fountain-outline-shift-up ARG`

  Move the current subtree up past ARG headings of same level.

- <kbd>C-c C-SPC</kbd> `fountain-outline-mark`

  Mark the current subtree.
