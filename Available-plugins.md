<a name="Back_to_top">
### Quick Menu:

1. <a href="https://github.com/nixme/pry-debugger"><span class="octicon octicon-code"></span></a> / <a href="#pry-debugger">pry-debugger</a>
2. <a href="https://github.com/deivid-rodriguez/pry-byebug"><span class="octicon octicon-code"></span></a> / <a href="#pry-byebug">pry-byebug</a>
3. <a href="https://github.com/pry/pry-coolline"><span class="octicon octicon-code"></span></a> / <a href="#pry-coolline">pry-coolline</a>
4. <a href="https://github.com/mon-ouie/pry-remote"><span class="octicon octicon-code"></span></a> / <a href="#pry-remote">pry-remote</a>
5. <a href="https://github.com/simulacre/pry-remote-em"><span class="octicon octicon-code"></span></a> / <a href="#pry-remote-em">pry-remote-em</a>
6. <a href="https://github.com/pry/pry-stack_explorer"><span class="octicon octicon-code"></span></a> / <a href="#pry-stack_explorer">pry-stack_explorer</a>
7. <a href="https://github.com/pry/pry-exception_explorer"><span class="octicon octicon-code"></span></a> / <a href="#pry-exception_explorer">pry-exception_explorer</a>
8. <a href="https://github.com/envygeeks/pry-vterm_aliases"><span class="octicon octicon-code"></span></a> / <a href="#pry-vterm_aliases">pry-vterm_aliases</a>
9. <a href="https://github.com/ConradIrwin/pry-syntax-hacks"><span class="octicon octicon-code"></span></a> / <a href="#pry-syntax-hacks">pry-syntax-hacks</a>
10. <a href="https://github.com/ConradIrwin/pry-em"><span class="octicon octicon-code"></span></a> / <a href="#pry-em">pry-em</a>
11. <a href="https://github.com/kyrylo/pry-theme/"><span class="octicon octicon-code"></span></a> / <a href="#pry-theme">pry-theme</a>
12. <a href="https://github.com/ariabov/pry-toys/"><span class="octicon octicon-code"></span></a> / <a href="#pry-toys">pry-toys</a>
13. <a href="https://github.com/baweaver/pry-macro"><span class="octicon octicon-code"></span></a> / <a href="#pry-macro">pry-macro</a>

<a name="pry-debugger">
<h2>pry-debugger</h2>
Author: <a href="https://github.com/nixme/">Nixme</a>
Ruby versions: 1.9 MRI

<a href="https://github.com/nixme/pry-debugger">Pry-debugger</a> is a great third-party plugin that provides the long-awaited `next` ,`step` and `continue`
commands to Pry. Once this gem is installed, you invoke Pry as normal, however entering `next` will advance execution along one line:

```ruby
[1] (pry) main: 0> next

From: ./y.rb @ line 5 in Object#hello:

    1: require 'pry-debugger'
    2:
    3: def hello
    4:   binding.pry
 => 5:   x = 20
    6: end
    7:
    8: hello
```

<strong>The project is still under development and has some work to go (namely thread-safety)</strong> but this gem, together with pry-stack_explorer
provides a very capable alternative to ruby-debug, and should satisfy many user's needs for basic debugging primitives.

<a href="#Back_to_top">Back to top</a>

<a name="pry-byebug">
<h2>pry-byebug</h2>
Author: <a href="https://github.com/deivid-rodriguez/">deivid-rodriguez</a>
Ruby versions: 2.0+ MRI 

<a href="https://github.com/deivid-rodriguez/pry-byebug">Pry-byebug</a> is a fork of pry-debugger. It works just like 'pry-debugger' but overcomes its problems with Ruby 2.0.

<a href="#Back_to_top">Back to top</a>

<a name="pry-coolline">
<h2>pry-coolline</h2>
Author: <a href="https://github.com/mon-ouie">Mon_Ouie</a>
Ruby versions: 1.9.2+ MRI

<a href="https://github.com/pry/pry-coolline">Pry-coolline</a> is a nifty little Readline replacement that takes advantage of the new stdlib io-console
library to provide live syntax highlighting for user input. It's unfortunately limited to Ruby versions 1.9.2+ and MRI, but generally works well.

<a href="#Back_to_top">Back to top</a>

<a name="pry-remote">
<h2>pry-remote</h2>
Author: <a href="https://github.com/mon-ouie">Mon_Ouie</a>

