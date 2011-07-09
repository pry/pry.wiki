# Managing History

<a name="Back_to_top">
### Quick Menu:

* <a href="#History_file>The history file</a>
* <a href="#Load_history>Loading history</a>
* <a href="#Saving_history">Saving history</a>
* <a href="#Hist_overview">The hist command (overview)</a>
* <a href="#Hist_grep">The `grep` option</a>
* <a href="#Hist_tail">The `tail` option</a>
* <a href="#Hist_head>The `head` option</a>
* <a href="#Hist_replay>The `replay` option</a>
* <a href="#Hist_exclude>The `exclude` option</a>
* <a href="#Hist_save>The `save` option</a>
* <a href="#Hist_clear>The `clear` option</a>

[Back to Main Menu](https://github.com/pry/pry/wiki)

### Overview

Pry provides fairly comprehensive control over hisotry

### The history file

As noted in the <a href="https://github.com/pry/pry/wiki/Customization-and-configuration#Config_history">customization</a> section
the `Pry.config.history.file` option can be used to set the history
file - the file where history is saved to and loaded from. The path to
this file is expanded and so relative paths can be given.

Note that the default history file is `~/.pry_history`

Example:

```ruby
Pry.config.history.file = "~/.irb_history"
```




