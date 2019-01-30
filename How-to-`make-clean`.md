The short answer: don’t. Let Git do it for you, with git-clean:

``` lisp
(deftask clean
  ;; Delete only explicitly ignored files.
  (cmd "git clean -Xdf"))
```

This way you minimize the damage if things go wrong: `git-clean` will only run in a repository, and it will refuse to delete the `.git` directory, even in a sub-repository. The worst that could happen is that you lose some work you forgot to check in.

If you absolutely must delete files manually, you should use `overlord:delete-target`. This is a relatively conservative approach, not safe but safer than calling `delete-file` or `uiop:delete-directory-tree` directly. It will only delete absolute files; it will only delete directory trees when called on a target constructed with `directory-ref`; and it will only delete files that are relative to the current base.

Also: deleting large numbers of files from Lisp is very slow: if you realize you’ve messed up there may be time to stop the process before too much damage is done.