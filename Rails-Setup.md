<a name="Back_to_top">
[Back to Main Menu](/pry/pry/wiki)

### Use Pry in your Rails 2/3 application instead of IRB

This page will show you how to configure your Rails application to use Pry instead of IRB for your Rails Application. It is also recommended to read [this](http://www.dotnetguy.co.uk/post/2011/08/23/replace-the-rails-console-with-pry) blog post about the subject.

### Quick Menu:

* <a href="#rails_console_commands">Including the Rails console commands to use with Pry</a>
* <a href="#gemfile">Setting up the Gemfile</a>
* <a href="#console_replacement">Replace IRB with Pry when using rails console command</a>


<a name="rails_console_commands">
### Including the Rails console commands to use with Pry

To use commands like "reload!" within the Pry console, as well as other Rails' helpers that you are used to, add the following to your ~/.pryrc file:

```ruby
# Load plugins that I have whitelisted (only the doc plugin -> pry-doc)
Pry.config.should_load_plugins = false
Pry.plugins["doc"].activate!

rails = File.join(Dir.getwd, 'config', 'environment.rb')

if File.exist?(rails) && ENV['SKIP_RAILS'].nil?
  require rails
  
  if Rails.version[0..0] == "2"
    require 'console_app'
    require 'console_with_helpers'
  elsif Rails.version[0..0] == "3"
    require 'rails/console/app'
    require 'rails/console/helpers'
  else
    warn "[WARN] cannot load Rails console commands (Not on Rails 2 or Rails 3?)"
  end
end
```

Take a look at [this](https://github.com/robgleeson/dotfiles/blob/master/.pryrc) .pryrc file for more guidance.

<a name="gemfile">
### Setting up the Gemfile

When using Pry as a substitute for IRB in your Rails application, you'll need to add Pry to your Gemfile. If you want to use Pry's doc gem (the .pryrc example above loads it) you'll need to add that as well, specifically after the pry gem. If you don't want to use the pry-doc gem, then remove the activate line in your ~/.pryrc file and don't include it your Gemfile.

Your Gemfile should look something like this:

```ruby
group :development do 
  gem 'pry'
  gem 'pry-doc'
  gem 'hirb' # if you want to use Hirb with Pry
  gem 'awesome_print' # if you want to use the awesome_print gem with Pry
end
```
To setup Hirb or Awesome Print, see the [[FAQ]].

<a name="console_replacement">
### Replace IRB with Pry when using rails console command

If you want to use Pry instead of IRB when using the rails console command, then add this to your config/environments/development.rb file:

```ruby
MyApplication::Application.configure do
  # Use Pry instead of IRB
  silence_warnings do
    begin
      require 'pry'
      IRB = Pry
    rescue LoadError
    end
  end
end
```

You should now be able to run the rails console command and be using Pry instead of IRB.

<a href="#Back_to_top">Back to the top of the page</a>