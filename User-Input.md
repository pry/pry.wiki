# User Input

<a name="Back_to_top">
### Quick Menu:

* <a href="#Clear_input">Clear the input buffer</a>
* <a href="#Suppress_output">Suppress evaluation output</a>
* <a href="#Show_input_buffer">Show the contents of the input buffer</a>
* <a href="#Amend_line">Amend lines of input</a>
* <a href="#Replay_history">Replay history</a>
* <a href="#Play">Play files and methods as input</a>
* <a href="#Inp_out_cache">The `inp` and `out` cache</a>

[Back to Main Menu](https://github.com/pry/pry/wiki)

### Overview

Unlike some REPLs, where a single mistake can force you to reenter the whole expression, or worse still - get stuck in an endless read loop - Pry has a number of features designed to make entering input a less frustrating experience.

<a name="Clear_input">
### Clear the input buffer

Sometimes the parsing process can go wrong while entering a multi-line expression, and the read loop will never terminate. Entering the `!` character on a line by itself will clear the input buffer and break out of the read loop. Doing this will enable normal input to resume on the next line. The contents of the input buffer will be lost, however.

Example:

```
pry(main)> def hello
pry(main)*   puts "hrllo"
pry(main)* !
Input buffer cleared!
pry(main)>
```

<a href="#Back_to_top">Back to the top</a>

<a name="Suppress_output">
### Suppress evaluation output

Put a `;` at the end of a line to suppress the printing of output. This is useful when doing calculations which generate long output you are not interested in seeing. The `_` variable and the `out[]` list do get updated with the contents of the output, even if it is not printed. You can thus still access the generated results this way for further processing.

Example:

```
pry(main)> "test" * 1000000;
pry(main)>
```

<a href="#Back_to_top">Back to the top</a>

<a name="Show_input_buffer">
### Show the contents of the input buffer

When entering long multi-line expressions it can be useful to see the Ruby code you've entered so far. The `show-input` command will display the contents of the input buffer with syntax highlighting and line numbers. This command can be very useful when combined with the `amend-line` and `play` commands.

Example:

```
pry(main)> def poem
pry(main)*   puts "I remember silver hours and sunlight by the rivers"
pry(main)*   puts "And our kisses standing on the spicy plains"
pry(main)* show-input
1: def poem
2:   puts "I remember silver hours and sunlight by the rivers"
3:   puts "And our kisses standing on the spicy plains"
pry(main)*
```

<a href="#Back_to_top">Back to the top</a>

<a name="Amend_line">
### Amend lines of input

When entering multi-line expressions sometimes a mistake may be made on an earlier line. Using amend-line you can specify which line in the input buffer you wish to replace with a corrected version. The syntax for replacing a line is `amend-line N replacement code` where `N` is the number of the line (or range of lines using `A..B` syntax) you wish to replace. The `amend-line` command is usually used in concert with `show-input` command (discussed above).

Example:

```
pry(main)> def hello
pry(main)*   puts "hello #{name}"
pry(main)* amend-line 1 def hello(name)
1: def hello(name)
2:   puts "hello #{name}"
```

Aside from replacing lines, `amend-line` also allows you to delete lines. Simply pass `!` as the replacement code and the line(s) will instead be deleted.

Aliases: `%`

Example:

```
pry(main)> def goodbye
pry(main)*   puts "good evening"
pry(main)*   puts "au revoir"
pry(main)* amend-line 2..3 !
1: def goodbye
pry(main)*
```

As a further time saving feature, if the line number is neglected then
it is the preceding line that is amended.

<a href="#Back_to_top">Back to the top</a>

<a name="Replay_history">
### Replay history

A line (or multiple lines) of Readline history can be replayed by
using the `hist --replay` command. The `hist` command will be
discussed in more detail in the [history section](https://github.com/pry/pry/wiki/History), but here is a simple example of its use:

Example:

```
pry(main)> hist --tail 5
4870: puts "hello world"
4871: puts "goodbye cruel world"
4872: puts "evening sir"
4873: 5 + 4
4874: hist --tail 5
pry(main)> hist --replay 4870..4871
hello world
=> nil
goodbye cruel world
=> nil
pry(main)>
```

<a href="#Back_to_top">Back to the top</a>

<a name="Play">
### Play files and methods as input

The `play` command enables you to replay code from files and methods as if they were entered directly in the Pry REPL. When `play` is passed the `-m` switch a valid method name must be given (in `ri` method syntax), when the `-m` switch is combined with the `--open` switch then the entire method is replayed except for the final line, effectively leaving it 'open' for modification using `amend-line`. Alternatively when the `-f` switch is used a valid file name must be provided. The optional `--lines A..B` option can be supplied which selects the line (or range of lines) to play from the given source.

This command is quite powerful and there are many use-cases. Some include:

Stitching together new methods from bits and pieces of other methods:

```
pry(main)> def get_input
pry(main)*   puts "enter something:"
pry(main)*   var = $stdin.gets
pry(main)* end;
pry(main)> def greeting
pry(main)*   puts "how are you today?"
pry(main)* end;
pry(main)> def stitched_method
pry(main)* play -m greeting --lines 2
pry(main)* play -m get_input --lines 3
pry(main)* show-input
1: def stitched_method
2:   puts "how are you today?"
3:   var = $stdin.gets
pry(main)*   puts "that's great you're feeling #{var.chomp}!"
pry(main)* end;
pry(main)> show-method stitched_method

From: (pry) @ line 25:
Number of lines: 5

def stitched_method
  puts "how are you today?"
  var = $stdin.gets
  puts "that's great you're feeling #{var.chomp}!"
end
```

Extract lines of code out of a file you're browsing:

```
pry(main)> cat Rakefile -l -s 35 -e 37
35:   hide = '_spec\.rb$,spec_helper\.rb$,ruby_lex\.rb$,autoload\.rb$'
36:   if YARD::Parser::SourceParser.parser_type == :ruby
37:     hide += ',legacy\/.+_handler'
pry(main)> play -f Rakefile --lines 35
=> "_spec\.rb$,spec_helper\.rb$,ruby_lex\.rb$,autoload\.rb$"
pry(main)> hide
=> "_spec\.rb$,spec_helper\.rb$,ruby_lex\.rb$,autoload\.rb$"
```

Note that we have just scratched the surface of what's possible with
the `play` command - the combination of `play`, `amend-line` and
`show-input` form a trilogy of commands that work together to support
some very powerful possibilities. Other possibilities including:
transplanting methods from one context to another, and re-opening
methods (using `play -m meth --open`) for easy monkey-patching
directly in Pry.

<a href="#Back_to_top">Back to the top</a>

<a name="Inp_out_cache">
### The inp and out cache

Output results are automatically stored in a list-like data structure
accessible from the `out` local and there is a similar cache for input
found in the `inp` local. These lists only contain pure Ruby code and
so _exclude_ Pry commands and their results. The last result is
accessible through `out[-1]` and the second-to-last through `out[-2]`
and so on, with the situation being analogous for `inp`. Note that the last result is also accessible through the `_` local for convenience. The size of the `inp` and `out` cache is determined by `Pry.config.memory_size`, when this limit is reached newer entries begin to overwrite the older ones.

Example: The `out` cache.

```
pry(main)> 2 + 3
=> 5
pry(main)> 4 + 2
=> 6
pry(main)> out[-1] + out[-2]
=> 11
pry(main)>
```

Example: The `inp` cache.

```
pry(main)> puts "hello";
hello
pry(main)> puts "goodbye";
goodbye
pry(main)> play #{inp[-1] + inp[-2]}
goodbye
hello
pry(main)>
```

<a href="#Back_to_top">Back to the top</a>




