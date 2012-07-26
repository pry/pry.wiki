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

- Will have some snazzy UI things.
  * `,,e` added to the end of a line like `? Foo.bar` to act like `edit-method Foo.bar`
  * `,,e` by itself will be `edit --current`
  * `r` will act like zsh's `r`: Repeating previous command.
  * …
- pry-nav, pry-stack_explorer, and pry-exception_explorer to make the runtime
  env more maneuverable.
- pry-git for git stuff.
- pry-vterm_aliases to reduce the need to drop back to the shell
- pry-theme to homogenize syntax highlighting between REPL and text editor
  (e.g., the vim-default theme).

The Future
----------

Some things that might happen:

- It could become standard practice to make processes have a pry-remote
  backdoor for debugging/runtime-feature-addition.
- `pry-exception_explorer` could be ready at all times, with an interface similar to the menu provided by the `hammertime` gem.
