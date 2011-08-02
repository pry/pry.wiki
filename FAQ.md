<a name="Back_to_top">
### Quick Menu:

* <a href="#awesome_print">How can I use awesome_print with Pry?</a>
* <a href="#readline">How can I get readline support (ctrl+r etc) for Pry in OSX?</a>
* <a href="#rails">Why does pry-doc break in my Rails environment?</a>
* <a href="#clear_screen">How do I clear the screen in a Pry session?</a>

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

<a name="readline">
### How can I get readline support (ctrl+r etc) for Pry in OSX?
Technically for OSX you don't need readline, and we'll focus on using libedit which OSX comes with instead.

Edit the file `.editrc` in your home directory. Add this line:
```
bind "^R" em-inc-search-prev
```

You can now use ctrl+r to do a reverse history search.

Ref: http://hints.macworld.com/article.php?story=20080313113705760

<a name="rails">
### Why does pry-doc break in my Rails environment?
If you try to run `pry -r./config/environment` without adding anything to your Gemfile, Pry won't be able to load plugins like pry-doc. For now, the solution is to either add pry and pry-doc to your Gemfile or to explicitly require any plugins:
```
pry -rpry-doc -r./config/environment
```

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


<a href="#Back_to_top">Back to top</a>