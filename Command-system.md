# Command system

<a name="Back_to_top">
### Quick Menu:

* <a href="#Commandset">Command Sets</a>

[Back to Main Menu](https://github.com/pry/pry/wiki)

### Overview

Pry's command system is a unique feature that sets Pry apart from other
REPLs. Commands are not methods, they are special strings that
are parsed and processed before normal Ruby code. It was a design
choice to choose commands over methods; but the reasons were:

* Command vs method conflicts are easier to resolve than method vs
  method conflicts.
* No monkeypatches or top-level methods required.
* Command syntax is nice, mimicking shell syntax.
* Commands can do things that methods cannot do: such as amending
  lines of input in the multi-line buffer.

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
