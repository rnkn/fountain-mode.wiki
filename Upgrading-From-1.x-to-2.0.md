Variable Changes
----------------

Below is a hopefully exhaustive list of obsolete variables.

~~~
fountain-export-inline-style -> fountain-export-html-use-inline-style
fountain-export-style-template -> fountain-export-html-style-template
fountain-export-title-page-left-template -> fountain-export-contact-template
fountain-export-title-page-right-template -> fountain-export-contact-template
fountain-export-buffer-to-pdf-via-html -> fountain-export-to-latex
fountain-export-pdf-via-html-command -> fountain-export-shell-command
fountain-short-time-format -> fountain-generic-template-replace-functions
fountain-long-time-format -> fountain-generic-template-replace-functions
fountain-uuid-func -> [use third-party package instead]
fountain-export-bold-scene-headings -> fountain-export-scene-heading-format
fountain-export-underline-scene-headings -> fountain-export-scene-heading-format
fountain-export-double-space-scene-headings -> fountain-export-scene-heading-format
fountain-export-bold-title -> fountain-export-title-format
fountain-export-underline-title -> fountain-export-title-format
fountain-export-upcase-title -> fountain-export-title-format
fountain-export-html-head-template -> fountain-export-templates
~~~

Abandoning Prince
-----------------

The HTML export from Fountain Mode is no longer intended as an intermediary for
PDF conversion via Prince. Use the LaTeX export to generate PDFs instead.

The 1.x HTML export was rather messy in order to approximate screenplay
pagination when converted to PDF via Prince. The resulting PDF was not pretty.
I'd hoped that Prince's pagination capabilities would improve in the future, but
it became apparent that Prince's development direction wouldn't accommodate what
Fountain Mode needed. There was also the discomfort of relying on proprietary
software to export PDFs from Fountain Mode.

Beginning with 2.0, Fountain Mode's HTML export is intended for web viewing.
[McQueen][] is maintained as a standalone HTML/SCSS template for web-based
screenplays, with contributions incorporated into Fountain Mode and vice versa.

[mcqueen]: https://github.com/rnkn/mcqueen
