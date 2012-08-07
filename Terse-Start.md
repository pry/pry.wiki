Saying `require 'pry';binding.pry` is too much to type every time you want to drop into Pry from a script.

Here are some solutions.

# Vim mapping

    " Make \\p add the pry debug line
    map <Leader><Leader>p orequire 'pry';binding.pry<esc>:w<cr>

# Shell Script + eval ?

    echo 'echo "require \"pry\"; binding.pry"' > ~/bin/dbg; chmod +x ~/bin/dbg
…but when you do that the "binding" is wrong. Any ideas?