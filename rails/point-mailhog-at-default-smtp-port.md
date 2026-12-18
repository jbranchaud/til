# Point Mailhog At Default SMTP Port

When you run the Rails development server, the default configuration for SMTP is
to run on port `25`. That means when `ActionMailer` tries to send an email in
development, it will attempt to deliver it via `localhost:25`.

Typically when I [use Mailhog to capture local emails](/rails/capture-development-emails-with-mailhog.md), I adjust the SMTP
configuration in `config/environments/development.rb` to point to port `1025`.

Instead of having to make configuration changes and restart the Rails server, I
can start Mailhog pointed to port `25` instead of its default of `1025`.

```bash
mailhog -smtp-bind-addr 0.0.0.0:25
```

I can see the details of this setting via `mailhog --help`:

```
-smtp-bind-addr string
  SMTP bind interface and port, e.g. 0.0.0.0:1025 or just :1025 (default "0.0.0.0:1025")
```

[source](https://guides.rubyonrails.org/configuring.html#config-action-mailer-smtp-settings)
