# User Input

<a name="Back_to_top">
### Quick Menu:

* <a href="#Clear_input">Clear the input buffer</a>
* <a href="#Suppress_output">Suppress evaluation output</a>
* <a href="#Show_input_buffer">Show the contents of the input buffer</a>
* <a href="#Amend_line">Amend lines of input</a>
* <a href="#Edit_input_buffer">Editing the contents of the input buffer with an editor</a>
* <a href="#Replay_history">Replay history</a>
* <a href="#Play">Play files and methods as input</a>
* <a href="#Inp_out_cache">The `_in_` and `_out_` cache</a>

[Back to Main Menu](https://github.com/pry/pry/wiki)

### Overview

Unlike some REPLs, where a single mistake can force you to reenter the whole expression, or worse still - get stuck in an endless read loop - Pry has a number of features designed to make entering input a less frustrating experience.

<a name="Clear_input">
### Clear the input buffer

Sometimes the parsing process can go wrong while entering a multi-line expression, and the read loop will never terminate. Entering the `!` character on a line by itself will clear the input buffer and break out of the read loop. Doing this will enable normal input to resume on the next line. The contents of the input buffer will be lost, however.

Example:

```
pry(main)> def hello
pry(main)*   puts "hello"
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

<a name="Edit_input_buffer">
### Editing the contents of the input buffer with an editor

When the `edit` command is invoked (with no arguments) in a non-empty
input buffer your editor will open a temp file with the buffer contents. When you later save and exit the editor, the input
buffer will be replaced with the contents of the temp file.

This is great for when you're entering long input, which can become
unwieldy in a REPL. It is also an alternative to [`amend-line`](https://github.com/pry/pry/wiki/User-Input#wiki-Amend_line) as you can
correct any input errors while in the editor.

Example: We invoke an editor in an input buffer and rearrange the lines and add a new one

```
pry(main)> def lorca
pry(main)*   puts "because dawn will throw fistfuls of ants at me"
pry(main)*   puts "cover me at dawn in a veil"
pry(main)* edit
pry(main)* show-input
1: def lorca
2:   puts "cover me at dawn in a veil"
3:   puts "because dawn will throw fistfuls of ants at me"
4:   puts "and sprinkle my shoes with hard-water so the pincers of the scorpion slide"
pry(main)* 
```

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
pry(main)> cat FAQ.md -l -s 18 -e 25
18: ```ruby
19: begin
20:   require 'awesome_print' 
21:   Pry.config.print = proc { |output, value| output.puts value.ai }
22: rescue LoadError => err
23:   puts "no awesome_print :("
24: end
25: ```
pry(main)> play -f #{_file_} --lines 19..24
no awesome_print :(
=> nil
pry(main)> 
```

Note that in the above we are interpolating the special local `_file_`
into the `play` command: see more on interpolation [here](https://github.com/pry/pry/wiki/Command-system#wiki-Command_interpolation)

We have just scratched the surface of what's possible with
the `play` command - the combination of `play`, `amend-line` and
`show-input` form a trilogy of commands that work together to support
some very powerful possibilities. Other possibilities including:
transplanting methods from one context to another, and re-opening
methods (using `play -m meth --open`) for easy monkey-patching
directly in Pry.

<a href="#Back_to_top">Back to the top</a>

<a name="Inp_out_cache">
### The \_in\_ and \_out\_ cache

Output results are automatically stored in an array-like data structure
accessible from the `_out_` local and there is a similar cache for input
found in the `_in_` local. These lists only contain pure Ruby code and
so _exclude_ Pry commands and their results. Also note that the `_in_`
cache stores full *expressions* not just lines of code.

The last result is accessible through `_out_[-1]` and the second-to-last through `_out_[-2]`
and so on, with the situation being analogous for `_in_`. Note that
the last result is also accessible through the `_` local for
convenience. The size of the `_in_` and `_out_` cache is determined by
`Pry.config.memory_size`, when this limit is reached newer entries
begin to overwrite the older ones.

When using the prompt `Pry::NAV_PROMPT` (initialized by putting
`Pry.config.prompt = Pry::NAV_PROMPT` in your `.pryrc`)  the current
`_in_` and `_out_` index is displayed on the far left; you can use
this number to recover past input and output. Note that examples below
use the `Pry::NAV_PROMPT`

Please note that if we want to  replay an expression from the `_in_`
cache it is best to use the <a href="#Play">play</a>  command. We use
it like this: `play _in_[5]`. Note we do NOT interpolate the
expression into the command.

Example: The `_out_` cache. 

```
[25] (pry) main: 0> 1 + 1
=> 2.
[26] (pry) main: 0> 2 + 3
=> 5
[27] (pry) main: 0> _out_[25] + _out_[26]
=> 7
[28] (pry) main: 0> 
```

Example: The `_in_` cache.

```
[15] (pry) main: 0> def poem
[15] (pry) main: 0*   puts "come back to me brutal, empty room"
[15] (pry) main: 0*   puts "thin byzantine face"
[15] (pry) main: 0* end;
[16] (pry) main: 0> _in_[15]
=> "def poem\n  puts \"come back to me brutal, empty room\"\n  puts \"thin byzantine face\"\nend;\n"
[17] (pry) main: 0> play _in_[15] --lines 2..3
come back to me brutal, empty room
thin byzantine face
=> nil
```

<a href="#Back_to_top">Back to the top</a>




