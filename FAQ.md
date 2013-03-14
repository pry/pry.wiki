<a name="Back_to_top">
### Quick Menu:

* <a href="#awesome_print">How can I use awesome_print with Pry?</a>
* <a href="#readline_threads">Threads don't work, what's wrong?</a>
* <a href="#readline">How can I get readline support (ctrl+r etc) for Pry in OSX?</a>
* <a href="#clear_screen">How do I clear the screen in a Pry session?</a>
* <a href="#hirb">How can I use the Hirb gem with Pry?</a>
* <a href="#pow">How can I use Pry with pow?</a>
* <a href="https://github.com/pry/pry/wiki/Setting-up-Rails-or-Heroku-to-use-Pry">Using Pry with Rails</a>
* <a href="#source_location">How can I use show-method with Ruby 1.8.7?</a>
* <a href="#delete_key">Why is ~ printed when I type the delete key?</a>
* <a href="#emacsshell">Why is my emacs shell output showing odd characters?</a>
* <a href="#etoomuch">What if the output of a line is going to dump a huge object?</a>
* <a href="#commands_mix">How can I ignore commands on incompleted lines?</a>
* <a href="#clipit">Does Pry have an easy way to copy to clipboard instead of to Gist?</a>
* <a href="#ruby191">Why doesn't Pry work with Ruby 1.9.1?</a>
* <a href="#disable_pry">How do I stop executing a `binding.pry` call in a loop?</a>

[Back to Main Menu](/pry/pry/wiki)

<a name="awesome_print"></a>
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
