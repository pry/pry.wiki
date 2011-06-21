# User Input

Unlike some REPLs, where a single mistake can force you to reenter the whole expression, or worse still - get stuck in an endless read loop - Pry has a number of features designed to make entering input a less frustrating experience.

**Suppress evaluation output**

Put a `;` at the end of a line to suppress the printing of output. This is useful when doing calculations which generate long output you are not interested in seeing. The `_` variable and the `out[]` list do get updated with the contents of the output, even if it is not printed. You can thus still access the generated results this way for further processing.

Example:
```
pry(main)> "test" * 1000000;
pry(main)> 
```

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

**Amend lines of input**

When entering multi-line expressions sometimes a mistake may be made on an earlier line. Using amend-line you can specify which line in the input buffer you wish to replace with a corrected version. The syntax for replacing a line is `amend-line N replacement code` where `N` is the number of the line you wish to replace. The `amend-line` command is usually used in concert with `show-input` which shows a syntax highlighted view of the lines currently in the input buffer along with their line numbers. 

Example:
```
pry(main)> def hello
pry(main)*   puts "hello #{name}"
pry(main)* amend-line 1 def hello(name)
1: def hello(name)
2:   puts "hello #{name}"
```


