Over the last month I have dreamed of a more robust plugin system that would try to stream line more code in Pry, especially as @cirwin implements plugins into the help command and now that commands are taking off.  The current plugin state leaves so much that can be changed because it either loads too early or too late.  With the new plugins system it always loads last but before Pry actually launches this makes it so that we can modify hooks, we can add our own configs without needing Pry to do it, or we can modify any part of the core Pry because we are last in line.  Some other features include:

* Plugins no longer need a version or VERSION method/constant. Pry will handle both on behalf of the plugin.
* Plugins can remain under any context but still be known to the system.
* Plugins load regardless of of start type. require 'pry' will load the plugins.
* Plugins gemspecs merge with plugins plugin information.
* Plugins use define_plugin to tell about the plugin this includes the gem-name, description and version.
* Plugins are clearly separate themselves from user plugins allowing further documentation organization.
* Plugin exclusion now accepts an array or a string of comma separated plugins. It's no longer all or none.

In order for plugins to switch from Legacy to new they need not modify very much at all.  If they include singleton they can even stay that we since we rescue for that too.  To modify yourself for the new plugin system you only need to make 4 small changes.  Remove VERSION or version, add define_method with `gem-name, your_description, version` you don't even need a description you can just do `gem-name, version`.

Some will say I'm trying to reinvent the wheel, inevitable, but I'm not trying this at all, I'm trying to make the wheels better so we can go off-roading at a more efficient rate.  Where we repeat several things we can now try to make them more DRY.

    [1] pry(main)> Pry::Plugins.plugins
    => {
      "pry-doc"=> {
        :plugin_homepage => "http://banisterfiend.wordpress.com",
        :plugin_name => "pry-doc",
        :plugin_author => "John Mair (banisterfiend)",
        :plugin_user_plugin => false,
        :plugin_version => "0.4.1",
        :plugin_description => "Provides YARD and extended documentation support for Pry",
        :legacy => true
      },
      "pry-vterm_aliases" => {
        :plugin_homepage=>"https://github.com/envygeeks/pry-vterm_aliases",
        :plugin_name=>"pry-vterm_aliases",
        :plugin_author=>"Jordon Bedwell",
        :plugin_user_plugin=>false,
        :plugin_version=>"0.0.8",
        :plugin_description=>"VTerm Aliases",
        :plugin_constant=>VTerm,
        :plugin_instance=>#<VTerm:0x0000000200c3d0>
      }
    }



    [2] pry(main)> .ll
    total 120
    drwx------  9 jordon jordon  4096 2012-02-23 23:25 ./
    drwx------ 13 jordon jordon  4096 2012-02-23 01:45 ../
    drwx------  2 jordon jordon  4096 2012-02-23 01:45 bin/
    -rw-------  1 jordon jordon 17078 2012-02-23 01:45 CHANGELOG
    -rw-------  1 jordon jordon   586 2012-02-23 01:45 CONTRIBUTORS
    -rw-------  1 jordon jordon    12 2012-02-23 01:45 .document
    drwx------  2 jordon jordon  4096 2012-02-23 01:45 examples/
    -rw-------  1 jordon jordon    25 2012-02-23 01:45 Gemfile
    -rw-------  1 jordon jordon     0 2012-02-23 01:45 .gemtest
    drwx------  8 jordon jordon  4096 2012-02-23 23:28 .git/
    -rw-------  1 jordon jordon   103 2012-02-23 01:45 .gitignore
    drwx------  3 jordon jordon  4096 2012-02-23 22:52 lib/
    -rw-------  1 jordon jordon  1106 2012-02-23 01:45 LICENSE
    drwx------  2 jordon jordon  4096 2012-02-23 01:45 man/
    -rw-------  1 jordon jordon  5304 2012-02-23 01:45 pry.gemspec
    -rw-------  1 jordon jordon  3366 2012-02-23 01:45 Rakefile
    -rw-------  1 jordon jordon 14363 2012-02-23 01:45 README.markdown
    drwx------  3 jordon jordon  4096 2012-02-23 22:52 test/
    -rw-------  1 jordon jordon  5203 2012-02-23 01:45 TODO
    -rw-------  1 jordon jordon   198 2012-02-23 01:45 .travis.yml
    drwx------  2 jordon jordon  4096 2012-02-23 01:45 wiki/
    -rw-------  1 jordon jordon    28 2012-02-23 01:45 .yardopts

    
    [3] pry(main)> show-doc Array#group_by

    From: enum.c in Ruby Core (C Method):
    Number of lines: 7
    Owner: Enumerable
    Visibility: public
    Signature: group_by()

    Returns a hash, which keys are evaluated result from the
    block, and values are arrays of elements in enum
    corresponding to the key.

    If no block is given, an enumerator is returned instead.

       (1..6).group_by {|i| i%3}   #=> {0=>[3, 6], 1=>[1, 4], 2=>[2, 5]}