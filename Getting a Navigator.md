Eventually I'd like to include a proper navigator for scene synopses and
notes, but for the meantime the `occur` function works quite well. Add
the following to your `.emacs` or `init.el` file:

### Synopsis navigator

```elisp
(defun --fountain-occur-synopses ()
  "Display the *Occur* buffer searching `fountain-synopsis-regexp'."
  (interactive)
  (occur fountain-synopsis-regexp))
```

### Notes navigator

```elisp
(defun --fountain-occur-notes ()
  "Display the *Occur* buffer searching `fountain-note-regexp'."
  (interactive)
  (occur fountain-note-regexp))
```

### Adding key-bindings

```elisp
;; the "--" prefix is a personal preference
;; now we'll set local key-bindings
(eval-after-load 'fountain-mode
  '(progn
     (define-key fountain-mode-map (kbd "M-s 1") '--fountain-occur-synopses)
     (define-key fountain-mode-map (kbd "M-s 2") '--fountain-occur-notes)))
```

Now `M-s 1` will create an Occur buffer for navigating scene synopses,
while `M-s 2` will do likewise for your notes.
