Prerequisites
------------

1. [Caddy 2](https://caddyserver.com/docs/install) installed and running
2. GitBucket running on some `<PORT>` (the default is 8080). Start it with `--host=127.0.0.1`, so it is reachable only through Caddy.
3. Know the `<DOMAIN>` you want GitBucket to be run on.

Configuration
-------------
Add the following to your Caddyfile:
```
# <DOMAIN>  e.g. git.example.com
# <PORT>    e.g. 8080
<DOMAIN> {
	encode gzip
	log {
		output file /var/log/caddy/gitbucket-access.log
	}
	reverse_proxy 127.0.0.1:<PORT>
}
```

To run GitBucket under a path, e.g. `https://<DOMAIN>/gitbucket`, start it with `--prefix=gitbucket` and use:
```
# <DOMAIN>  e.g. git.example.com  (GitBucket then runs at https://git.example.com/gitbucket)
# <PORT>    e.g. 8080
<DOMAIN> {
	encode gzip
	log {
		output file /var/log/caddy/gitbucket-access.log
	}
	redir /gitbucket /gitbucket/
	reverse_proxy /gitbucket/* 127.0.0.1:<PORT>
}
```

Then set **Base URL** in GitBucket (System settings) to `https://<DOMAIN>` (or `https://<DOMAIN>/gitbucket`).

Caddy forwards HTTP only: Git over SSH connects to GitBucket's SSH port directly.

Pages plugin
------------

To serve the pages of the [pages plugin](https://github.com/gitbucket/gitbucket-pages-plugin) from a second host, see [[Pages plugin on a second host]].

Notes
-----

Besides the simple configuration, the main advantage of Caddy is the [automatic HTTPS](https://caddyserver.com/docs/automatic-https): it gets and renews the certificate for `<DOMAIN>`.

The official packages run Caddy as a systemd service with `/etc/caddy/Caddyfile`; see [Linux service](https://caddyserver.com/docs/running#linux-service).
