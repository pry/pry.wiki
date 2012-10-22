Saying `require 'pry';binding.pry` is too much to type every time you want to drop into Pry from a script.

Here are some solutions.

# Vim mappings

    " Add the pry debug line with \bp (or <Space>bp, if you did: map <Space> <Leader> )
    map <Leader>bp orequire'pry';binding.pry<esc>:w<cr>
    " Alias for one-handed operation:
    map <Leader><Leader>p <Leader>bp
    " …also, Insert Mode as bpry<space>
    iabbr bpry require'pry';binding.pry

    " Nab lines from ~/.pry_history (respects "count" and also reindents)
    nmap <Leader>pry :<c-u>let pc = (v:count1 ? v:count1 : 1)<cr>:read !tail -<c-r>=pc<cr> ~/.pry_history<cr>:.-<c-r>=pc-1<cr>:norm <c-r>=pc<cr>==<cr>
    " ↑ thanks to Houl, ZyX-i, and paradigm of #vim for all dogpiling on this one.

# Shell Script + eval ?

    echo 'echo "require \"pry\"; binding.pry"' > ~/bin/dbg; chmod +x ~/bin/dbg

Then you're supposed to be able to `dbg`, and it works except for a critical detail: when you do that the "binding" is wrong. Any ideas?

# Global method
```rb
def dbg(b_ing = binding)
  require 'pry'
  b_ing.pry
end
```

- `(+)` It spares you the require part
    - `(-)` But not the binding, which is the way you most likely would use it
- `(-)` Has to be defined on a per-project basis, though it:
    - `(+)` Lets you use any editor
    - `(+)` Lets you use any CLI command (like cucumber, rails, etc...)
