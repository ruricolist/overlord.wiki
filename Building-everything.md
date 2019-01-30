It is possible to build every target known to Overlord simply by calling `overlord:build` with no arguments.

All of the targets defined in a package can be built by calling `overlord:build-package`.

You can also use `deftask` to define phony targets:

```
;; Define a phony task.
(deftask all
  (depends-on ...))

;; Run the phony task.
(build 'all)
```

