GitBucket sends requests to URLs that its users enter:

- webhooks (repository and account webhooks)
- new repositories created with "Copy existing git repository" (only if an administrator allows creating repositories by clone)

The settings are in `Administration > System settings > Integrations > Outbound requests`.

## Block sending to private addresses

When checked, GitBucket refuses requests to loopback, private, link-local and shared (CGNAT) addresses, IPv4 and IPv6. A host name is checked by every address it resolves to. A blocked webhook delivery fails; a blocked clone shows an error.

From 4.49.0 blocking is on by default. A value saved before (`webhook.block_private_address` in `gitbucket.conf`) is kept, so an instance that had it off keeps it off.

## IP whitelist

Allowed targets while blocking is on, one per line:

- an IP address, e.g. `192.168.1.20`
- an IPv4 range in CIDR notation, e.g. `10.0.0.0/8`
- a host name, exactly as in the URL, e.g. `jenkins.internal`

Example: a Jenkins server in the local network needs an entry here, or its webhooks fail while blocking is on.

## Webhook timeout (from 4.49.0)

Seconds GitBucket waits to connect to a webhook receiver and for each part of its response. Default: 10. A delivery that runs out of time fails and is logged as one ERROR line (`Timed out after ... s: web hook request to ...`).

## Logging

All outbound request checks log to the logger `gitbucket.core.util.OutboundRequests` (from 4.49.0):

- the settings at startup, and each change in the admin page with the administrator's name (WARN when blocking is off)
- WARN for each blocked request, and for each request to a private address that is allowed because blocking is off, at most once an hour per message

To write them to their own file, see [Tracing and logging](https://github.com/gitbucket/gitbucket/wiki/Tracing-and-logging).

## Setting the values outside the admin page

Like other items of `gitbucket.conf` (see [Basic configurations](https://github.com/gitbucket/gitbucket/wiki/Basic-configurations#overwrite-configuration)):

|`gitbucket.conf`               |System property                          |Environment variable                     |
|-------------------------------|-----------------------------------------|-----------------------------------------|
|`webhook.block_private_address`|`gitbucket.webhook.block_private_address`|`GITBUCKET_WEBHOOK_BLOCK_PRIVATE_ADDRESS`|
|`webhook.whitelist`            |`gitbucket.webhook.whitelist`            |`GITBUCKET_WEBHOOK_WHITELIST`            |
|`webhook.timeout`              |`gitbucket.webhook.timeout`              |`GITBUCKET_WEBHOOK_TIMEOUT`              |

Whitelist entries are separated by newlines here too. A value set this way overrides the admin page; the log says so when an administrator changes it there.
