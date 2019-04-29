The preferred way to run external commands in Overlord is to use `overlord:cmd`. This is a function (loosely inspired by similar functionality in [Shake][]) that interprets a simple DSL for external commands.

If you don’t want to use `cmd`, don’t use UIOP directly. Instead, use `overlord:run-program-in-dir*`. This will take care of running the command in the right directory even in a multi-threaded build. (Just in case you didn’t know: the OS-level working directory is per-process, not per-thread; you can’t change the working directory for one thread without changing it for every thread.)

<!-- The syntax of `cmd`: -->

<!-- ``` -->
<!-- cmd {string | pathname | tokens | plist}* -> {boolean | string | stream} -->

<!-- TOKENS::= -->
<!--  ({string | pathname}*) -->

<!-- OPTIONS::= -->
<!--  ([symbol t]*) -->
<!-- ``` -->

<!-- To put it narratively: `cmd` is a variadic function where each argument can be one of a string, a pathname, a list of strings or pathnames, or a property list. -->

The point of `cmd` is to build up a list of strings that can be passed to `uiop:run-program`.

A bare string is split on spaces.

    (cmd "ls /tmp")
    ≡ (run-program-in-dir* '("ls" "/tmp"))

A bare pathname is converted into a string argument using
`uiop:native-namestring`.

    (cmd "ls" #p"/tmp")
    ≡ (run-program-in-dir* '("ls" "/tmp"))

One possible advantage to using pathnames is that, since we know they are intended to be used as pathnames, we can do sanity checks, such as raising an error if a pathname begins with a dash (which might cause it to be interpreted as an option).

A list of strings (or pathnames) is incorporated unchanged, except that the pathnames are converted to strings.

    (cmd '("ls" #p"/tmp"))
    ≡ (run-program-in-dir* '("ls" "/tmp"))

A property list, in any position, is treated as a list of options for the call to `run-program`.

    (cmd '(:output :string) "ls" #p"/tmp")
    ≡ (cmd "ls" #p"/tmp" '(:output :string))
    ≡ (run-program-in-dir* '("ls" "/tmp") :output :string)

You can also inline keyword arguments. They can also appear in any position, as long as they are in order.

    (cmd "ls" #p"/tmp" :output :string)
    ≡ (cmd :output :string "ls" #p"/tmp")
    ≡ (run-program-in-dir* '("ls" "/tmp") :output :string)

(In practice, however, if you want a string, however, you should use `$cmd`, which returns a string and strips any trailing newlines.)

[Shake]: https://shakebuild.com/
