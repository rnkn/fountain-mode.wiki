The function `fountain-dwim` (Do What I Mean, bound to `TAB` by default) allows the traditional `RET`/`TAB` writing style so you can write without thinking much. You'll get a different action depending on context:

1. If prefixed with `C-u` call `fountain-outline-cycle` and pass ARG.
2. If point is at an appropriate point (i.e. end-of-line), call `completion-at-point`.
3. If point is a scene heading or section heading call `fountain-outline-cycle`.