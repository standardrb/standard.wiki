There are two ways to run Standard Ruby in VS Code:

* Using [Ruby LSP](#using-ruby-lsp)
* Installing our custom [Standard Ruby VS Code extension](https://github.com/testdouble/vscode-standard-ruby)

## Using Ruby LSP

The standard gem [ships with a Ruby LSP addon](https://github.com/standardrb/standard/blob/main/lib/ruby_lsp/standard/addon.rb). To use it with VS Code and if you haven't already, install [the Ruby LSP extension](https://marketplace.visualstudio.com/items?itemName=Shopify.ruby-lsp).

Next, ensure `"standard"` is configured as your preferred formatter and linter in your VS Code settings:

```json
"[ruby]": {
  "editor.defaultFormatter": "Shopify.ruby-lsp"
},
"rubyLsp.formatter": "standard",
"rubyLsp.linters": [
  "standard"
]
```

Additionally, if the `rubyLsp.enabledFeatures` property is set in your settings, ensure that `codeActions`, `diagnostics`, and `formatting` are all set:

```json
"rubyLsp.enabledFeatures": {
  "codeActions": true,
  "diagnostics": true,
  "documentHighlights": true,
  "documentLink": true,
  "documentSymbols": true,
  "foldingRanges": true,
  "formatting": true,
  "hover": true,
  "inlayHint": true,
  "onTypeFormatting": true,
  "selectionRanges": true,
  "semanticHighlighting": true,
  "completion": true
},
```

Once configured, you should see inline diagnostics appear as underlines:

<img width="480" src="https://github.com/standardrb/standard/assets/79303/3a8d1a7b-1f5e-4af3-b20c-fbb6844e6905">

With problem explanations available on mouse hover:

<img width="640" src="https://github.com/standardrb/standard/assets/79303/a4e3eca1-3b50-426c-b211-ff4dbe349ba1">

Additionally, with code action support enabled, you can press Command-period on Mac or Ctrl-period on Windows/Linux to bring up the Quick Fix menu and apply an automatic fix (if available) or disable the rule for that particular line:

<img width="480" src="https://github.com/standardrb/standard/assets/79303/ef65e0b3-195a-4839-aa00-a311f954902d">



