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
