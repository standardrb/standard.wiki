# Configuration for VIM

## ALE

The recommended method for running standardrb within vim is with [vim-ale](https://github.com/dense-analysis/ale). 

To set Standard as your only linter and fixer for Ruby files and thereby preventing conflicts with RuboCop, add these lines to your .vimrc file:

```
let g:ale_linters = {'ruby': ['standardrb']}
let g:ale_fixers = {'ruby': ['standardrb']}
```

For automatically fixing on save, add this to your .vimrc:

```
let g:ale_fix_on_save = 1
```

