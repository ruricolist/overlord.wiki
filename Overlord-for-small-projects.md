The nice thing about Make is that when it is simple, it is very simple. Can Overlord be simple? It can’t be quite as simple as Make, but it can be pretty simple.

To set up a new project, from a Lisp REPL, run:

``` lisp
(overlord:start-project "my-project")
```

This will create a project skeleton in `~/common-lisp/my-project/`. (If you want the project elsewhere, just specify an absolute path -- e.g. `(overlord:start-project "~/projects/my-project")`.)

You can then build your project – even from a fresh REPL, without first loading Overlord – by evaluating:

``` lisp
(asdf:make "my-project")
```

If you use the [Overlord CLI][cli], this is even easier:

``` shell
overlord init # Start a project in the current directory.
overlord make # Call asdf:make on the nearest asdf system.
```

This is possible because Overlord implements an ASDF extension, a “project system.” You can use it directly. Just add the following lines to your system definition:

``` lisp
:defsystem-depends-on ("overlord")
:class "overlord:overlord-project-system"
```

Calling `(asdf:make "my-project")` will then, after loading the system, build a target named `my-project:all`.

``` lisp
  ;;;; my-project.lisp
  (in-package #:my-project)

  (overlord:file-target text.html (:out out)
    (depends-on "text.md")
    (cmd "pandoc text.md -s -o" out))

  (overlord:deftask all
    (overlord:depends-on "text.html"))
```

[cli]: https://github.com/ruricolist/overlord-cli