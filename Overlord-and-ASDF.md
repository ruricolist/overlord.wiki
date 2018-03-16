Overlord expects to be used alongside ASDF, with ASDF responsible for
compiling and loading Lisp code, and Overlord doing everything else.

Overlord is mostly independent of ASDF. It still, however, needs ASDF
to resolve relative pathnames in Lisp code. Depending on ASDF in this
respect is probably not unreasonable, since making it easy to locate a
system’s files is what ASDF was designed for.

(Note that, while Overlord is mostly independent of ASDF the program,
it still depends on ASDF the project, because it builds on the UIOP
portability layer.)

(Note also that relying on ASDF means there is a discrepancy in the
handling of relative pathnames in Overlord modules vs. Lisp files.
Relative pathnames in Overlord modules are relative to the file that
contains the module, but relative pathnames in Lisp files are relative
to the base of the system they are loaded in. This is, unfortunately,
unlikely to change.)