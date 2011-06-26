# Source and documentation browsing

**Overview**

One of Pry's killer features is its ability to display source code and documentation for methods. Pry does this without relying on any external utilities, it simply extracts what it needs at run-time from the source file.

**Viewing a method's source code with show-method**

Simply typing `show-method method_name` will pull the source for the method and display it with syntax highlighting. As a convenience, Pry looks up both instance methods and class methods using this syntax, with priority given to instance methods.

You can however force `show-method` to look up just class methods by passing the `-m` switch, and instance methods using `-M`.

The `ri` method syntax is also supported. This enables you to specify both a context and a method. In `ri` syntax `C#m` specifies the instance method `m` on the class `C`. And `obj.m` selects the method (or class method) `m` on the object `obj`. 

Note that the context and method are resolved dynamically (with respect to the current context) and so constructions such as `MyClass.new.my_method` are valid.

The following options are supported:

* Use the `-M` option to select instance methods.
* Use the `-m` option to select class methods.
* Use the `-c` switch to select context.
* Use the `-l` option to include line numbers.
* Use the `-b` option to include line numbers, but start numbering at 1 (useful when used with `play`).

Aliases: `$`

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
pry(main)> show-method Grit::Blob#data -l

From: /Users/john/.rvm/gems/ruby-1.9.2-p180/gems/grit-2.4.1/lib/grit/blob.rb @ line 42:
Number of lines: 3

42: def data
43:   @data ||= @repo.git.cat_file({:p => true}, id)
44: end
pry(main)> 

```

**Viewing a method's documentation**

To retrieve a method's documentation use the `show-doc` command. `show-doc` accepts the same options as the `show-method` command and, like `show-method` extracts what it needs at run-time. 

`show-doc` has a basic understanding of both the `rdoc` and `YARD` documentation formats and will attempt to render the documentation properly and with syntax highlighting. Note that in Ruby 1.9.2+ the method signature is also displayed.

Aliases: `?`

Example: rdoc
```
pry(main)> show-doc Set#add

From: /Users/john/.rvm/rubies/ruby-1.9.2-p180/lib/ruby/1.9.1/set.rb @ line 228:
Number of lines: 2

signature: add(o)

Adds the given object to the set and returns self.  Use merge to
add many elements at once.
pry(main)> 
```

Example: YARD
```
pry(main)> show-doc Pry#r

From: /Users/john/ruby/projects/pry/lib/pry/pry_instance.rb @ line 249:
Number of lines: 10

signature: r(target=?, eval_string=?)

Perform a read.
If no parameter is given, default to top-level (main).
This is a multi-line read; so the read continues until a valid
Ruby expression is received.
Pry commands are also accepted here and operate on the target.
param [Object, Binding] target The receiver of the read.
param [String] eval_string Optionally Prime eval_string with a start value.
return [String] The Ruby expression.
example
  Pry.new.r(Object.new)
pry(main)> 

```

**View basic method information**

The `stat` command displays basic information about a method, including: its arity, its owner, its signature (if possible), and its type (i.e whether it's bound or unbound).

Example:
```
pry(main)> stat Pry#r
Method Information:
--
Name: Pry#r
Owner: Pry
Type: Unbound
Arity: -1
Method Signature: r(target=?, eval_string=?)
pry(main)> 
```

**Access ri documentation**

The standard `ri` shell command can be accessed from within a Pry session using exactly the same syntax it has on the command line.

Example:
```
pry(main)> ri Fixnum#+
Fixnum#+

(from ruby site)
------------------------------------------------------------------------------
  fix + numeric  ->  numeric_result

------------------------------------------------------------------------------

Performs addition: the class of the resulting object depends on the class of
numeric and on the magnitude of the result.


pry(main)> 
```


**View the source code for Pry commands**

In keeping with Pry's mantra ('get to the code') even command source is easily accessible. 

Simply use `show-command command_name`. 

Use the the `-l` option to include line numbers.

Example:
```
pry(main)> show-command gem-list

From: /Users/john/.rvm/gems/ruby-1.9.2-p180/gems/pry-0.9.2/lib/pry/default_commands/gems.rb @ line 27:
Number of lines: 20

command "gem-list", "List/search installed gems. (Optional parameter: a regexp to limit the search)" do |pattern|
  pattern = Regexp.new pattern.to_s, Regexp::IGNORECASE
  gems    = if Gem::Specification.respond_to?(:each)
              Gem::Specification.select{|spec| spec.name =~ pattern }.group_by(&:name)
            else
              Gem.source_index.gems.values.group_by(&:name).select { |gemname, specs| gemname =~ pattern }
            end

  gems.each do |gem, specs|
    specs.sort! do |a,b|
      Gem::Version.new(b.version) <=> Gem::Version.new(a.version)
    end

    versions = specs.each_with_index.map do |spec, index|
      index == 0 ? text.bright_green(spec.version.to_s) : text.green(spec.version.to_s)
    end

    output.puts "#{text.white gem} (#{versions.join ', '})"
  end
end
pry(main)> 
```

**View source and documentation for Ruby Core (C code)**

When the `pry-doc` plugin is installed (`gem install pry-doc`) the C source and documentation for Ruby core methods (MRI) become available. As with pure Ruby methods, the `show-method` and `show-doc` commands are used to access this information.

Example: `show-doc`
```
pry(main)> show-method Object#extend

From: eval.c in Ruby Core (C Method):
Number of lines: 16

static VALUE
rb_obj_extend(int argc, VALUE *argv, VALUE obj)
{
    int i;

    if (argc == 0) {
    rb_raise(rb_eArgError, "wrong number of arguments (at least 1)");
    }
    for (i = 0; i < argc; i++)
    Check_Type(argv[i], T_MODULE);
    while (argc--) {
    rb_funcall(argv[argc], rb_intern("extend_object"), 1, obj);
    rb_funcall(argv[argc], rb_intern("extended"), 1, obj);
    }
    return obj;
}
pry(main)> 
```

Example: `show-doc`
```
pry(main)> show-doc Object#extend

From: eval.c in Ruby Core (C Method):
Number of lines: 19

signature: extend(*)

Adds to _obj_ the instance methods from each module given as a
parameter.

   module Mod
     def hello
       "Hello from Mod.\n"
     end
   end

   class Klass
     def hello
       "Hello from Klass.\n"
     end
   end

   k = Klass.new
   k.hello         #=> "Hello from Klass.\n"
   k.extend(Mod)   #=> #<Klass:0x401b3bc8>
   k.hello         #=> "Hello from Mod.\n"
pry(main)> 
```
