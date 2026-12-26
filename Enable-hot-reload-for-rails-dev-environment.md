By default a plain Shoryuken worker does not reload your code between messages: a change to a worker or a model is not picked up until you restart the process. Active Job is different. It wraps each job in Rails' reloader on its own, so Active Job jobs pick up changes without any Shoryuken setting.

To reload between messages, set `Shoryuken.enable_reloading` to `true`. Its default is `false`. Set it in an initializer:

```ruby
# config/initializers/shoryuken.rb
Shoryuken.enable_reloading = true
```

When `enable_reloading` is `true`, Shoryuken runs each message inside `Shoryuken.reloader`, a Proc that wraps the work. Its default only calls the block, so on its own it reloads nothing. When you start Shoryuken with `-R` (load Rails), Shoryuken sets `reloader` to Rails' own reloader, so you only need to set `enable_reloading`. This assumes you have [Rails reloading](https://guides.rubyonrails.org/autoloading_and_reloading_constants.html#reloading) enabled (on by default in dev) and start Shoryuken with `-R`.
