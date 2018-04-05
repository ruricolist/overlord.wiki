You can view Lisp code a module expands into using `overlord:expand-module`. This is loosely analogous to normal macroexpansion. E.g., suppose you had a module using `cl-yesql/postmodern` as its language:

``` lisp
(overlord:import queries
  :from "queries.sql"
  :as :cl-yesql/postmodern
  :binding :all-as-functions)
```

You could view the Lisp code it expands into using `overlord:expand-module`:

``` lisp
(overlord:expand-module
 :cl-yesql/postmodern
 #p"~/common-lisp/my-project/queries.sql")
```