<a name="Back_to_top">

### Quick Menu:

1. <a href="#pry-byebug">pry-byebug</a> / [code](https://github.com/deivid-rodriguez/pry-byebug)
2. <a href="#pry-coolline">pry-coolline</a> / [code](https://github.com/pry/pry-coolline)
3. <a href="#pry-remote">pry-remote</a> / [code](https://github.com/mon-ouie/pry-remote)
4. <a href="#pry-remote-em">pry-remote-em</a> / [code](https://github.com/simulacre/pry-remote-em)
5. <a href="#pry-stack_explorer">pry-stack_explorer</a> / [code](https://github.com/pry/pry-stack_explorer)
6. <a href="#pry-exception_explorer">pry-exception_explorer</a> / [code](https://github.com/pry/pry-exception_explorer)
7. <a href="#pry-vterm_aliases">pry-vterm_aliases</a> / [code](https://github.com/envygeeks/pry-vterm_aliases)
9. <a href="#pry-em">pry-em</a> / [code](https://github.com/ConradIrwin/pry-em)
10. <a href="#pry-theme">pry-theme</a> / [code](https://github.com/kyrylo/pry-theme)
11. <a href="#pry-toys">pry-toys</a> / [code](https://github.com/ariabov/pry-toys)
12. <a href="#pry-macro">pry-macro</a> / [code](https://github.com/baweaver/pry-macro)
13. <a href="#pry-debugger">pry-debugger</a> / [code](https://github.com/nixme/pry-debugger)
15. <a href="#pry-inline">pry-inline</a> / [code](https://github.com/seikichi/pry-inline)
16. <a href="#pry-loudmouth">pry-loudmouth</a> / [code](https://github.com/sagotsky/pry-loudmouth)
17. <a href="#pry-debugger-jruby">pry-debugger-jruby</a> / [code](https://github.com/ivoanjo/pry-debugger-jruby)
18. <a href="#pry-shell">pry-shell</a> / [code](https://github.com/meinac/pry-shell)
19. pry-nav / [code](https://github.com/nixme/pry-nav)
20. <a href="#pry-byetypo">pry-byetypo</a> / [code](https://github.com/morissetcl/pry-byetypo)

#### Currently non-functional
8. <a href="#pry-syntax-hacks">pry-syntax-hacks</a> / [code](https://github.com/ConradIrwin/pry-syntax-hacks) [issue](https://github.com/ConradIrwin/pry-syntax-hacks/issues/3)
14. <a href="#pry-state">pry-state</a> / [code](https://github.com/SudhagarS/pry-state) [issue](https://github.com/SudhagarS/pry-state/issues/16)
18. <a href="#pry-auto_benching">pry-auto_benching</a> / [code](https://github.com/estum/pry-auto_benching) [issue](https://github.com/estum/pry-auto_benching/issues/1)


<a name="pry-byebug">
<h2>pry-byebug</h2>
Author: <a href="https://github.com/deivid-rodriguez/">deivid-rodriguez</a>
Ruby versions: 2.0+ MRI 

Adds `next` ,`step`, `finish` and `continue` commands to Pry for stepping
through your program's code and `up`, `down` and `frame` commands for callstack
navigation.

```ruby
[1] (pry) main: 0> step

From: ./y.rb @ line 4 in Object#hello:

    1: require 'pry-byebug'
    2:
    3: def hello
 => 4:   puts 'Hello'
    5: end
    6:
    7: binding.pry
    8: hello
```
For Ruby 1.9 alternatives, checkout [pry-debugger](#pry-debugger) and
[pry-stack_explorer](#pry-stack_explorer)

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
Ruby 1.9.2+ MRI. Pry-stack_explorer provides the `show-stack` command as well as `up` and `down`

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
<a href="https://github.com/ConradIrwin/pry-rescue">pry-rescue</a>.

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

<a name="pry-debugger">
<h2>pry-debugger</h2>
Author: <a href="https://github.com/nixme/">Nixme</a>
Ruby versions: 1.9 MRI

This is the old debugging plugin for Ruby 1.9. Still useful to aid upgrading or
for legacy code.

<a href="#Back_to_top">Back to top</a>

<a name="pry-state">
<h2>pry-state</h2>
Author: <a href="https://github.com/SudhagarS/">Sudhagar</a>
Ruby versions: 2.0+ MRI 

<a href="https://github.com/SudhagarS/pry-state">Pry State</a> lets you can see the values of the instance and local variables in a pry session.

```ruby
[1] pry(#<UsersFetcherService>)> n

From: /Users/sudhagars/Projects/authentication-service/app/services/users_fetcher_service.rb @ line 17 UsersFetcherService#fetch:

    11: def fetch
    12:   a = 'dummy string'
    13:   b = ['dummy', 'array']
    14:   binding.pry
    15:   apply_access_type_filter
    16:   apply_third_party_filter
 => 17:   reject_protected_auth
    18:   sort_auths
    19:   auths
    20: end

@user                    #<User:0x007fd7da194790>
@access_type_filter      "owner"
@third_party_filter      len:0 []
@auths                   len:3 [#<Auth:0x007fd7d6fb55a8 @new_record=false, @attrib...
a                        "dummy string"
b                        len:2 ["dummy", "array"]
```

<a name="pry-inline">
<h2>pry-inline</h2>
Author: <a href="https://github.com/seikichi/">seikichi</a>
Ruby versions: 2.0+ MRI

<a href="https://github.com/seikichi/pry-inline">Pry Inline</a>
enables the inline variables view like <a href="https://www.jetbrains.com/ruby/help/inline-debugging.html">RubyMine</a>.

```ruby
From: /Users/seikichi/src/book/ror-tutorial/sample_app/app/controllers/users_controller.rb @ line 54 UsersController#following:
   49: def following
   50:   @title = "Following" # @title: "Following"
   51:   @user = User.find(params[:id]) # @user: #<User id: 1751, name: "Person 68", email: "person_68@example.com", created_at: "2015-09-20 05:58:40", updat
   52:   @users = @user.followed_users.paginate(page: params[:page]) # @users: #<ActiveRecord::AssociationRelation [#<User id: 1752, name: "Person 69", email
   53:   binding.pry
=> 54:   render 'show_follow'
   55: end

[1] pry(#<UsersController>)>
```

<a href="#Back_to_top">Back to top</a>

<a name='pry-loudmouth'>
  <h2>pry-loudmouth</h2>
</a>

Author: <a href="https://github.com/sagotsky/">sagotsky</a>
Ruby versions: 2.0+ MRI

<a href="https://github.com/sagotsky/pry-loudmouth">Pry Loudmouth</a> makes pry
sessions more visible.  It changes the process title and emits an alarm
character whenever the session begins.   

<a href="#Back_to_top">Back to top</a>

<a name="pry-debugger-jruby">
<h2>pry-debugger-jruby</h2>
Author: <a href="https://github.com/ivoanjo/">ivoanjo</a>
Ruby versions: JRuby 9.1.3.0+ 

[pry-debugger-jruby](https://gitlab.com/ivoanjo/pry-debugger-jruby) is a Pry debugging gem with JRuby support. Similarly to <a href="#pry-byebug">pry-byebug</a> above, it adds the `next` ,`step`, `finish` and `continue` commands to Pry for stepping through your program's code and the `break` command to set breakpoints.

```ruby
    3: def hello
    4:   puts 'Hello'
    5: end
    6: 
    7: binding.pry
 => 8: hello

[1] pry(main)> step

From: y.rb @ line 4 Object#hello:

    3: def hello
 => 4:   puts 'Hello'
    5: end
```

<a name="pry-auto_benching">
<h2>pry-auto_benching</h2>
Author: <a href="https://github.com/r-obert/">r-obert</a>; resurrected by <a href="https://github.com/estum/">estum</a>
Ruby versions: 2.1+ MRI

[pry-auto_benching.rb](https://github.com/estum/pry-auto_benching) automatically benchmarks input 
given to Pry.<br>

```
[7] pry(main)> sleep 0.2
=> 0
[8] 0.2s (main)> Net::HTTP.get_response URI.parse('https://github.com')
=> #<Net::HTTPOK 200 OK readbody=true>
[9] 1.34s (main)> Net::HTTP.get_response URI.parse('https://www.ruby-lang.org')
=> #<Net::HTTPOK 200 OK readbody=true>
[10] 1.53s (main)>
```

<a href="#Back_to_top">Back to top</a>

<a name="pry-shell">
<h2>pry-shell</h2>
Author: <a href="https://github.com/meinac">Mehmet Emin Inac</a>

<a href="https://github.com/meinac/pry-shell">Pry-shell</a> Allows you to control multiple Pry sessions running on multiple processes via the standalone ruby process called `pry-shell`.

First, we need to spinoff our standalone `pry-shell` application, like so;

```sh
$ pry-shell
```

Then we instantiate the Pry session which can be managed by the `pry-shell` application as follows:

```ruby
require 'pry-shell'

class Foo
  def initialize(x, y)
    binding.pry_shell
  end
end

Foo.new 10, 20
```

The Pry session will be available under the `Available Sessions` menu on `pry-shell` application.

<a href="#Back_to_top">Back to top</a>

<a name="pry-byetypo">
<h2>pry-byetypo</h2>
Author: <a href="https://github.com/morissetcl/pry-byetypo">Clément Morisset</a>

<a href="https://github.com/morissetcl/pry-byetypo">Pry-byetypo</a> autocorrects typos in your Pry console.

This plugin captures exceptions that may arise from typos and deduces the correct command based on your database information and session history.

##### Before

```ruby
[2] pry(main)> Usert.last
NameError: uninitialized constant Usert
from (pry):2:in `__pry__'
[3] pry(main)>
```

##### After

```ruby
[1] pry(main)> Usert.last
I, [2024-01-13T20:00:16.280710 #694]  ERROR -- : uninitialized constant Usert
I, [2024-01-13T20:00:16.281237 #694]  INFO -- : Running: User.last
=> #<User id: 1, email: "yo@email.com">
```



<a href="#Back_to_top">Back to top</a>
