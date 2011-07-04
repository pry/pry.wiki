# Command system

<a name="Back_to_top">
### Quick Menu:

* <a href="#Invoking_commands">Invoking commands</a>
* <a href="#Commandset">Command Sets</a>

[Back to Main Menu](https://github.com/pry/pry/wiki)

### Overview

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
### Invoking commands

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




