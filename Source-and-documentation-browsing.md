# Source and documentation browsing

One of Pry's killer features is its ability to display source code and documentation for methods. Pry does this without relying on any external utilities, it simply extracts what it needs at run-time from the source file.

**Viewing a method's source code with show-method**

Simply typing `show-method method_name` will pull the source for the method and display it with syntax highlighting. As a convenience, Pry looks up both instance methods and class methods using this syntax, with priority given to instance methods.

You can however force `show-method` to look up just class methods by passing the `-m` switch, and instance methods using `-M`.

The `ri` method syntax is also supported. This enables you to specify both a context and a method. In `ri` syntax `C#m` specifies the instance method `m` on the class `C`. And `obj.m` selects the method (or class method) `m` on the object `obj`. 

Note that the context and method are resolved dynamically (with respect to the current context) and so constructions such as `MyClass.new.my_method` are valid.






