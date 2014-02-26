### Fountain Mode hooks

```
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

### Getting a notes navigator

Eventually I'd like to include a proper notes navigator, but for the meantime the `occur` function works quite well. Add the following to your `.emacs` or `init.el` file:

```
(defun --fountain-occur-notes () ; the -- prefix is a personal preference
  "Display the *Occur* buffer searching `fountain-note-regexp'."
  (interactive)
  (occur fountain-note-regexp))

(eval-after-load "fountain"
  '(progn
     (define-key fountain-mode-map (kbd "M-s 1") '--fountain-occur-notes)))
```

Now `M-s 1` will create an Occur buffer for navigating note.