# Plugins

<a name="Back_to_top">
### Quick Menu:

* <a href="#Plugin_creation">Creating a plugin</a>
* <a href="#Load_suppress">Loading and suppression</a>

[Back to Main Menu](https://github.com/pry/pry/wiki)

### Overview

Pry can be extended by way of plugins. A plugin is just a gem that is
automatically required when a Pry session starts.

<a name="Plugin_creations">
### What is a plugin?

A valid Pry plugin is a gem that has the `pry-` prefix (such as the
[`pry-doc`](https://rubygems.org/gems/pry-doc) gem). There must also
be a `pry-PLUGINNAME.rb` file in the `lib/` folder of the gem.

The functionality provided by a plugin is typically by way of the Pry
[customization](https://github.com/pry/pry/wiki/Customization-and-configuration)
and [command system](https://github.com/pry/pry/wiki/Command-system)
APIs.

In the following example, assume we have created a gem called
`pry-plugin_sample` that has the file `pry-plugin_sample.rb` in the
`lib/` folder.

Example: Contents of `pry-plugin_sample.rb`

```ruby
Pry.prompt = proc { "Sample Plugin Prompt> " }
```

From above, the `pry-plugin_sample` gem is a valid Pry plugin. Once it
is installed it will be required automatically by Pry and the Pry
prompt will be set to `Sample Plugin Prompt>`

<a href="#Back_to_top">Back to top</a>

<a name="Load_suppress">
### Loading and suppression



