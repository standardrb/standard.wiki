## Vim-LSP

The recommended method for running standardrb within vim is with [vim-lsp](https://github.com/prabirshrestha/vim-lsp). 

![Vim LSP demo](https://user-images.githubusercontent.com/3124/233738392-93b0acad-6543-40b7-84ce-e015838c6a83.gif)

First install vim-lsp:

```
$ git clone git@github.com:prabirshrestha/vim-lsp.git $HOME/.vim/pack/github/opt/vim-lsp
```

Edit your vimrc to first tell Vim to load the vim-lsp plugin:

```vim
# Tell Vim to find vim-lsp
packadd vim-lsp
```

Then, also in your vimrc, teach vim-lsp to execute `standardrb` for Ruby files:

```vim
# Use standard if available
if executable('standardrb')
  au User lsp_setup call lsp#register_server({
        \ 'name': 'standardrb',
        \ 'cmd': ['standardrb', '--lsp'],
        \ 'allowlist': ['ruby'],
        \ })
endif
```

## ALE

To set Standard as your only linter and fixer for Ruby files and thereby preventing conflicts with RuboCop, add these lines to your .vimrc file:

```
let g:ale_linters = {'ruby': ['standardrb']}
let g:ale_fixers = {'ruby': ['standardrb']}
```

For automatically fixing on save, add this to your .vimrc:

```
let g:ale_fix_on_save = 1
```

## vim-ruby

It is quite common for rubyists to use [vim-ruby](https://github.com/vim-ruby/vim-ruby) for ruby-aware syntax highlighting and indentation. However, vim-ruby's default indentation conflicts with standardrb. The following will configure vim-ruby to use the same indentation style as standardrb:

```
let g:ruby_indent_assignment_style = 'variable'
```

see also: [vim-ruby indentation docs](https://github.com/vim-ruby/vim-ruby/blob/master/doc/ft-ruby-indent.txt)