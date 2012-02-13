Roughly a year ago I wrote my <a href="http://banisterfiend.wordpress.com/2011/01/27/turning-irb-on-its-head-with-pry/">first article</a> introducing Pry to the Ruby world. Back then Pry was a very a different creature:  just a simple runtime variant of IRB with a few added extras. In the year that's passed Pry has blossomed, radiating out in a number of  interesting directions. In fact Pry is no longer a single project, but has become an ecosystem of plugins and spinoff projects. This blog post will attempt to describe the current state of the Pry ecosystem, provide a brief synopsis of some of the plugins available, and attempt to chart the course of future development.
<h1>The 0.9.8 release</h1>
Version 0.9.8 is the most recent stable Pry release (as at Feb 2012). While this release is primarily concerned with refactoring internals (i.e providing an <a href="https://github.com/pry/pry/wiki/Custom-commands">enhanced command system</a>) it also boosts Pry's code-sharing/saving capabilities. It is now possible to <a href="https://gist.github.com/1796355">gist</a> most content from the REPL, or, if you choose, <a href="https://gist.github.com/1796710">save</a> it to a file.

As mentioned, most of the work for this release went into rejigging internals and providing new APIs for plugins, in fact many of the plugins discussed below require version 0.9.8 to function.
<h1>Plugins</h1>
A plugin is simply a gem that begins with the `pry-` prefix. If Pry detects installed gems with this prefix it will load them automatically at startup. You can read more about plugins <a href="https://github.com/pry/pry/wiki/Plugins">here</a>.
<h2>pry-nav</h2>
Author: <a href="https://github.com/nixme/">Nixme</a>

<a href="https://github.com/nixme/pry-nav">Pry-nav </a>is a great third-party plugin that provides the long-awaited `next` ,`step` and `continue` commands to Pry. Once this gem is installed, you invoke Pry as normal, however entering `next` will advance execution along one line:

```ruby
[1] (pry) main: 0> next

From: ./y.rb @ line 5 in Object#hello:

    1: require 'pry-nav'
    2:
    3: def hello
    4:   binding.pry
 => 5:   x = 20
    6: end
    7:
    8: hello
```

The project is still under development and has some work to go (namely thread-safety) but this gem, together with pry-stack_explorer (mentioned later) provide a very capable alternative to ruby-debug, and should satisfy many user's needs for basic debugging primitives.
<h2>pry-coolline</h2>
Author: <a href="https://github.com/mon-ouie">Mon_Ouie</a>

Ruby versions: 1.9.2+ MRI

<a href="https://github.com/pry/pry-coolline">Pry-coolline</a> is a nifty little Readline replacement that takes advantage of the new stdlib io-console library to provide live syntax highlighting for user input. It's unfortunately limited to Ruby versions 1.9.2+ and MRI, but generally works well. You can see a screenshot <a title="Coolline screenshot" href="http://dl.dropbox.com/u/26521875/coolline.png">here</a>
<h2>pry-remote</h2>
Author: <a href="https://github.com/mon-ouie">Mon_Ouie</a>

<a href="https://github.com/mon-ouie/pry-remote">Pry-remote </a>(along with its cousin pry-remote-em, discussed below) enables you to start instances of Pry in a running program and connect to those instances over a network or the Internet. Once connected you can interact with the internal state of the program.

This plugin comes into its own when used with tools such as <a href="http://pow.cx/">Pow</a>, enabling you to get a Pry session in places not normally possible. pry-remote is also notable for having <a href="https://github.com/nixme/pry-nav">pry-nav</a> support.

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

We can then connect to it using the `pry-remote` executable.
<h2>pry-remote-em</h2>
Author: <a href="https://github.com/simulacre">simulacre</a>

Ruby versions: 1.9.2+ MRI

<a href="https://github.com/simulacre/pry-remote-em">Pry-remote-em</a> is a very sophisticated EventMachine-based alternative to pry-remote (discussed above). It adds user authentication and SSL support along with tab-completion and paging. It also allows multiple clients to connect to the same server, and multiple servers to run on the same computer and even within the same process.

`pry-remote-em` is one of the most exciting projects in the Pry ecosystem, it opens up possibilities for multi-user remote-debugging/exploration, as well as educational applications. It is also just fun to interact with other programmers in a live environment, indeed a Ruby variant of the game <a href="http://en.wikipedia.org/wiki/Core_War">core war</a> could  easily be built on the `pry-remote-em` base.

One limitation of `pry-remote-em` at the moment is the lack of pry-nav support, but i'm sure this can be added in the future.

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

