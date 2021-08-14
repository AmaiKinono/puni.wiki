Here's `puni-expand-region`, a Puni version of `expand-region`.

I don't like this kind of operation, so it's not defined in Puni. But I love all Puni users, including `expand-region` fans ;) So here is it for you.

It would be great if any of you could create an `expand-region` plugin package for Puni and maintain it.

```elisp
(defun puni--bounds-of-sexp-at-point ()
  "Bounds of sexp at point."
  (save-excursion
    (let ((end (or (puni-strict-forward-sexp)
                   (point)))
          (beg (or (puni-strict-backward-sexp)
                   (point))))
      (cons beg end))))

(defun puni--bounds-of-sexps-around-point ()
  "Bounds of sexps around point.
The beginning of them is where `puni-beginning-of-sexp' takes you
to, and the end is where `puni-end-of-sexp' takes you to."
  (save-excursion
    (let ((beg (progn (puni-beginning-of-sexp)
                      (point)))
          (end (progn (puni-end-of-sexp)
                      (point))))
      (cons beg end))))

(defun puni--find-bigger-balanced-region (beg end)
  "Find a bigger balanced region than the one between BEG and END.
When such a region can't be found, return (BEG . END)."
  (let ((new-beg beg)
        new-end done err)
    (save-excursion
      (while (and (not done) (not err))
        (goto-char new-beg)
        (setq new-end (puni-strict-forward-sexp))
        (if (and new-end (> new-end end))
            (setq done t)
          (setq new-beg (1- new-beg))
          (when (< new-beg (point-min))
            (setq err t))))
      (if (and done (not err))
          (cons new-beg new-end)
        (cons beg end)))))

(defun puni--set-region (beg end)
  "Set and active a region between BEG and END.
The default behavior is to mark at BEG and goto END.  If there's
already an active region, and the mark is at the end of it, mark
END and goto BEG."
  (if (and (use-region-p)
           (> (mark) (point)))
      (progn (set-mark end)
             (goto-char beg)
             (activate-mark))
    (set-mark beg)
    (goto-char end)
    (activate-mark)))

(defun puni-expand-region ()
  "Select current sexp, or expand the selection after that."
  (interactive)
  (if (use-region-p)
      (pcase-let*
          ((beg (region-beginning))
           (end (region-end))
           (`(,sexp-beg . ,sexp-end) (save-excursion
                                       (goto-char beg)
                                       (puni--bounds-of-sexp-at-point)))
           (`(,sexps-beg . ,sexps-end) (save-excursion
                                         (goto-char beg)
                                         (puni--bounds-of-sexps-around-point))))
        (cond
         ((<= beg sexps-beg)
          (let ((region (puni--find-bigger-balanced-region beg end)))
            (puni--set-region (car region) (cdr region))))
         ((and (< sexps-beg beg) (<= beg sexp-beg))
          (puni--set-region sexps-beg sexps-end))
         ;; (> beg sexp-beg)
         (t
          (puni--set-region sexp-beg sexp-end))))
    (pcase-let
        ((`(,sexp-beg . ,sexp-end) (puni--bounds-of-sexp-at-point)))
      (puni--set-region sexp-beg sexp-end))))

```