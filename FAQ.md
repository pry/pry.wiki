<a name="Back_to_top">
### Quick Menu:

* <a href="#awesome_print">How can I use awesome_print with Pry?</a>
* <a href="#readline">How can I get readline support (ctrl+r etc) for Pry in OSX?</a>
* <a href="#clear_screen">How do I clear the screen in a Pry session?</a>
* <a href="#hirb">How can I use the Hirb gem with Pry?</a>
* <a href="#pow">How can I use the Pry with [pow](http://pow.cx/)?</a>
* <a href="https://github.com/pry/pry/wiki/Setting-up-Rails-to-use-Pry">Using Pry with Rails</a>

[Back to Main Menu](/pry/pry/wiki)

<a name="awesome_print">
### How can I use awesome_print with Pry?
If you miss awesome_print's way of formatting output, here's how you can use it in place of the formatting which comes with pry.

Append this code to .pryrc

```ruby
begin
  require 'awesome_print' 
  Pry.config.print = proc { |output, value| output.puts value.ai }
rescue LoadError => err
  puts "no awesome_print :("
end
```

If you would like to use Pry's pager with awesome_print a slight modification to the above is needed:

```ruby
begin
  require 'awesome_print' 
  Pry.config.print = proc { |output, value| Pry::Helpers::BaseHelpers.stagger_output("=> #{value.ai}", output) }
rescue LoadError => err
  puts "no awesome_print :("
end
```

<a name="readline">
### How can I get readline support (ctrl+r etc) for Pry in OSX?
Technically for OSX you don't need readline, and we'll focus on using libedit which OSX comes with instead.

Edit the file `.editrc` in your home directory. Add this line:
```
bind "^R" em-inc-search-prev
```

You can now use ctrl+r to do a reverse history search.

Ref: http://hints.macworld.com/article.php?story=20080313113705760

<a name="clear_screen">
### How do I clear the screen in a Pry session?

You can use Pry's [shell integration features](https://github.com/pry/pry/wiki/Shell-Integration) to accomplish this:

In *nix systems:

```
pry(main)> .clear
```

In Windows systems:

```
pry(main)> .cls
```

<a name="hirb">
### How can I use the Hirb gem with Pry?

To use [Hirb](https://github.com/cldwalker/hirb) with Pry add the following code to your `.pryrc` file:

```ruby
begin
  require 'hirb'
rescue LoadError
  # Missing goodies, bummer
end

if defined? Hirb
  # Slightly dirty hack to fully support in-session Hirb.disable/enable toggling
  Hirb::View.instance_eval do
    def enable_output_method
      @output_method = true
      @old_print = Pry.config.print
      Pry.config.print = proc do |output, value|
        Hirb::View.view_or_page_output(value) || @old_print.call(output, value)
      end
    end

    def disable_output_method
      Pry.config.print = @old_print
      @output_method = nil
    end
  end

  Hirb.enable
end
```

If you'd rather not have a monkey patch to maintain, the following will work as well, without the ability to disable Hirb during a session:

```ruby
require 'hirb'

Hirb.enable

old_print = Pry.config.print
Pry.config.print = proc do |output, value|
  Hirb::View.view_or_page_output(value) || old_print.call(output, value)
end
```
<a name="pow">
### How can I use the Pry with [pow](http://pow.cx/)?

Pry now supports remote sessions with the [pry-remote](https://github.com/mon-ouie/pry-remote) gem. 

After installing `pry-remote` and requiring it in your code simply use `binding.remote_pry` (instead of the usual `binding.pry`) and connect to the session from another terminal using `pry-remote`. See the [pry-remote](https://github.com/mon-ouie/pry-remote) project page for more information.

<a href="#Back_to_top">Back to top</a>
