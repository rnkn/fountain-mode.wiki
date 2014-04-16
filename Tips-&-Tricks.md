### Fountain Mode hooks

You can now add hooks via Customize. The default hook is `turn-on-visual-line-mode`, which will wrap lines at word boundaries.

To enable Outline Minor Mode using Fountain section headings, you might add the following:

    (lambda () (outline-minor-mode t) (setq-local outline-regexp "#+"))
