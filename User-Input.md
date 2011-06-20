# User Input

Unlike some REPLs, where a single mistake can force you to reenter the whole expression, or worse still - get stuck in an endless read loop - Pry has a number of features designed to make entering input a less frustrating experience.

**Suppress evaluation output**

Put a `;` at the end of a line to suppress the printing of output. This is useful when doing calculations which generate long output you are not interested in seeing. The `_` variable and the `out[]` list do get updated with the contents of the output, even if it is not printed. You can thus still access the generated results this way for further processing.

**Clear the input buffer**

Sometimes the parsing process can go wrong while entering a multi-line expression and the read loop will not terminate. Entering the `!` character on a line by itself will clear the input buffer and break out of the read loop. Doing this will enable normal input to resume on the next line. The contents of the input buffer will be lost, however.


