The Overlord import form is meant to be used at the top-level, since it expands into global definition forms like `defun`. Perhaps surprisingly, `defun` actually works when not at the top level -- but having it at the top level is more safe and efficient.

``` lisp
(overlord:import sql
  :from "sql/my-project.sql"
  :as :cl-yesql/postmodern
  :binding :all-as-functions)
```

But what if you edit `sql/my-project.sql`? Recompiling the import form (e.g. with `C-c C-c` in Slime/Sly) works for interactive development, but that won't work programmatically. In this case, there is an easier way. The target defined by the import form can be built by name:

``` lisp
(overlord:build 'sql)
```

This recompiles the underlying file, updating the existing imports.

Note, however, that new functions defined in the file, however, will not be imported by `build`; for that, you need to re-evaluate the import form.