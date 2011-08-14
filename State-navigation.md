
# State navigation

<a name="Back_to_top">
### Quick Menu:

* <a href="#Changing_scope">Changing scope with cd</a>
* <a href="#Ls">Learning about your context with the ls command</a>
* <a href="#Nested_contexts">Seeing the nested contexts</a>
* <a href="#Jump_to_context">Jump to another context</a>
* <a href="#Exit_with_value">Exit a context with a value</a>
* <a href="#Exit_all">Exit all nested contexts</a>
* <a href="#Exit_program">Exit the running program</a>

[Back to Main Menu](https://github.com/pry/pry/wiki)

### Overview

Taking inspiration from the unix command shell, Pry provides commands to make navigating around your program's runtime state both familiar and natural.

<a name="Changing_scope">
### Changing scope with cd

The `cd` command is used to move into a new object (or scope) inside a Pry session. When inside the new scope it becomes the `self` for the session and all commands and methods will operate on this new self.

As in unix shells you use `cd ..` to go back to the previous scope and `cd /` to return to the top-level scope for the Pry session (usually `main` but does not have to be).

Pry does not currently accept complex syntax like `cd @x/Const/@y` but support for this is coming soon.

Example:

```
pry(main)> self
=> main
pry(main)> cd Pry
pry(Pry):1> self
=> Pry
pry(Pry):1> cd ..
=> Pry
pry(main)>
```

<a href="#Back_to_top">Back to the top</a>

<a name="Ls">
### Learning about your context with the ls command

The `ls` command is essentially a unified wrapper to a number of Ruby's introspection mechanisms, including (but not limited to) the following methods: `methods`, `instance_variables`, `constants`, `local_variables`, `instance_methods`, `class_variables` and all the various permutations thereof.

By default typing `ls` will return a list of just the local and instance variables available in the current context.

The options supported by `ls` include:

* The `-M` option selects public instance methods (if available).
* The `-m` option selects public methods.
* The `-c` option selects constants.
* The `-i` option select just instance variables.
* The `-l` option selects just local variables.
* The `-s` option modifies the `-c` and `-m` and `-M` options to go up the superclass chain (excluding Object).
* The `--grep REGEX` prunes the list to items that match the regex.

A few other options are available, see [ls --help](https://gist.github.com/c0fc686ef923c8b87715) for the full list.

Note that the options can be combined and so `ls -Mi` will return the list of instance methods and instance variables for the current context.

You can also explicitly provide the context if you're interested in an object other than the current context, e.g `ls -m obj` will return the list of public methods defined on `obj`.

Example:

```
pry(main)> cd Grit
pry(Grit):1> ls -c --grep R
[:GitRuby, :InvalidGitRepositoryError, :Ref, :Remote, :Repo, :VERSION]
pry(Grit):1> ls -M Repo --grep ^b
[:bare, :batch, :blame, :blame_tree, :blob, :branches]
pry(Grit):1> cd Repo
pry(Grit::Repo):2> ls -c
[:BATCH_PARSERS, :DAEMON_EXPORT_FILE]
pry(Grit::Repo):2> ls -m
[:allocate, :init, :init_bare, :init_bare_or_open, :new, :superclass, :yaml_tag_subclasses?]
```

<a href="#Back_to_top">Back to the top</a>

<a name="Nested_contexts">
### Seeing the nested contexts

The `nesting` command displays the currently open contexts and their nesting level.

Example:

```
pry(Grit::Git::CommandFailed):3> nesting
Nesting status:
--
0. main (Pry top level)
1. Grit
2. Grit::Git
3. Grit::Git::CommandFailed
pry(Grit::Git::CommandFailed):3>
```

<a href="#Back_to_top">Back to the top</a>

<a name="Jump_to_context">
### Jump to another context

Using the `jump-to` command in concert with the `nesting` command we can identify an earlier context to jump back to; all contexts between the current and the target are exited.

Example:

```
pry(Grit::Git::CommandFailed):3> nesting
Nesting status:
--
0. main (Pry top level)
1. Grit
2. Grit::Git
3. Grit::Git::CommandFailed
pry(Grit::Git::CommandFailed):3> jump-to 1
=> Grit::Git
pry(Grit):1> nesting
Nesting status:
--
0. main (Pry top level)
1. Grit
pry(Grit):1>
```

<a href="#Back_to_top">Back to the top</a>

<a name="Exit_with_value">
### Exit a context with a value

Sometimes it can be useful to exit a context with a user-provided value. This is especially useful when Pry is invoked at runtime as the exit value of the Pry session can be used to determine program flow.

Note that using `exit` only goes back one nesting level, it doesn't exit Pry altogether. So `exit` is equivalent to `cd ..` except that it can return a user-provided a value.

Example:

```
pry(Grit):1> exit "hello world"
=> "hello world"
pry(main)> _
=> "hello world"
pry(main)>
```

<a href="#Back_to_top">Back to the top</a>

<a name="Exit_all">
### Exit all nested contexts and return to the calling process

The `exit-all` command is normally used when Pry is invoked at runtime by a running program. Entering `exit-all` will break out of all nested contexts and return to the calling process, the program that invoked Pry will then continue its execution. Note that `exit-all` also accepts an optional value argument and will return with this value (as in the case of `exit`).

Aliases: `!!@`

Example:

```
pry(Pry::CommandProcessor):2> exit-all 5
# Returns to calling process here with the value 5
```

<a href="#Back_to_top">Back to the top</a>

<a name="Exit_program">
### Exit the program completely

The `exit-program` command ends the current program, including the program that invoked the Pry session. This command is equivalent  to running the Ruby `exit` method which raises the `SystemExit` exception.

Aliases: `!!!`

Example:

```
pry(Pry::CommandProcessor):2> !!!
crow:pry john$
```

<a href="#Back_to_top">Back to the top</a>

