# User Input

Unlike some REPLs, where a single mistake can force you to reenter the whole expression, or worse still - get stuck in an endless read loop - Pry has a number of features designed to make entering input a less frustrating experience.

**Clear the input buffer**

Sometimes the parsing process can go wrong while entering a multi-line expression, and the read loop will never terminate. Entering the `!` character on a line by itself will clear the input buffer and break out of the read loop. Doing this will enable normal input to resume on the next line. The contents of the input buffer will be lost, however.

Example:
```
pry(main)> def hello
pry(main)*   puts "hrllo"
pry(main)* !
Input buffer cleared!
pry(main)> 
```

**Suppress evaluation output**

Put a `;` at the end of a line to suppress the printing of output. This is useful when doing calculations which generate long output you are not interested in seeing. The `_` variable and the `out[]` list do get updated with the contents of the output, even if it is not printed. You can thus still access the generated results this way for further processing.

Example:
```
pry(main)> "test" * 1000000;
pry(main)> 
```

**Show the contents of the input buffer**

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

**Amend lines of input**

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

Example:
```
pry(main)> def goodbye
pry(main)*   puts "good evening"
pry(main)*   puts "au revoir"
pry(main)* amend-line 2..3 !
1: def goodbye
pry(main)* 
```

As a further time saving feature, if the line number is neglected then it is the preceding line that is amended. The `amend-line` command also has the `%` alias.

**Replay history**

A line (or multiple lines) of Readline history can be replayed by using the `hist --replay` command. The `hist` command will be discussed in more detail in another section, but here is a simple example of its use:

Example:
```
pry(main)> hist --tail 5
4870: puts "hello world"
4871: puts "goodbye cruel world"
4872: hist --tail
4873: hist --replay 4870..4871
4874: hist --tail 5
pry(main)> hist --replay 4870..4871
hello world
=> nil
goodbye cruel world
=> nil
pry(main)> 
```
```



