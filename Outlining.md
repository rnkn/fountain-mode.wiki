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

Cycle subtree visibility with <kbd>TAB</kbd>. Cycle global outline visibility
with <kbd>S-TAB</kbd> or <kbd>C-u TAB</kbd>. More navigation and structure
editing commands are:

| command                           | key                  | doc string                                                                  |
|-----------------------------------|----------------------|-----------------------------------------------------------------------------|
| `fountain-outline-forward ARG`    | <kbd>C-c C-f</kbd>   | Move forward to the ARG’th <br/> subheading at same level <br/> as this one.            |
| `fountain-outline-backward ARG`   | <kbd>C-c C-b</kbd>   | Move backward to the ARG'th <br/> subheading at same level <br/> as this one.           |
| `fountain-outline-next ARG`       | <kbd>C-c C-n</kbd>   | Move to the next visible <br/> heading line.                                      |
| `fountain-outline-previous ARG`   | <kbd>C-c C-p</kbd>   | Move to the previous <br/> heading line.                                          |
| `fountain-outline-up ARG`         | <kbd>C-c C-u</kbd>   | Move to the visible heading <br/> line of which the present <br/> line is a subheading. |
| `fountain-outline-shift-down ARG` | <kbd>C-c C-v</kbd>   | Move the current subtree <br/> down past ARG headings of <br/> same level.              |
| `fountain-outline-shift-up ARG`   | <kbd>C-c C-^</kbd>   | Move the current subtree <br/> up past ARG headings of <br/> same level.                |
| `fountain-outline-mark`           | <kbd>C-c C-SPC</kbd> | Mark the current subtree.                                                   |