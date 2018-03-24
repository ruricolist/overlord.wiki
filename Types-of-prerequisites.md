Prerequisites can be targets (which have a script) or sources (which do not have a script). Sources are files without scripts, configurations (see below) and oracles. Everything else is a target.

## File targets

### Files with timestamps

The simplest kind of target -- what is used when you depend directly on a pathname -- is a file metadata target. The stamp used for the target is a tuple of its last modification time and its size (according to `stat`). Using the size alongside the timestamp gets us most of the practical benefit of using file hashes, but is far cheaper.

### File with digests

Although it is not the default, it is still possible to explicitly depend on the digest of a file.

### About `write-file-if-changed`

The build script for a file target is not required to update the file it builds (unless the file does not exist). The utility `write-file-if-changed` takes a string, or an array of bytes, and writes them out to a file only if they are different from the file's existing contents.

Using `write-file-if-changed` you can implement any file versioning scheme you like.

### Directory targets

You can depend on whether a directory exists. As long as the directory exists, the target is always considered up to date. If the directory does not exist, the target is considered out of date. Building the target simply creates the directory.

### Patterns and pattern refs

You can define patterns for building files. Patterns must have names. You use patterns by constructing a pattern reference with the name of the pattern and an input file. The reference, not the pattern itself, is what you depend on.

Implicit patterns (that depend on only on extensions) would not be appropriate, since within a single Lisp image there might be multiple projects that use the same extension incompatibly. Thus patterns must be namespaced.

## Lisp prerequisites

### Variable targets (`define-target-var`)

Variables with dependencies mostly behave like `defvar`, in the sense that they are bound to a form that is evaluated once at load time. But unlike `defvar`, they have dependencies. When evaluated, the `define-target-var` checks if its dependencies are out of date; if the dependencies have changed, then the form is re-evaluated.

Variables with dependencies get an implicit dependency on their definition form. If the form changes, they are considered out of date.

### Configurations (`defconfig`)

Configurations are global Lisp bindings. They have some of the qualities of variables (they can be rebound) and some of the qualities of constants (they are evaluated at compile time, not load time). The important thing to understand about configurations is that they have an associated timestamp, which is dumped into the macroexpansion of the form, and thus saved in the fasl, and so persists across Lisp sessions.

Configurations are fundamental to Overlord. They are the only thing besides files that can have timestamps. Most target-defining forms implicitly depend on a configuration that holds a copy of the definition. (This is how Overlord detects redefinitions.)

### Configuration targets (`define-target-config`)

Configurations with dependencies are evaluated, like simple configurations, at compile time. But they also have dependencies, as if their dependencies are out of date at load time -- or whenever the form is re-evaluated -- they are rebuilt anyway.

Configurations with dependencies are mostly useful to move expensive computations from load time to compile time.

### Modules

### Phony targets

## Oracles

Oracles let you depend on specific pieces of the Lisp environment or the OS environment. They are short pieces of data that are essentially self-describing, like the value of `*print-base*` or `PATH`. The trick is to store the value (or a hash of the value) as its own stamp.

Oracles are prerequisities, but not targets: you can depend on them but they cannot be "built".

### Lisp variable oracles

You can depend on the value of Lisp variables.

Lisp variable oracles are intended to be used to express dependencies on reader control variables, like `*print-base*` or `*read-default-float-format*`. If you want to depend on a variable you defined, you should use `defconfig` and depend directly on the variable.

### Environment variable oracles

You can depend on the value of an OS environment variable, like `CC` or `PATH`.

### System versions

You can depend on the declared version of an ASDF system.

### Quicklisp dist versions

You can depend on the version of a particular Quicklisp dist.

### Feature oracles

You can depend on whether a particular feature is present in `*features*`.

### Writing your own oracles

Oracles are the easiest kind of target to extend.