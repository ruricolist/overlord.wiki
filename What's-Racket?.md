Overlord’s approach to making languages is inspired by [Racket]. Racket
is a language in the Lisp family, descended from Scheme. Its
distinction is its focus on making languages. An impressive amount of
thought, effort, and research has gone into making the whole Racket
environment act as a toolkit for making languages. Racket users are
both encouraged and expected to solve their problems by making
special-purpose languages; and Racket itself is implemented, from a
simple, Scheme-like core, as a tower of languages.

(If you want to investigate for yourself, you can find a gentle
introduction to making languages with Racket in [Beautiful Racket][].)

You might be wondering what making languages has to do with a build
system. The answer is that, once we have a build system that allows
Lisp bindings as targets, the idea of a language falls out naturally.
The most abstraction a file-to-file build system can support is a
*pattern* – an abstract relationship between two files. But what is an
abstract relationship between a file and a Lisp binding? The
relationship is a *language*; the Lisp object is a *module*.

Overlord models its support for making languages on Racket. It is not
a direct imitation of Racket, however. In particular, the goal of Overlord is to provide a module system that is fundamentally dynamic at the level of modules: it should always be possible to redefine a module, just as it is always possible (in Lisp itself) to redefine a function.

[Racket]: https://racket-lang.org/
[Beautiful Racket]: http://beautifulracket.com