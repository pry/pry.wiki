# The Special Locals

<a name="Back_to_top">
### Quick Menu:

* <a href="#Last_result">Last result (`_`)</a>
* <a href="#Last_exception">Last exception (`_ex_`)</a>
* <a href="#In_and_out">The in and out cache (`_in_` and `_out`)</a>
* <a href="#Last_file">Last file (`_file_`)</a>
* <a href="#Last_dir">Last directory (`_dir_`)</a>
* <a href="#Pry_local">Current Pry instance (`_pry_`</a>

[Back to Main Menu](https://github.com/pry/pry/wiki)

### Overview

Pry injects a number of local variables into a session. Among them is the familiar 'last result' local -  `_` from IRB. The role of a special local is to streamline the UI by making useful information readily available to the programmer.

<a name="Last_result">
### Per-instance customization

`Pry.config` settings apply to all Pry instances, but some can be
overridden for a specific instance. The settings that can be
overridden are:

* `Pry.config.input`
* `Pry.config.output`


<a href="#Back_to_top">Back to top</a>
