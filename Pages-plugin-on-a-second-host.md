With the [pages plugin](https://github.com/gitbucket/gitbucket-pages-plugin), pages are served from GitBucket's own origin, so JavaScript on a page runs with the session of whoever opens it. Anyone who can push to a repository's pages can do that. To prevent it, serve pages from a second host: the reverse proxy redirects `/<owner>/<repo>/pages` on the GitBucket host to a host that serves nothing but pages.

- For an intranet, use a sibling subdomain like `pages.example.com` next to `git.example.com`. For a public instance where untrusted users push pages, a separate domain like `pages.example.net` isolates more: from a subdomain, a page can set cookies for the parent domain, which GitBucket then receives.
- The pattern matches `pages` followed by `/`, `;` or the end of the path. That covers every URL form the servlet container maps to pages, including path parameters like `/<owner>/<repo>/pages;x/`.
- Pages of private repositories don't work on the second host, because it never gets the GitBucket session.

### Caddy

See [[Reverse proxy with Caddy]] for the basics. Caddy gets the HTTPS certificates for both hosts.

```
# <DOMAIN>        e.g. git.example.com
# <PAGES_DOMAIN>  e.g. pages.example.com (intranet) or pages.example.net
# <PORT>          e.g. 8080
<DOMAIN> {
	encode gzip
	log {
		output file /var/log/caddy/gitbucket-access.log
	}
	@pages path_regexp ^/[^/]+/[^/]+/pages(/|;|$)
	redir @pages https://<PAGES_DOMAIN>{uri}
	reverse_proxy 127.0.0.1:<PORT>
}

<PAGES_DOMAIN> {
	encode gzip
	log {
		output file /var/log/caddy/gitbucket-pages-access.log
	}
	@pages path_regexp ^/[^/]+/[^/]+/pages(/|;|$)
	handle @pages {
		reverse_proxy 127.0.0.1:<PORT>
	}
	respond 403
}
```

### Nginx

See [[Reverse proxy with Nginx]] for the basics and the proxy settings.

```
# <DOMAIN>        e.g. git.example.com
# <PAGES_DOMAIN>  e.g. pages.example.com (intranet) or pages.example.net
# <PORT>          e.g. 8080
server {
    listen 80;
    server_name <DOMAIN>;
    access_log /var/log/nginx/gitbucket-access.log;

    location ~ "^/[^/]+/[^/]+/pages(/|;|$)" {
        return 302 http://<PAGES_DOMAIN>$request_uri;
    }

    location / {
        proxy_pass http://127.0.0.1:<PORT>;
    }
}

server {
    listen 80;
    server_name <PAGES_DOMAIN>;
    access_log /var/log/nginx/gitbucket-pages-access.log;

    location ~ "^/[^/]+/[^/]+/pages(/|;|$)" {
        proxy_pass http://127.0.0.1:<PORT>;
    }

    location / {
        return 403;
    }
}
```
