One goal of the language implementation is to provide a reasonable
level of integration with Emacs. A prototype Emacs minor mode [is
included](../blob/master/elisp/overlord.el). Using `overlord-minor-mode` lets you
recompile a module using `C-c C-k`, and lets you view the Lisp code
that the file expands into using `C-c RET` – just like an ordinary
macroexpansion.
