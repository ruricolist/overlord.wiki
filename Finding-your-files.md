The most awkward part of making a REPL-centric build system: how do we find our files? A command-line build system can rely on the working directory, but the working directory is meaningless in a multi-threaded environment like a Lisp REPL.

The only standard for Lisp is the ASDF convention: there are systems, with strings for names, and there is a registry that translates the name of a system to a directory.

Overlord builds on the ASDF convention. When resolving a relative file name, Overlord looks for the root directory of the system associated with the current package.

How are packages and systems associated? Overlord has its own rules for this. The simplest case is where the package and the system have the same  name. In this case, you do not have to do anything. Otherwise, you have to tell Overlord what base directory to use for the current package by evaluating `set-package-base` or `set-package-system`.

```
;; Look for files relative to the base directory of system my-proj.
(set-package-system :my-proj)

;; Look for files relative to ~/my-project.
(set-package-base "~/my-project")

;; Look for files relative to the directory `assets/` in the system my-proj.
(set-package-base "assets/" :my-proj)
```