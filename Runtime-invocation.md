# Runtime invocation

**Overview**

Pry can be invoked in the middle of a running program. It opens a Pry
session at the point it's called and makes all program state at that
point available.


The runtime invocation features of Pry make it perfect for implementing a developer console for your application
or for using it as a lightweight debugger.

**Invoking on a binding**

The standard (and recommended) way to invoke Pry at runtime is to use
`binding.pry`. Starting Pry this way ensures that all local variables
and other relevant state (such as [default definee and
cref](http://yugui.jp/articles/846)) are inherited by the session.

Note that we can put `binding.pry` _anywhere_ in our program at the
point we want the session to start, and the `self` of the session will
be the self at that point.

When the session ends the program continues with any modifications you made to it.

Example:

code:
```ruby
# test.rb
require 'pry'

class A
  def hello() puts "hello world!" end
end

a = A.new

# start a REPL session
binding.pry

# program resumes here (after pry session)
puts "program resumes here."
```

Pry session:

```
pry(main)> a.hello
hello world!
=> nil
pry(main)> def a.goodbye
pry(main)*   puts "goodbye cruel world!"
pry(main)* end
=> nil
pry(main)> a.goodbye
goodbye cruel world!
=> nil
pry(main)> exit

program resumes here.
```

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