<a href="https://github.com/mon-ouie/pry-remote">Pry-remote</a> (along with its cousin pry-remote-em) enables you to start instances of Pry in a running
program and connect to those instances over a network or the Internet. Once connected you can interact with the internal state of the program. This
plugin comes into its own when used with tools such as <a href="http://pow.cx/">Pow</a>, enabling you to get a Pry session in places not normally
possible. pry-remote is also notable for having <a href="https://github.com/nixme/pry-nav">pry-nav</a> support.

We set up the server as follows:

```ruby
require 'pry-remote'

class Foo
  def initialize(x, y)
    binding.remote_pry
  end
end

Foo.new 10, 20
```

<a href="#Back_to_top">Back to top</a>

<a name="pry-remote-em">
<h2>pry-remote-em</h2>
Author: <a href="https://github.com/simulacre">simulacre</a>
Ruby versions: 1.9.2+ MRI

<a href="https://github.com/simulacre/pry-remote-em">Pry-remote-em</a> is a sophisticated EventMachine-based alternative to pry-remote. It adds user
authentication and SSL support along with tab-completion and paging. It also allows multiple clients to connect to the same server, and multiple servers
to run on the same computer and even within the same process. `pry-remote-em` is one of the most exciting projects in the Pry ecosystem, as it opens up
possibilities for multi-user remote-debugging/exploration, as well as educational applications. It is also just fun to interact with other programmers in
a live environment. One limitation of `pry-remote-em` at the moment is the lack of pry-nav support, but this will be added in the future.

Starting the pry-remote-em server:

```ruby
require 'pry-remote-em/server'

class Foo
  def initialize(x, y)
    binding.remote_pry_em
  end
end

EM.run { Foo.new 10, 20 }
```

<a href="#Back_to_top">Back to top</a>

<a name="pry-stack_explorer">
<h2>pry-stack_explorer</h2>
Author: <a href="https://github.com/banister">banisterfiend</a>
Ruby versions: 1.9.2+ MRI

<a href="https://github.com/pry/pry-stack_explorer">Pry-stack_explorer</a>  is a powerful plugin that enables navigation of your program's call-stack. From
the point a Pry session is started, you can move up the stack through parent frames, examine state, and even evaluate code. Unlike some other debuggers,
pry-stack_explorer incurs no runtime cost and enables navigation right up the call-stack to the birth of the program. Together with the
<a href="https://github.com/nixme/pry-nav">pry-nav</a> plugin, it should provide the user with a fairly complete and fast debugging experience in
Ruby 1.9.2+ MRI. Pry-stack_explorer provides the `show-stack` comand as well as `up` and `down`

```ruby
[1] (pry) main: 0> show-stack

Showing all accessible frames in stack (5 in total):
--
=> #0 [method] gamma <Object#gamma()>
 #1 [method] beta <Object#beta()>
 #2 [method] alpha <Object#alpha()>
 #3 [eval] <main>
 #4 [top] <main>
```

<a href="#Back_to_top">Back to top</a>

<a name="pry-exception_explorer">
<h2>pry-exception_explorer</h2>
Author: <a href="https://github.com/banister">banisterfiend</a>
Ruby versions: 1.9.2+ MRI

<a href="https://github.com/pry/pry-exception_explorer">Pry-exception_explorer</a> is an interactive error console for MRI Ruby 1.9.2+ inspired by the
<a href="https://github.com/avdi/hammertime">Hammertime</a> gem, which was in turn inspired by consoles found in the Lisp and Smalltalk environments. Unlike
the Hammertime gem, we are dropped into the actual context of the exception (with full access to local state) and can even walk the stack (using
pry-stack_explorer, discussed above) to isolate the cause of the exception. Rudimentary support for some C-level exceptions is also provided and activated
with a command line switch. Another feature of pry-exception_explorer is the ability to define exactly when it kicks-in. This can be as simple as specifying
an exception type, or as sophisticated as an assertion over the entire state of the stack. The <a href="https://github.com/banister/plymouth">Plymouth</a> gem
works by defining a number of stack assertions for each of the testing libraries it supports. In the example below, we configure a stack assertion so that
exception explorer starts when an ArgumentError is raised, but only if the exception context is an instance of MyClass and the parent's context is an instance
of MyCallingClass:

```ruby
EE.intercept do |frame, ex|
  ex.is_a?(ArgumentError) && frame.klass.is_a?(MyClass)) &&
  frame.prev.klass.is_a?(MyCallingClass)
end
```

