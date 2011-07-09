# Managing History

<a name="Back_to_top">
### Quick Menu:

* <a href="#History_file">The history file</a>
* <a href="#Load_history">Loading history</a>
* <a href="#Saving_history">Saving history</a>
* <a href="#Hist_overview">The hist command (overview)</a>
* <a href="#Hist_grep">The `grep` option</a>
* <a href="#Hist_tail">The `tail` option</a>
* <a href="#Hist_head">The `head` option</a>
* <a href="#Hist_replay">The `replay` option</a>
* <a href="#Hist_exclude">The `exclude` option</a>
* <a href="#Hist_save">The `save` option</a>
* <a href="#Hist_clear">The `clear` option</a>

[Back to Main Menu](https://github.com/pry/pry/wiki)

### Overview

Pry provides fairly comprehensive control over hisotry

<a name="#History_file">
### The history file

As stated in the <a href="https://github.com/pry/pry/wiki/Customization-and-configuration#Config_history">customization</a> section
the `Pry.config.history.file` option can be used to set the history
file - the file where history is saved to and loaded from.

Note that because both the [.pryrc file](https://github.com/pry/pry/wiki/Pry-rc)
and [plugins](https://github.com/pry/pry/wiki/Plugins) are loaded
before the history file, you can change the history options in either
of these places. You can also change it any point before you start Pry when [invoking it at runtime.](https://github.com/pry/pry/wiki/Runtime-invocation)

The default history file is `~/.pry_history`

Example: Use irb's history file

```ruby
Pry.config.history.file = "~/.irb_history"
```

<a href="#Back_to_top">Back to top</a>

<a name="#Loading_history">
### Loading history

The `Pry.config.history.should_load` option determines whether history
will be loaded from the history file when
a Pry session starts. This option can be modified in any of the places
given in the <a href="#History_file">history file</a> section,
above.

Loading history will pre-populate the `Readline::HISTORY` array with
the content in the history file.

The default value is `true`

Example: Disable history loading

```ruby
Pry.config.history.should_load = false
```

<a href="#Back_to_top">Back to top</a>

<a name="#Saving_history">
### Saving history

The `Pry.config.history.should_save` option determines whether history
will be saved to the history file when
a Pry session ends. This option can be modified in any of the places
given in the <a href="#History_file">history file</a> section,
above.

The default value is `true`

Example: Disable history saving

```ruby
Pry.config.history.should_save = false
```

<a href="#Back_to_top">Back to top</a>

<a name="#Hist_overview">
### The `hist` command (overview)

The `hist` command is the primary interface to your Pry history. The
`hist` command enables you to view, search, and
replay history, among other things.

Note however that the current version of the `hist` command does not
allow options to stack; that is `hist --tail 10 --grep hello` does not
perform as expected. This feature will be added in a future version.

The `hist` command when invoked by itself with no options will simply
display all Pry history. If there is more than a screenfull of history
the output will be sent through a pager.

Example: Display all Pry history

```
pry(main)> hist
0: require 'bacon'
1: $ describe
2: ? describe
3: ls -M Bacon::Context
4: hist
```

<a href="#Back_to_top">Back to top</a>

<a name="#Hist_grep">
### The `grep` option

When the `--grep REGEX` option is passed to `hist` only those lines
which match the regular expression will be displayed.

```
pry(main)> hist --grep desc
1: $ describe
2: ? describe
```

<a href="#Back_to_top">Back to top</a>

<a name="#Hist_tail">
### The `tail` option

When the `--tail N` option is passed to `hist` only the last `N` lines
of history will be displayed. Note that if the `N` parameter is left
out then `hist` will default to displaying the last 10 lines.

Example:

```
pry(main) hist --tail 5
12:     puts "silk banners, drove of pure lilies"
13:     puts "beneath walls a virgin once defended;"
14:   end
14: end
15: hist --tail 5
```

<a href="#Back_to_top">Back to top</a>

<a name="#Hist_head">
### The `head` option

When the `--head N` option is passed to `hist` only the first `N` lines
of history will be displayed. Note that if the `N` parameter is left
out then `hist` will default to displaying the first 10 lines.

Example:

```
pry(main)> hist --head 3
0: require 'bacon'
1: $ describe
2: ? describe
```


