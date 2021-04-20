1. Install the [Ruby extension](https://github.com/rubyide/vscode-ruby). If you have
   the [Rubocop extension](https://marketplace.visualstudio.com/items?itemName=misogi.ruby-rubocop)
   installed, it is recommended that you uninstall or disable the extension, particularly
   if using the [Error Lens](https://marketplace.visualstudio.com/items?itemName=usernamehw.errorlens)
   extension to avoid conflicts with Standard's internal Rubocop settings.

2. Enable the Ruby language server in your settings:

   ![ruby language server](https://user-images.githubusercontent.com/2159914/64479824-61925380-d171-11e9-80b5-94e1f35392ab.PNG)

3. The Ruby:Lint option will direct you to the `settings.json` file:

   ![ruby linting](https://user-images.githubusercontent.com/2159914/64479827-67883480-d171-11e9-80c6-1c876bef469f.png)

   Enable standard linting by adding the following:

   ```json
   "ruby.lint": {
     "standard": true
   }
   ```

4. Reload your window to enable the language server and linting. You can confirm that linting is happening by selecting the "Ruby Language Server" in the Output tab.

You can view the [ruby extension docs](https://github.com/rubyide/vscode-ruby/blob/master/docs/linting.md#standard) for more configuration options, like defaulting to the bundler-installed version of standard:

```json
"ruby.lint": {
  "standard": {
    "useBundler": true,
  }
}
```
