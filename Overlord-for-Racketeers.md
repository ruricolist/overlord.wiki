Overlord models its support for making languages on Racket. It is not
a direct imitation of Racket, however. In particular, the goal of Overlord is to provide a module system that is fundamentally dynamic at the level of modules: it should always be possible to redefine a module, just as it is always possible (in Lisp itself) to redefine a function.

In Racket, languages are defined in two steps. In Racket, a language
is a module. This module defines a reader, which returns syntax, and an
expander, which gives that syntax meaning.

That can’t work in Common Lisp, where meaning is assigned at read
time, when a symbol is interned in one or another package.

In Racket the expander is entirely responsible for giving the code
meaning. In Overlord the expander has less to do, because the code has
been assigned meaning at read time, but it is still important for
lexical bindings and whole-program transformations.

Where in Racket you would write

    (module my-module MY-LANG forms ...)

to wrap FORMS with the binding of `#%module-begin` from MY-LANG, in
Overlord you just write:

    (MY-LANG:module-progn forms....)

Although for convenience you can write

    (overlord:module-progn-in :MY-LANG forms...)

But this just delays resolving `module-progn` from read time to
macro-expansion time.

Note that the reader is responsible for returning a single form, which
is the module. That is, the form returned by the package reader should
already be wrapped in the appropriate `module-progn`. The exported
binding for `module-progn` is *only* looked up when the language is
being used as the expander for a meta-language.

Meta-languages are for language authors who want to reuse an existing
syntax. E.g., if you want to define a language that uses
s-expressions, in Racket you can write:

    #lang s-exp my-lang

In Overlord you can do something similar:

    #lang overlord/s-exp my-lang

What happens here is simply that the `overlord/s-exp` language finds the
package `my-lang` and binds it to `*package*` *before* it starts
reading in forms.

## Macro exports

Unlike in Racket, macros must be imported explicitly as macros,
because implicitly distinguishing functions and macros does not make
sense when it is possible to reload modules.

I am not sure that support for macros in the module system is useful.
In Racket, where languages and modules are the same thing, modules
must export macros as language extensions. In Overlord, modules are
one thing, and languages are something else – packages.

That said, I could hardly call the module system “Racket-inspired”
with a straight face if it didn’t support exporting macros from
modules.
