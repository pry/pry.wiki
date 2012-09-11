Attention Live-Coding Nerds!
============================

Pry enters arena to compete with SLIME.

[ruby-dev.el](https://github.com/Mon-Ouie/ruby-dev.el)!

    cd ~/.emacs.d
    git clone https://github.com/Mon-Ouie/ruby-dev.el
    cat >> init.el <<EOT
    (add-to-list 'load-path "~/.emacs.d/ruby-dev.el" )
    (autoload 'turn-on-ruby-dev "ruby-dev")
    (add-hook 'ruby-mode-hook 'turn-on-ruby-dev)
    EOT
    gem install pry yard
