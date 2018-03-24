## File targets

### File metadata

The simplest kind of target -- what is used when you depend directly on a pathname -- is a file metadata target. The stamp used for the target is a tuple of its last modification time and its size (according to `stat`).

### File digest

Although it is not the default, it is still possible (when necessary) to depend on the digest of a file.

### Directories

You can depend on whether a directory exists. As long as the directory exists, the target is always considered up to date. If the directory does not exist, the target is considered out of date. Building the target simply creates the directory.

### Patterns and pattern refs

### About `write-file-if-changed`

The build script for a file target is not required to update the file it builds (unless the file does not exist). The utility `write-file-if-changed` takes a string, or an array of bytes, and writes them out to a file only if they are different from the file's existing contents.

Using `write-file-if-changed` you can implement any file versioning scheme you like.

## Lisp targets

### Variables with dependencies

### Configurations

### Configurations with dependencies

### Modules

### Phony targets

## Oracles

### Lisp variable oracles

### Environment variable oracles

### System versions

### Quicklisp dist versions

### Feature oracles

### Writing your own oracles

Oracles are the easiest kind of target to extend.