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

### Getting a synopsis and/or notes navigator

Eventually I'd like to include a proper navigator for scene synopses and
notes, but for the meantime the `occur` function works quite well. Add
the following to your `.emacs` or `init.el` file:

```elisp
(defun --fountain-occur-synopses ()
  "Display the *Occur* buffer searching `fountain-synopsis-regexp'."
  (interactive)
  (occur fountain-synopsis-regexp))

(defun --fountain-occur-notes ()
  "Display the *Occur* buffer searching `fountain-note-regexp'."
  (interactive)
  (occur fountain-note-regexp))

;; the "--" prefix is a personal preference
;; now we'll set local key-bindings
(eval-after-load 'fountain-mode
  '(progn
     (define-key fountain-mode-map (kbd "M-s 1") '--fountain-occur-synopses)
     (define-key fountain-mode-map (kbd "M-s 2") '--fountain-occur-notes)))
```

Now `M-s 1` will create an Occur buffer for navigating scene synopses,
while `M-s 2` will do likewise for your notes.

### Clean margins

It's nice to write without distraction. This function will set the text
width to a specified prefix or 82 columns (I use 66 columns).

```elisp
(defun --set-clean-margins (&optional arg)
  "Set window-body-width to ARG or 82 with relative margins."
  (interactive "P")
  (let* ((width (if arg
                    (prefix-numeric-value arg)
                  82))
         (margin (/ (- (window-total-width) width) 2)))
    (set-window-margins (selected-window) margin margin)))

;; given that this function is useful globally, set a global key-binding
(global-set-key (kbd "C-c v m") '--set-clean-margins)
```

Now `C-c v m` will set the text width to 82 columns, or `C-u 6 6 C-c v
m` will set to 66 columns. Note that this is a temporary setting and
will disappear whenever you switch away from the buffer.
