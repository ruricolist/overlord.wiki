Overlord resolves relative pathnames based on `*package*`. If you write

```
(in-package :my-project)

(vernacular:import-default regex
 :as :free-regex
 :from "my.regex")
```

then, to resolve `my.regex`, Overlord will check `*package*`, find a system with the same name, and resolve the file name with `asdf:system-relative-pathname`. In this case, if the system `my-project` exists, Overlord will resolve `my.regex` to something like `~/common-lisp/my-project/my.regex`.

This breaks down if the package name does not match the system name. You can repair this temporarily with a restart, but to repair it permanently, add `overlord:set-package-base` after the `in-package` form.

```
(in-package :my-project)

;; Look for files relative to system :my-proj.
(overlord:set-package-base "" :my-proj)

;; Look for files relative to ~/my-project.
(overlord:set-package-base "~/my-project")
```


