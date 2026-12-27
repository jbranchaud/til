# Fetch Multiple Values At Once From ENV

One of the QoL convenience features that shipped with [Ruby 4.1 (Merry
Christmas)](https://www.ruby-lang.org/en/news/2026/12/25/ruby-4-1-0-released/)
is the [`ENV.fetch_values` method](https://bugs.ruby-lang.org/issues/21781).
This can be used to fetch one or more values from `ENV` by name returned as an
array of the corresponding values.

```ruby
> ENV.fetch_values('ACME_API_ID', 'ACME_API_SECRET')
=> ["acme_live_8f3k2", "sk_live_9xQ7wLmP2vR4"]
```

Using Ruby's multiple assignment destructuring, those values can be extracted
and assigned in a single line.

```ruby
> api_id, api_secret = ENV.fetch_values('ACME_API_ID', 'ACME_API_SECRET')
=> ["acme_live_8f3k2", "sk_live_9xQ7wLmP2vR4"]
> api_id
=> "acme_live_8f3k2"
```

If any of the keys is invalid (i.e. missing), then the whole statement will fail
raising a `KeyError`.

```ruby
> ENV.fetch_values('ACME_API_ID', 'ACME_API_SECRETT')
(irb):2:in 'fetch_values': key not found: "ACME_API_SECRETT" (KeyError)
```

One way to use this is initializing a data definition with some configuration
values:

```ruby
AcmeConfig = Data.define(:api_id, :api_secret, :webhook_secret)

ACME = AcmeConfig.new(*ENV.fetch_values(
  "ACME_API_ID", "ACME_API_SECRET", "ACME_WEBHOOK_SECRET"
))
```
