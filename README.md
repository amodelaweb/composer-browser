# composer-browser

A sign-in adapter for [Composer](https://github.com/amodelaweb/composer): for services with no
API login, it opens the site's login page in a Chromium on the server. The person signs in
through a view that Composer shows behind its admin sign-in, and the adapter captures the
session by the rules in the plugin's `signin:` section.

Composer never links this code. It reaches any adapter at `COMPOSER_ADAPTER_<NAME>` and speaks
a small HTTP protocol, described in Composer's `docs/adapters.md`. This one answers as `browser`:

```yaml
signin:
  adapter: browser                     # COMPOSER_ADAPTER_BROWSER=http://127.0.0.1:8790
  start: https://example.com/login
  capture:
    EXAMPLE_TOKEN: { header: authorization, host: api.example.com, strip: "Bearer " }
    EXAMPLE_COOKIE: { cookies: https://example.com }
    EXAMPLE_CSRF: { script: "document.querySelector('meta[name=csrf-token]')?.content" }
  done: { fetch: https://example.com/api/me }   # optional: signed in when this answers 200
```

## Run

```sh
podman run --network host ghcr.io/amodelaweb/composer-browser   # listens on 127.0.0.1:8790
```

| Variable | Default | |
|---|---|---|
| `COMPOSER_BROWSER_ADDR` | `127.0.0.1:8790` | listen address; keep it on loopback |
| `COMPOSER_CHROME` | `chromium` | the browser |
| `COMPOSER_CHROME_NO_SANDBOX` | unset | `1` where the container has no user namespaces |
| `DISPLAY` | unset | set (e.g. Xvfb) to run Chromium windowed instead of headless |

Sites with strong bot checks (Cloudflare Turnstile, Akamai) may still refuse a browser on a
server. For those, sign in from your own browser with
[composer-relay](https://github.com/amodelaweb/composer-relay).

## Develop

```sh
cargo test     # needs Chrome or Chromium; COMPOSER_CHROME points at it
```
