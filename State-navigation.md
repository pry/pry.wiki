# State navigation

Taking inspiration from the unix command shell, Pry provides `ls` and `cd` commands to make navigation around your program's runtime state both familiar and natural.

**Changing scope with cd**

The `cd` command is used to move into a new object (or scope) inside a Pry session. When inside the new scope it becomes the `self` for the session and all commands and methods will operate on this new self. 

As in unix shells you use `cd ..` to go back to the previous scope and `cd /` to return to the top-level scope for the Pry session (usually `main` but does not have to be).

Example:
```
pry(main)> self
=> main
pry(main)> self
=> main
pry(main)> cd Pry
pry(Pry):1> self
=> Pry
pry(Pry):1> cd ..
=> Pry
pry(main)> 
```

