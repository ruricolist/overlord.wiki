[Redo][] is a build system. Actually, Redo is a family of build
systems, sharing a [design][djb-redo] due to [Daniel J.
Bernstein][djb].

In the design space of build systems, Redo is a remarkable local
optimum: it is both very powerful and very simple. It is not the most
powerful build system possible, or the very simplest, but it certainly
provides the most leverage.

Overlord generalizes the idea of a build system so that its dependency
graph can include both files on disk and state in the Lisp system. It
manages the state stored by Lisp itself, in symbols, and provides ways
to manage other kinds of state. This generalized build system is
modeled on Redo.

[Redo]: https://github.com/apenwarr/redo
[djb-redo]: https://cr.yp.to/redo.html
[djb]: https://cr.yp.to/djb.html