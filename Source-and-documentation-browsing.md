# Source and documentation browsing

One of Pry's killer features is its ability to display source code and documentation for methods. Pry does this without relying on any external utilities, it simply extracts what it needs at run-time from the source file.

**Viewing a method's source code with show-method**

Simply typing `show-method method_name` will pull the source for the method and display it with syntax highlighting. As a convenience, Pry looks up both instance methods and class methods using this syntax, with priority given to instance methods.

You can however force `show-method` to look up just class methods by passing the `-m` switch, and instance methods using `-M`.

The `ri` method syntax is also supported. This enables you to specify both a context and a method. In `ri` syntax `C#m` specifies the instance method `m` on the class `C`. And `obj.m` selects the method (or class method) `m` on the object `obj`. 

Note that the context and method are resolved dynamically (with respect to the current context) and so constructions such as `MyClass.new.my_method` are valid.

Example:
```
pry(main)> cd Pry
pry(Pry):1> show-method rep

From: /Users/john/ruby/projects/pry/lib/pry/pry_instance.rb @ line 191:
Number of lines: 6

def rep(target=TOPLEVEL_BINDING)
  target = Pry.binding_for(target)
  result = re(target)

  show_result(result) if should_print?
end
pry(Pry):1> 
```

Example: with `ri` syntax
```
pry(main)> show-method Grit::Blob#data

From: /Users/john/.rvm/gems/ruby-1.9.2-p180/gems/grit-2.4.1/lib/grit/blob.rb @ line 42:
Number of lines: 3

def data
  @data ||= @repo.git.cat_file({:p => true}, id)
end
pry(main)> 
```








