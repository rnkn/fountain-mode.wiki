### Font Lock syntax highlighting

Font Lock is notoriously bad at multi-line syntax highlighting. If it
bugs you, hit `M-o M-o (font-lock-fontify-block)` with point at the
offending section of text.

### Fountain Mode hooks

```elisp
(add-hook 'fountain-mode-hook
          (lambda ()
            (visual-line-mode t)
            (ispell-change-dictionary "american")
            (flyspell-mode t)
            (outline-minor-mode t)
            (setq-local outline-regexp "#")))
```

The above hook:
- turns on visual line wrapping
- changes the dictionary to US English
- turns on Flyspell
- turns on Outline Minor Mode using section headers (`#`).
