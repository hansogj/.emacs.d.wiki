##Backtrace;
: Debugger entered--Lisp error: (error "yas/minor-mode is not currently registered as a minor mode")
  signal(error ("yas/minor-mode is not currently registered as a minor mode"))
  error("%S is not currently registered as a minor mode" yas/minor-mode)
  (or minor (error "%S is not currently registered as a minor mode" mode))
  (let ((minor (assq mode minor-mode-alist))) (or minor (error "%S is not currently registered as a minor mode" mode)) (setq to-what (or to-what "")) (if (> (length to-what) 1) (progn (or (= (string-to-char to-what) 32) (setq to-what (concat " " to-what))))) (or (assq mode diminished-mode-alist) (setq diminished-mode-alist (cons (copy-sequence minor) diminished-mode-alist))) (setcdr minor (list to-what)))
  diminish(yas/minor-mode)
  (lambda nil (diminish (quote yas/minor-mode)))()
  funcall((lambda nil (diminish (quote yas/minor-mode))))
  mapc(funcall ((lambda nil (diminish (quote yas/minor-mode)))))
  do-after-load-evaluation("/home/hansogj/.emacs.d/elpa/yasnippet-20150405.1526/yasnippet.elc")
  require(yasnippet)
  eval-buffer(#<buffer  *load*-122894> nil "/home/hansogj/.emacs.d/settings/setup-yasnippet.el" nil t)  ; Reading at buffer position 21
  load-with-code-conversion("/home/hansogj/.emacs.d/settings/setup-yasnippet.el" "/home/hansogj/.emacs.d/settings/setup-yasnippet.el" nil t)
  require(setup-yasnippet)
  eval-buffer(#<buffer  *load*> nil "/home/hansogj/.emacs.d/init.el" nil t)  ; Reading at buffer position 3308
  load-with-code-conversion("/home/hansogj/.emacs.d/init.el" "/home/hansogj/.emacs.d/init.el" t t).....


## Løsning:
Du må search+replace alle "yas/" med "yas-" etter en endring i yasnippet.


__grep -rl 'yas/' . | xargs sed -i 's/yas\//yas-/g'__
