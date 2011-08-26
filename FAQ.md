<a name="Back_to_top">
### Quick Menu:

* <a href="#awesome_print">How can I use awesome_print with Pry?</a>
* <a href="#readline">How can I get readline support (ctrl+r etc) for Pry in OSX?</a>
* <a href="#clear_screen">How do I clear the screen in a Pry session?</a>
* <a href="#hirb">How can I use the Hirb gem with Pry?</a>
* <a href="#rails_console_commands">How can I access Rails console commands (reload!, etc) using Pry?</a>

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
require 'hirb'

Hirb.enable

old_print = Pry.config.print
Pry.config.print = proc do |output, value|
  Hirb::View.view_or_page_output(value) || old_print.call(output, value)
end
```

<a name="rails_console_commands">

### How can I access Rails console commands (reload!, etc) using Pry?</a>


You can find a sample `.pryrc` loading the Rails 2 or 3 environment(including the console commands such as reload!) [here](https://github.com/robgleeson/dotfiles/blob/master/.pryrc).  
This setup makes the assumption that Pry isn't in your Gemfile, but if you're lucky enough to have it in your Gemfile, you can go with an easier solution and get console commands loaded for you for free using the blog post linked [here](http://www.dotnetguy.co.uk/post/2011/08/23/replace-the-rails-console-with-pry).

* Rails2

```ruby
require 'console_app'
require 'console_with_helpers'
```

* Rails3

```ruby
require 'rails/console/app'
require 'rails/console/helpers'
```

Enjoy Pry on Rails!

<a href="#Back_to_top">Back to top</a>