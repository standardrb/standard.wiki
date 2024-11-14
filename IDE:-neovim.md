In addition to standard [[vim|IDE: vim]] support, [Neovim](https://neovim.io)'s built-in support of [language server protocol](https://neovim.io) enables native use of Standard's `--lsp` server mode.

A configuration like the following could be used to set it up (borrows from [@will](https://github.com/will)'s [comment here](https://github.com/testdouble/standard/pull/475#issuecomment-1298904703)):

```lua
vim.opt.signcolumn = "yes" -- otherwise it bounces in and out, not strictly needed though
vim.api.nvim_create_autocmd("FileType", {
  pattern = "ruby",
  group = vim.api.nvim_create_augroup("RubyLSP", { clear = true }), -- also this is not /needed/ but it's good practice 
  callback = function()
    vim.lsp.start {
      name = "standard",
      cmd = { "~/.rbenv/shims/standardrb", "--lsp" },
    }
  end,
})
```

This will provide inline feedback like the following:

![lsp-demo](https://user-images.githubusercontent.com/79303/205457194-1aeef7d3-93d5-48b3-81ac-837d523471af.gif)

# nvim-lspconfig with Ruby LSP

To set standard as the linter and formatter for Ruby files, you can use the init_options key when setting up Ruby LSP:

```lua
local lspconfig = require('lspconfig')
lspconfig.ruby_lsp.setup({
  init_options = {
    formatter = 'standard',
    linters = { 'standard' },
  },
})
