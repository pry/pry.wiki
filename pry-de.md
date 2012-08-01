pry-de
======

No, it's not a pry with sauerkraut: It's the Pry Development Environment, silly!

If you've never played with Smalltalk, I recommend spending a weekend goofing around with Squeak. It's very advanced in some ways that us traditional-environment dorks have yet to be. Let's bridge that gap. Pry is the best starting point we have, I think.

Basic Ideas
-----------

0. It's all runtime, compiletime, edittime, whatever. It's just time.
0. It's all programmer, user, whatever. There's just a machine and some people.  A faulty assumption in the code throws the user a potential debugging path, not a "Gee, we're sorry.  Something bad happened."
0. Editing is method-based. Files are an arbitrary storage detail. The whole codebaseis otherwise known by the environement. Pry is already really good on this one with the tabcompletion, cd, etc. It's just that edit/recompile loop I want tightened.  
0. Everything should be TDD-aware. Hopping between test and code should be a
non-speedbump. They're two faces of the same coin.

Implementation:
---------------

- We need the `edit` command to:
  * Tabcomplete filenames
  * edit classes as well as methods (and give a good interface for when the
    class is scattered, i.e., reopoened or dynamically created somehow)
  * Somehow be test/spec-aware. Like `edit -t SomeClass` brings you to the
    spec for it. This might require a mapping somewhere. Or maybe it's time to
    start putting tests inline with the implementation?
- After you sketch out some code interactively it should be easy to attach
  that code as a method inside an actual file. (In fact, it should maybe be
  the default behavior of `edit` that it only works in a scrap space then
  syncs with the file. If you spend too much time camped out in the editor you
  lose the REPL power.)
- The `,,e` commandable:
  * `,,e` added to the end of a line like `? Foo.bar` to act like `edit-method Foo.bar`
  * `,,e` by itself will be `edit --current`
- `r` will act like zsh's `r`: Repeating previous command.
    - Already done: `Pry.commands.alias_command 'r', 'history --replay -1'`
- `pry-debugger` for stepping
  * `Pry.commands.alias_command 'c', 'continue'`
  * `Pry.commands.alias_command 's', 'step'`
  * `Pry.commands.alias_command 'n', 'next'`
  * Also need a good way to start stepping when interactive. Currently I
    `def xx; binding.pry; do_what_i_want_to_trace end; xx` but it should be
    better. pry-debugger actually lets you set breakpoints, but this doesn't
    work for interactive stuff.
- pry-stack_explorer, and pry-exception_explorer to make the runtime
  env more maneuverable.
- pry-git for git stuff.
- pry-vterm_aliases to reduce the need to drop back to the shell
- pry-theme to homogenize syntax highlighting between REPL and text editor
  (e.g., the vim-default theme).

Explanation
-----------

Some of this stuff is simply a matter of teaching users how to use the Pry (and Ruby (and shell)) they already have. For example, check out readline's excellent Alt+Shift+_ binding to immediately insert the token from the previous line. (Note, this is [possible with vi keys as well](https://github.com/sharpsaw/vim-dots/blob/master/.inputrc).) 

The Future
----------

Some things that might happen:

- It could become standard practice to make processes have a pry-remote
  backdoor for debugging/runtime-feature-addition.
- `pry-exception_explorer` could be ready at all times, with an interface similar to the menu provided by the `hammertime` gem.
