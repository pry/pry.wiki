# Runtime invocation

**Overview**

Pry can be invoked in the middle of a running program. It opens a Pry
session at the point it's called and makes all program state at that
point available.

**Invoking on a binding**

The standard (and recommended) way to invoke Pry at runtime is to use
`binding.pry`. Starting Pry this way ensures that all local variables
and other relevant state (such as [default definee and
cref](http://yugui.jp/articles/846)) are inherited by the session.

Note that we can put `binding.pry` _anywhere_ in our program at the
point we want the session to start, and the `self` of the session will
be the implicit self at that point.

Example:

**Invoking on an object**
 sfsd

**Customizing your runtime session**

**whereami command**

**edit-method**



**runtime use cases**

debugging
hotpatching
interactive development

link to screencast
