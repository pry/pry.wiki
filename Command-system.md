# Command system

<a name="Back_to_top">
### Quick Menu:

* <a href="#Invoking_commands">Invoking commands</a>
* <a href="#Command_prefix">The command prefix</a>
* <a href="#Commandset">Command Sets</a>
* <a href="#Command_method">The `command` method (overview)</a>
* <a href="#Command_options">Command options</a>
* <a href="#Command_regexp">Regexp commands</a>
* <a href="#Command_interpolation">Command interpolation</a>
* <a href="#Command_utility">Command utility methods</a>
* <a href="#Command_import">The `import` method</a>
* <a href="#Command_import_from">The `import_from` methodd</a>
* <a href="#Command_delete">The `delete` method</a>
* <a href="#Command_run">The `run` method</a>
* <a href="#Command_alias">The `alias_command` method</a>
* <a href="#Command_desc">The `desc` method</a>
* <a href="#Command_conventions">Command conventions</a>
* <a href="#Command_example">Example commands</a>

[Back to Main Menu](https://github.com/pry/pry/wiki)

### Overview

The command system is a unique feature that sets Pry apart from other
REPLs. Pry commands are not methods, instead they are special strings that
are parsed and processed before normal Ruby code (giving them
precedence over normal Ruby code). Commands were chosen over methods for the following reasons:

* Command vs method conflicts are easier to resolve than method vs
  method conflicts.
* No monkeypatches or top-level methods required.
* Better scoping - Commands are *only* accessible within the REPL.
* Command syntax is nice, mimicking shell syntax.
* Commands can do things that methods cannot do: such as amending
  lines of input in the multi-line buffer.

<a name="Invoking_commands">
### Invoking commands

Simply enter the name of the command at the prompt with no preceding
space and the command will be invoked:

Example:

```
pry(main)> ls
_  _ex_  _pry_  _in_  _out_  _file_  _dir_
pry(main)>
```

If you want to prevent a command from being executed (to resolve a
method conflict, for example) then simply prefix a space before
your input:

Example:

```
pry(main)>  ls = "hello"
=> "hello"
pry(main)>  ls
=> "hello"
```

<a href="#Back_to_top">Back to top</a>

<a name="Command_prefix">
### The command prefix

As stated above, command evaluation takes precedence over normal Ruby
code execution. This precedence order should not normally be an issue, but if turns out
to be, you can define a `command prefix` - a short string that must be
prepended before a command to further disambiguate it from actual Ruby code.

Note that two commands ignore this prefix (for convenience)- [shell
commands](https://github.com/pry/pry/wiki/Shell-integration#Execute_shell_commands)
(strings prefixed by a `.`) and the ['clear input
buffer'
command](https://github.com/pry/pry/wiki/User-Input#Clear_input) -
`!`.

The `Pry.config.command_prefix` option defaults to `""` (no prefix).

Example:

```
pry(main)> Pry.config.command_prefix = "%"
=> "%"
pry(main)> ls
NameError: undefined local variable or method `ls' for main:Object
from (pry):2:in `<main>'
pry(main)> %ls
_  _ex_  _pry_  _in_  _out_  _file_  _dir_
pry(main)>
```

<a href="#Back_to_top">Back to top</a>

<a name="Commandset">
### Command sets

Commands are organized into command sets. We define a new command set
using `Pry::CommandSet.new`. We can optionally pass a block defining the commands we want in that set, if no block is passed we simply get an empty set (which we can
add commands to later).

Example:

```ruby
command_set = Pry::CommandSet.new do
  command "greet" do |name|
    output.puts "hello #{name}"
  end

  command "add5" do |num|
    output.puts "#{num.to_i + 5}"
  end
end
```

Command sets also allow you to define helper modules. These are
modules with auxillary methods for use by commands in that
set:

Example:

```ruby
command_set = Pry::CommandSet.new do
  command "greet" do |name|
    greet_person(name)
  end

  helpers do
    def greet_person(name)
      output.puts "hello #{name}"
    end
  end
end
```

<a href="#Back_to_top">Back to top</a>

<a name="Command_method">
### The `command` method (an overview)

The `command` method is an instance method of `Pry::CommandSet` and it
defines a new command.

The first parameter to `command` is the name of the command
and an optional second parameter is a description of the command.

The associated block defines the action to be performed. The number of
parameters in the block determine the number of parameters that will
be sent to the command (from the Pry prompt) when it is invoked (note
that all parameters that are received will be strings; if a parameter
is not received it will be set to nil).

The description of a command (which defaults to "No description." if
one is not provided) is what is displayed when the user enters
`help command_name`. It should be a brief description of the command
explaining its functionality. If more information is available (via
`command -h` for example) then this should be indicated in the description.

Please read [Customization and
configuration](https://github.com/pry/pry/wiki/Customization-and-configuration#wiki-Config_commands)
for information on how to use your command set from within Pry. The
examples below are elided for clarity.

Example:

Code:

```ruby
command "hello" do |x, y, z|
  output.puts "hello there #{x}, #{y}, and #{z}!"
end
```

Pry session:

```
pry(main)> help hello
No description.
pry(main)> hello john kilian rob
hello there john, kilian, and rob!
pry(main)>
```

<a href="#Back_to_top">Back to top</a>

<a name="Command_options">
### Command Options

The `command` method also accepts an options hash after the
description parameter, the supported options are as follows:

* **:keep_retval** (Boolean) — Whether or not to use return value of
the block for return of command or just to return `void` (the
default). If your command returns `void` even if it has :keep_retval set to true, the command will have no return value
and will show no eval output (e.g `=> result`)
* **:requires_gem** (Array<String>) — Whether this command is an optional command contingent upon any gem dependencies. If it is and dependencies not met then command is disabled and a stub proc giving instructions to install command is provided. Note only use this option if you want your command to be optional; use of this option should be rare.
* **:interpolate** (Boolean) — Whether string `#{}` based interpolation is applied to the command arguments before executing the command. Defaults to true.
* **:use_prefix** (Boolean) — Whether or not the command responds to the <a href="#Command_prefix">command prefix</a> config option. Defaults to true.
* **:listing** (String) — The listing name of the command. That is the name by which the command is looked up by `help` and by `show-command`. Necessary for regex based commands.

Example: With a description and keeping the return value

code:

```ruby
command "add-numbers", "Add a list of numbers", :keep_retval => true do |*args|
  args.map(&:to_i).inject(&:+)
end
```

Pry session:

```
pry(main)> help add-numbers
Add a list of numbers
pry(main)> add-numbers 1 2 3 4 5
=> 15
pry(main)>
```

<a href="#Back_to_top">Back to top</a>

<a name="Command_regexp">
### Regexp commands

As well as strings, commands can be regular expressions. When the
command is a regular expression the capture groups are passed as
parameters into the associated command block. Note that the capture
groups are passed to the block before the ordinary parameters.

Example:

Code:

```ruby
command /name (\w+) age (\d+)/, "regex command", :listing => "name-age" do |name, age, other|
  output.puts "Your name is #{name}"
  output.puts "Your age is #{age}"
  output.puts "other parameter is #{other}"
end
```

Pry session:

```
pry(main)> help name-age
regex command
pry(main)> name Kilian age 15 other_parameter
Your name is Kilian
Your age is 15
other parameter is other_parameter
pry(main)>
```

From above, it is important to provide a `:listing` option when
defining Regexp commands, without a `:listing` it is impossible to
look up the command in `help` and `show-command`.

<a href="#Back_to_top">Back to top</a>

<a name="Command_interpolation">
### Command Interpolation

As discussed cursorily in [accessing the system
shell](https://github.com/pry/pry/wiki/Shell-Integration#Execute_shell_commands) we can
directly interpolate Ruby code into commands through the use of the
standard `#{}` syntax.

If you do not wish your command to support interpolation then simply pass the `:interpolation => false` option when defining the command.

Example:

```
pry(main)> x = "Pry#rep"
=> "Pry#rep"
pry(main)> show-method #{x}

From: /Users/john/.rvm/gems/ruby-1.9.2-p180/gems/pry-0.9.2/lib/pry/pry_instance.rb @ line 191:
Number of lines: 6

def rep(target=TOPLEVEL_BINDING)
  target = Pry.binding_for(target)
  result = re(target)

  show_result(result) if should_print?
end
```

<a href="#Back_to_top">Back to top</a>

<a name="Command_utility">
### Command utility methods

All commands can access a few special methods:

* `output` -  The `output` method returns the `output` object for the
  active Pry session. Ensuring that your commands invoke `puts` on
  this rather than using the top-level `puts` will make sure that all your
  session `output` goes to the same place.
* `target` - The `target` method returns the `Binding` object for the
  active Pry session.
* `eval_string` - The cumulative lines of input for multi-line
  input. Modifying this modifies the input buffer (used by commands
  such as `amend-line`)
* `arg_string` - The full argument string to a command (before
  splitting).
* `captures` - The `Regexp` captures generated by <a href="#Command_regexp">Regexp commands</a>

Example:

Code:

```ruby
command "!", "Clear the input buffer. Useful if the parsing process goes wrong and you get stuck in the read loop." do
  output.puts "Input buffer cleared!"
  eval_string.replace("")
end
```

Pry session:

```
pry(main)> def hello
pry(main)*  puts "hello worlk!"
pry(main)* !
Input buffer cleared!
pry(main)>
```

<a href="#Back_to_top">Back to top</a>

<a name="Command_import">
### The `import` method

The `import` method is an instance method of `Pry::CommandSet` and it
imports one command set into another set.

It may be useful when you want the functionality provided by another
command set but do not want to modify that set.

Example:

```ruby
cs = Pry::CommandSet.new do
  import Pry::DefaultCommands::Input
  import Pry::ExtendedCommands::Experimental
end
```

<a href="#Back_to_top">Back to top</a>

<a name="Command_import_from">
### The `import_from` method

The `import_from` method enables you to specifically select which
commands will be copied across from another command set. Useful when
you only want a small number of commands and so importing and then
deleting would be inefficient. The first parameter to `import_from` is
the class to import from and the other paramters are the names of the
commands to import.

Example:

```ruby
cs = Pry::CommandSet.new do
  import_from Pry::Commands, "ls", "cd", "show-method"
  import Pry::ExtendedCommands::Experimental
end
```

<a href="#Back_to_top">Back to top</a>

<a name="Command_delete">
### The `delete` method

The `delete` method deletes a command or a group of commands. It can
be useful when importing from another command set and you wish to
keep only a portion of the imported commands.

Example:

```ruby
cs = Pry::CommandSet.new do
  import Pry::Commands
  delete "nesting", "jump-to"
end
```

<a href="#Back_to_top">Back to top</a>

<a name="Command_run">
### The `run` method

The `run` method invokes one command from within another. The first parameter is the name of the command to invoke and the remainder of the parameters will be passed on to the command being invoked:

Example:

```ruby
cs = Pry::CommandSet.new do
  import Pry::Commands
  command "ls-with-hello" do
    output.puts "hello!"
    run "ls"
  end
end
```

<a href="#Back_to_top">Back to top</a>

<a name="Command_alias">
### The `alias_command` method

The `alias_command` method creates an alias of a command. The first
parameter is the name of the new command, the second parameter is the
name of the command to be aliased; an optional third parameter is the
description to use for the alias. If no description is provided then
the description of the original command is used.

Example:

```ruby
cs = Pry::CommandSet.new do
  import Pry::Commands
  alias_command "help2", "help", "An alias of help"
end
```

<a href="#Back_to_top">Back to top</a>

<a name="Command_desc">
### The `desc` method

The desc method is used to give a command a new description. The first parameter is the name of the command, the second parameter is the description.

Example:

```ruby
cs = Pry::CommandSet.new do
  import Pry::Commands
  desc "ls", "I changed the description of ls"
end
```

<a href="#Back_to_top">Back to top</a>

<a name="Command_conventions">
### Command conventions

When you define your own commands and especially if you distribute
them as plugins it is important you follow a few conventions.

**Ensure all output goes to the `output` object**

Ensuring that you use `output.puts` and not just the top-level `puts`
allows all Pry output to be redirected by the user.

Example:

```ruby
command "greet" do |name|
  output.puts "hello #{name}"
end
```

**Provide non-color variation**

If your command uses colored output please ensure that you provide a
non-color variation. Use the `Pry.config.color` option to determine
whether color should be used.

```ruby
command "greet" do |text|
  output.puts Pry.config.color ? "\e[1m#{text}\e[0m" : text
end
```

**Use hyphens not underscores for long command names**

Commands are not methods, so to further distinguish them from
methods (and avoid conflict) it is recommended to segment long names
with hyphens rather than underscores.

```ruby
command "long-command-name" do
  output.puts "a long name"
end
```

**Provide a `listing` for Regexp commands**

<a href="#Command_regexp">Regexp commands</a> need a 'listing' name if they are to be looked up by
commands such as `help` and `show-command`.

Example:

```ruby
command /\.(.*)/, "Invoke a shell command", :listing => "shell-command" do |cmd|
  system(cmd)
end

```

**Use Slop for option parsing**

If your command needs to perform option parsing it is recommended you
use [Slop](http://github.com/injekt/slop). Also note that you need to
set the arguments to `*args`.

Example:

Code:

```ruby
command "hello", "Command to test options"  do |*args|
  Slop.parse!(args.compact) do |opt|
    opt.on :t, :test, "Testing options." do
      output.puts "Testing 1,2,3..."
    end
    opt.on :h, :help, "This message." do
      output.puts opt
    end
  end
end
```

Pry session:

```
pry(main)> help hello
Command to test options
pry(main)> hello -t
Testing 1,2,3...
pry(main)> hello -h
options:

    -t, --test      Testing options.
    -h, --help      This message.
pry(main)>
```

<a href="#Back_to_top">Back to top</a>

<a name="Command_example">
### Command examples

Let's pull a few things together and write a couple of interesting
example commands. Note these commands can be created just by typing
the code given below verbatim into a Pry session - they are being
defined on the active command set.

**First command**

For our first command let's replicate the Bash shell syntax for
replaying a line of history: `!<history_line>`

```ruby
Pry.commands.command(/!(\d+)/, "Replay a line of history", :listing => "!hist") do |line|
  run "history --replay #{line}"
end
```

Let's now use it:

```
pry(main)> hist --tail 6
893: puts 'midnight, beauty, vision, dies.'
894: ls -m
895: ls -i
pry(main)> !893
midnight, beauty, vision, dies.
=> nil
pry(main)>
```

**Second command**

For our second command let's implement the sed tool's `s/expr1/expr2`
substitution syntax.

```ruby
Pry.commands.command /s\/(.*?)\/(.*?)/ do |source, dest|
  eval_string.gsub!(/#{source}/) { dest }
  run "show-input"
end
```

Now let's see how it's used:

```
pry(main)> def hello(friends)
pry(main)*   puts "my friends i have come here to say hello"
pry(main)*   puts "hello is an unusual word, but is appropriate at a time like this"
pry(main)*   puts "when it has been so long since we last met"
pry(main)*   puts "before the dogs were put to sleep"
pry(main)* s/hello/goodbye
1: def goodbye(friends)
2:   puts "my friends i have come here to say goodbye"
3:   puts "goodbye is an unusual word, but is appropriate at a time like this"
4:   puts "when it has been so long since we last met"
5:   puts "before the dogs were put to sleep"
pry(main)* s/dogs/cats
1: def goodbye(friends)
2:   puts "my friends i have come here to say goodbye"
3:   puts "goodbye is an unusual word, but is appropriate at a time like this"
4:   puts "when it has been so long since we last met"
5:   puts "before the cats were put to sleep"
pry(main)* end
=> nil
```

<a href="#Back_to_top">Back to top</a>
