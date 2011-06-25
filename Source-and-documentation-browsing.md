# Source and documentation browsing

One of Pry's killer features is its ability to display source code and documentation for methods. Pry does this without relying on any external utilities, it simply extracts what it needs at run-time from the source file.

**Viewing a method's source code with show-method**

Simply typing `show-method method_name` will pull the source for the method and display it. By default, and without further qualification, Pry will look for the instance method called `method_name` in the current context, and if it fails to find it, it will then look for a class method by that name. 

You can force `show-method` to look up `method_name` as a class method by passing the `-m` switch. Similarly you can force lookup as an instance method by passing the `-M` switch.

The `ri` syntax is also supported for method names.


