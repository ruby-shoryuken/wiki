By default a Shoryuken worker does not reload your code between messages: a change to a worker or a model is not picked up until you restart the process. Active Job is different. When Rails reloading is on, Active Job wraps each job in Rails' reloader on its own, so Active Job jobs pick up changes without any Shoryuken setting.

To reload between messages, set `Shoryuken.enable_reloading` to `true`. Its default is `false`. Set it in an initializer:

```ruby
# config/initializers/shoryuken.rb
Shoryuken.enable_reloading = true
```

When `enable_reloading` is `true`, Shoryuken runs each message inside `Shoryuken.reloader`, a Proc that wraps the work. Its default only calls the block, so on its own it reloads nothing. When you start Shoryuken with `-R` (load Rails), Shoryuken sets `reloader` to Rails' own reloader, so you do not need to set `reloader` yourself. This assumes you have [Rails reloading](https://guides.rubyonrails.org/autoloading_and_reloading_constants.html#reloading) enabled (on by default in dev).

This reloads the code in Rails' autoload paths (models and other classes); files outside those paths are not reloaded, no matter how they are loaded. A worker Rails autoloads reloads when a message names it in the `shoryuken_class` attribute, which `perform_async` sets. A batch is the exception: the registry ignores that attribute for a batch, so a batch runs the worker registered for its queue, as does a message that does not carry the attribute (from another producer). That worker stays the one from boot until something loads it again (see [[How the default registry picks the worker|Worker registry#how-the-default-registry-picks-the-worker]]). To reload such a worker, reference it from a `Rails.application.reloader.to_prepare` hook (for example `Rails.application.reloader.to_prepare { MyWorker }`); each reload then re-registers it.
