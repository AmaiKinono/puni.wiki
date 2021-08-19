## Mark sexp around point

```elisp
(defun puni-mark-sexp-around-point ()
  "Mark the sexp around point"
  (interactive)
  (let (beg end)
    (save-excursion
      (when (setq beg (puni-up-list 'backward))
        (setq end (puni-strict-forward-sexp))))
    (when (and beg end)
      (set-mark beg)
      (goto-char end)
      (activate-mark))))
```

## A smarter `kill-line`

This `kill-line` command will kill backward if nothing can be killed forward. So you can press `C-k` twice to kill the part inside the pairs. One more `C-k` will kill the pairs.

```elisp
(defun my-kill-line ()
  "Kill a line forward while keeping expressions balanced.
If nothing can be deleted, kill backward.  If still nothing can
be deleted, kill the pairs around point."
  (interactive)
  (let ((forward-line (lambda ()
                        (if (eolp) (forward-char) (end-of-line))))
        (backward-line (lambda ()
                         (if (bolp) (forward-char -1) (beginning-of-line)))))
    (and
     (or (puni-soft-delete-by-move forward-line 'strict-sexp 'beyond 'kill)
         (puni-soft-delete-by-move backward-line 'strict-sexp 'beyond 'kill)
         (save-excursion
           (let (beg end)
             (when (setq beg (puni-up-list 'backward))
               (setq end (puni-strict-forward-sexp)))
             (when (and beg end)
               (puni-delete-region beg end 'kill)))))
     ;; We can't reindent after this, or we'll have trouble inside the
     ;; beginning spaces in a line.
     )))
```