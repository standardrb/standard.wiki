# Configuration for Code Climate

Support for Standard in [Code Climate](https://codeclimate.com) is added by [this plugin](https://github.com/jakeonfire/codeclimate-standard) which is available by default for all users

## Enabling the plugin

On `.codeclimate.yml`:

```yml
plugins:
  standard:
    enabled: true
    channel: beta
```

As for the release channel, `beta` can get updated more frequently, but `stable` is matching it up now, so `channel` is not really required.
