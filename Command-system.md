
# Command system

<a name="Back_to_top">
## Quick Menu:

* <a href="#Invoking_commands">Invoking commands</a>
* <a href="#Commandset">Command Sets</a>
* <a href="#Command_method">The `command` method</a>

[Back to Main Menu](https://github.com/pry/pry/wiki)

## Overview

The command system is a unique feature that sets Pry apart from other
REPLs. Pry commands are not methods, instead they are special strings that
are parsed and processed before normal Ruby code. Commands were chosen over methods for the following reasons:

* Command vs method conflicts are easier to resolve than method vs
  method conflicts.
* No monkeypatches or top-level methods required.
* Command syntax is nice, mimicking shell syntax.
* Commands can do things that methods cannot do: such as amending
  lines of input in the multi-line buffer.

<a name="Invoking_commands">
## Invoking commands

Simply enter the name of the command at the prompt with no preceding
space and the command will be invoked:

Example:

```
pry(main)> ls
["_", "_ex_", "_pry_", "inp", "out", "version"]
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

<a name="Commandset">
## Command sets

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
modules that define auxillary methods for use by commands in that
command set:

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

<a name="Command_method">
## The `command` method

### Overview

The `command` method is an instance method of `Pry::CommandSet` and it
defines a new command. The first parameter to `command` is the name of the command
and an optional second parameter is a description of the command. The
associated block defines the action to be performed. The number of
parameters in the block determine the number of parameters that will
be sent to the command (from the Pry prompt) when it is invoked. Note
that all parameters that are received will be strings; if a parameter
is not received it will be set to nil.

The description of a command (which defaults to "No description." if
one is not provided) is what is displayed wwhen the user enters
`help command_name`. It should be a brief description of the command
explaining its functionality. If more information is available (via
`command -h` for example) then this should be indicated in the description.

Example:

```ruby
command "hello" do |x, y, z|
  output.puts "hello there #{x}, #{y}, and #{z}!"
end
```

### Options

The `command` method also accepts an options hash after the
description parameter, the supported options are as follows:

* **:keep_retval** (Boolean) — Whether or not to use return value of the block for return of command or just to return nil (the default).
* **:requires_gem** (Array<String>) — Whether the command has any gem dependencies, if it does and dependencies not met then command is disabled and a stub proc giving instructions to install command is provided.
* **:interpolate** (Boolean) — Whether string `#{}` based interpolation is applied to the command arguments before executing the command. Defaults to true.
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

### Regexp commands

As well as strings, commands can also be regular expressions. When the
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