However, this plugin has been deprecated in favor of
<a href="https://github.com/ConradIrwin/pry-rescue">pre-rescue</a>.

<a href="#Back_to_top">Back to top</a>

<a name="pry-vterm_aliases">
<h2>pry-vterm_aliases</h2>
Author: <a href="https://github.com/envygeeks">EnvyGeeks</a>
Ruby versions: 1.8.7+, 1.9+

<a href="https://github.com/envygeeks/pry-vterm_aliases">Pry-VTerm_Aliases</a> brings your bash and zsh aliases into Pry as known shell commands.

<a href="#Back_to_top">Back to top</a>

<a name="pry-syntax-hacks">
<h2>pry-syntax-hacks</h2>
Author: <a href="https://github.com/ConradIrwin">Conrad Irwin</a>
Ruby versions: all

<a href="https://github.com/ConradIrwin/pry-syntax-hacks">Pry-syntax-hacks</a> adds some syntactic sugar to Pry. Most usefully it allows you to look at instance variables of objects: `user.@password`, call private/protected methods on objects: `user.!hash_password('test')`. It also lets you access methods: `passwords.map user.&hash_password`, and access variables in previously active pry bindings (a.la. `cd`): `puts ../a`.

<a href="#Back_to_top">Back to top</a>

<a name="pry-em">
<h2>pry-em</h2>
Author:  <a href="https://github.com/ConradIrwin">Conrad Irwin</a>
Ruby versions: all

<a href="https://github.com/ConradIrwin/pry-em">Pry-em</a> adds an `em:` command which allows you to run code in an <a href="http://rubyeventmachine.com/">EventMachine</a> context. It also waits for asynchronous operations to complete, and binds to the `callback` and `errback` of deferrables.

<a href="#Back_to_top">Back to top</a>

<a name="pry-theme">
<h2>pry-theme</h2>
Author:  <a href="https://github.com/kyrylo/">Kyrylo Silin</a><br />
Ruby versions: all

<a href="https://github.com/kyrylo/pry-theme/">Pry Theme</a> plugin helps you to customize your Pry colors via `prytheme` files. It adds `pry-theme` command, which allows you to test themes on the fly and and install new ones.

Put your Pry theme in `~/.pry/themes` directory and set it up in your config:

```ruby
# ~/.pryrc
Pry.config.theme = "theme-name"
```

<a href="#Back_to_top">Back to top</a>

<a name="pry-toys">
<h2>pry-toys</h2>
Author:  <a href="https://github.com/ariabov/">Alex Riabov</a><br />
Ruby versions: all

<a href="https://github.com/ariabov/pry-toys/">Pry Toys</a> adds easy ways to create complex throwaway Ruby object in __pry__. Now you can quickly create __Array__ of Floats:

```ruby
Array.toy(3, Float) # => [1.0, 2.0, 3.0]
```

or __Hash__ with 300 keys:    

```ruby    
Hash.toy(300) # => { a: 1, b: 2, ..., kn: 300 }
```

or __String__ with 2 words:

```ruby
String.toy(2) # => "ttttttt oooo"
```

After gem is installed, these toy / throwaway Ruby objects are going to be available for creation when __pry__ is started. To learn more about other arguments you can use to customize toy objects, click <a href="https://github.com/ariabov/pry-toys/">here</a>

<a href="#Back_to_top">Back to top</a>

<a name="pry-macro">
<h2>pry-macro</h2>
Author:  <a href="https://github.com/baweaver/">Brandon Weaver</a><br />
Ruby versions: all

<a href="https://github.com/baweaver/pry-macro">Pry Macro</a> allows you to record a workflow, define a command, and save macros to your .pryrc. This works with both plain ruby and pry commands.

```ruby
[1] pry(main)> record
[2] pry(main)> 1
=> 1
[4] pry(main)> ls
self.methods: inspect  to_s
locals: _  __  _dir_  _ex_  _file_  _in_  _out_  _pry_

[5] pry(main)> stop -n testing -d 'A test command!'
```

Run it like any other command:

```ruby
[6] pry(main)> testing
=> 1
self.methods: inspect  to_s
locals: _  __  _dir_  _ex_  _file_  _in_  _out_  _pry_
```

Like it? You can save it and have it automatically append to your PryRC:

```ruby
[10] pry(main)> save-macro testing
```

<a href="#Back_to_top">Back to top</a>