# Tutorial

## defvar is weird

Before we look at Overlord, stop and consider `defvar`. Take a moment to think about how strange it must seem coming from other programming languages.

To review: there are two ways to define a global variable (`defparameter` and `defvar`). The difference between them is how they behave when re-evaluated in the same session: `defvar` only re-evaluates it definition if the variable has not already been defined.

(All examples are in the `overlord-user` package, which includes Overlord as well as [Alexandria][] and [Serapeum][]).

```
(defvar *table* (dict :x 1))
(gethash :x *table*) => 1
(defvar *table* (dict :x 2)
(gethash :x *table*) => 1
```

Why do we need `defvar`? To hold state that we expect to change during the program’s run. And why do we need `defvar` to behave the way it does – not to re-evaluate its form? To avoid destroying the state we have built up in the course of development.

(If you think about it, `defvar` encapsulates a lot of what is distinctive about development in Lisp.)

But if you think about it even more, there’s something familiar about `defvar`. It’s a bit like a target in a build system. Specifically it’s a bit like an order-only dependency in a Makefile.

In Make order-only dependencies are the canonical way to depend on the existence of a directory. If the directory does not exist, it is created. If the directory already exists, nothing happens.

A variable defined using `defvar`, that holds a hash table, so you can write to the keys of that hash table later in your program – that’s quite a lot like a directory, isn’t it?

This is the basic idea of Overlord: state in the Lisp image is analogous to state in the file system, and we can tame the state in the Lisp image the same way we tame the state in the file system: with a build system.

## define-var-once

Let’s go a step farther. The most annoying thing about `defvar` is that, if you change the definition, it has no effect – the variable is not updated. Now consider `define-var-once`.

```
(define-var-once *table* (dict :x 1))
(gethash :x *table*) => 1
(incf (gethash :x *table*))
(define-var-once *table* (dict :x 1))
(gethash :x *table*) => 2
(define-var-once *table* (dict :x 3))
(gethash :x *table*) => 3
```

Most of the time, `overlord:define-var-once` behaves the same as `defvar` – unless the definition is changed. If the definition changes, the variable is considered out of date. (How this is possible will be explained later.)

Time to review.

For `defvar`, the variable is considered out of date under only one condition:
- the variable is unbound

But for `overlord:define-var-once`, the variable is considered out of date under either of two conditions:
- the variable is unbound
- the definition in the `define-var-once` form has changed.

## define-target-var

Would it be useful to be able to add other conditions? Consider a variable that reads in data from a file.

```
(defvar *file-lines*
  (let ((file (asdf:system-relative-pathname :my-project "my-file.txt")))
    (lines (read-file-into-string file))))
```

Using `defvar` saves effort: the file will only be read in once. But what if the file changes? Then we have to specifically ask Lisp to re-evaluate the definition.

This is a job for `define-target-var`.

```
(defparameter *my-file*
  (asdf:system-relative-pathname :my-project "my-file.txt"))

(define-target-var *file-lines*
    (lines (read-file-into-string *my-file*))
  (:depends-on *my-file*))
```

Now we have a variable that will be re-evaluated under three conditions:
- if the variable is unbound
- if the definition changes
- if the file found at `*my-file*` changes.

This is a substantial improvement; the definition of `*file-lines*` is now much more precise. But there is an obvious hole: what if you change the name of the file? Then `*file-lines*` will be out of date, because it will be out of date.

## defconfig, pt. 1

Here’s a better version:

```
(defconfig +my-file+
    (asdf:system-relative-pathname :my-project "my-file.txt"))

(define-target-var *file-lines*
    (lines (read-file-into-string +my-file+))
  (:depends-on '+my-file+)
  (:depends-on +my-file+))
```

Notice the new dependency. We now have a variable that will only be re-evaluated under four conditions:
- if the variable is unbound
- if the definition changes
- if the value of the variable `+my-file+` changes.
- if the file found at `+my-file+` changes.

The quotation mark in the `:depends-on` form creates a dependency on the variable itself, rather than on the value of the variable. Variables defined with Overlord have timestamps that other variables can depend on.

## building files with file-target
### finding your files
### write-file-if-changed
## building files with defpattern
## understanding defconfig
## miscellaneous Lisp targets: define-target-config and deftask
## miscellaneous filesystem targets: directory, digest and system-resource
## about oracles

[Alexandria]: http://common-lisp.net/project/alexandria/
[Serapeum]: https://github.com/ruricolist/serapeum