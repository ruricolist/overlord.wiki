Overlord is an experimental build/module system for Common Lisp,
inspired by [Redo][] and [Racket][].

Overlord addresses three problems which might seem unrelated, but
which, on closer examination, turn out to the same problem:

1. It lets you reproducibly specify the desired state of a Lisp system
   which is to be saved as an image.

2. It provides a general-purpose build system (like [Make][])
   inspired by [Redo][].

3. It provides a module system for implementing *languages as
   libraries* (inspired by [Racket][]).

[Racket]: https://racket-lang.org/
[Redo]: https://github.com/apenwarr/redo
[Make]: https://www.gnu.org/software/make/