And similar to pry-remote, we  connect using the `pry-remote-em` executable.
<h2>pry-stack_explorer</h2>
Author: <a href="https://github.com/banister">banisterfiend</a>

Ruby versions: 1.9.2+ MRI

<a href="https://github.com/pry/pry-stack_explorer">Pry-stack_explorer</a>  is a powerful plugin that enables navigation of your program's  call-stack. From the point a Pry session is started, you can move up the stack through parent frames, examine state, and even evaluate code. Unlike some other debuggers, pry-stack_explorer incurs no runtime cost and enables navigation right up the call-stack to the birth of the program.

Together with the <a href="https://github.com/nixme/pry-nav">pry-nav</a> plugin, it should provide the user with a fairly complete and fast (much faster than <a href="https://github.com/mark-moseley/ruby-debug">ruby-debug</a>) debugging experience in Ruby 1.9.2+ MRI. Pry-stack_explorer provides the <a href="https://gist.github.com/ed0cd3c299ddbd912e6d">show-stack</a>, <a href="https://gist.github.com/ed0cd3c299ddbd912e6d">frame</a>, <a href="https://gist.github.com/56275912f7e51a7dbb9a">up,</a> and <a href="https://gist.github.com/56275912f7e51a7dbb9a">down</a> commands:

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
<h2>pry-exception_explorer</h2>
Author: <a href="https://github.com/banister">banisterfiend</a>

Ruby versions: 1.9.2+ MRI

<a href="https://github.com/pry/pry-exception_explorer">Pry-exception_explorer</a>  is an interactive error console for MRI Ruby 1.9.2+ inspired by the <a href="https://github.com/avdi/hammertime">Hammertime</a> gem, which was in turn inspired by consoles found in the Lisp and Smalltalk environments.

Unlike the Hammertime gem, we are dropped into the actual context of the exception (with full access to local state) and can even walk the stack (using pry-stack_explorer, discussed above) to isolate the cause of the exception. Rudimentary support for some C-level exceptions is also provided and activated with a command line switch.

Another feature of pry-exception_explorer is the ability to define exactly when it kicks-in. This can be as simple as specifying an exception type, or as sophisticated as an assertion over the entire state of the stack. The <a href="https://github.com/banister/plymouth">Plymouth</a> gem (discussed later) works by defining a number of stack assertions for each of the testing libraries it supports.

In the example below, we configure a stack assertion so that exception explorer starts when an ArgumentError is raised, but only if the exception context is an instance of MyClass and the parent's context is an instance of MyCallingClass:

```ruby
EE.intercept do |frame, ex|
  ex.is_a?(ArgumentError) && frame.klass.is_a?(MyClass)) &&
  frame.prev.klass.is_a?(MyCallingClass)
end
```
<h2>Ryanf</h2>
Author: Mr and Mrs Fitzgerland

This one smiles as he talks; behind his eyes
he sits in fields, huge expanse of sky overhead. He follows you
down logical corridors, to the ends of hallways, probing the strength
of your convictions, flinging up knots of sophistry to be
disentangled. At the end of each corridor, he shrugs and leaves you.
<h2>Asher</h2>
Author: Mr and Mrs Haig

This one is a glass-bead game player. He has worked
out the harmony between the disciplines; he bridges great tracts of
knowledge with weird epigrams. Every argument is a sub-text for
the text he is creating; he takes the form of your argument and draws
parallels with the leaf structure of lillies.
<h2>Cirwin</h2>
Author: Mr and Mrs Irwin

This one is a poet - to him it is a game. He is a master of technique; when argued
into a corner, he conflates the entire argument into a metaphor for
his point. He makes absurd analogies and claims: there has only ever
been one argument, that between silence and speech, and it is
unutterable.
<h2>Envygeeks</h2>
Author: Mr and Mrs Bedwell

This one is dark and smokes, he moves with an
air of danger. His eyes are quick and sad: his public stare meets your
private gaze. He is terse and dramatic, talks quickly, rents open
language like a wound, demands definitions, and frowns frequently.
<h2>Epitron</h2>
This one is small and intense; his vocabulary is the
archaeology of everyone he admires. Certain themes recur, sentence
structures repeat, he stops meeting your gaze - you see the jagged
outline of a neurosis.

<h2>Fowl</h2>
Then there is you- bored and luscious, one leg crossed over the other, flushed and licking your lips. Come home with me.

<h2>pry-rails</h2>
<h2>pry-doc</h2>
<h1>Spinoffs</h1>
<h2>Plymouth</h2>
<h2>pry_debug</h2>
<h2>binding_of_caller</h2>