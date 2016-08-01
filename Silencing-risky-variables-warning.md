The LaTeX export template is only designed to work with XeTeX. For convenience,
it attempts to apply a couple of local variables to let Emacs know to use
XeLaTeX when compiling a PDF.

The variable `tex-command` is marked as a "risky" local variable, so Emacs will
ask you each time if you are really sure you want to apply it.

The best way is just to mark this as safe yourself by customising
`safe-local-variable-values`:
~~~
M-x customize-option RET safe-local-variable-values RET
~~~

Add the key `tex-command` and the value `"xelatex"` to the list.

Or, if you use [AUCTeX](https://www.gnu.org/software/auctex/) you can safely
remove the line
~~~
% tex-command: "xelatex"
~~~
from `fountain-export-tex-template` but then you may miss out on future upstream
updates to the template.
