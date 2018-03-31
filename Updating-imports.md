The Overlord import form is meant to be used at the top level.

``` lisp
(overlord:import sql
  :from "sql/my-project.sql"
  :as :cl-yesql/postmodern
  :binding :all-as-functions)
```

But what if you edit `sql/my-project.sql`? Recompiling the import form
(e.g. with `C-c C-c` in Slime/Sly) will update the imports, but there
is an easier way. The target defined by the import form can be built
by name:

``` lisp
(overlord:build 'sql)
```

This recompiles the underlying file, updating the existing imports. New functions defined in the file, however, will not be defined by `build`; for that you need to re-evaluate the import form.