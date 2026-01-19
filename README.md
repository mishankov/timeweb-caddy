# Timeweb module for Caddy

This package contains a DNS provider module for [Caddy](https://github.com/caddyserver/caddy). It can be used to manage DNS records with Timeweb.

## Caddy module name

```
dns.providers.timeweb
```

## Config examples

To use this module for the ACME DNS challenge, [configure the ACME issuer in your Caddy JSON](https://caddyserver.com/docs/json/apps/tls/automation/policies/issuer/acme/) like so:

```json
{
	"module": "acme",
	"challenges": {
		"dns": {
			"provider": {
				"name": "timeweb",
				"api_token": "YOUR_PROVIDER_API_TOKEN"
			}
		}
	}
}
```

or with the Caddyfile:

```
# globally
{
	acme_dns timeweb {
		api_token {$TIMEWEB_API_TOKEN}
	}
}
```

```
# one site
tls {
	dns timeweb {
		api_token {$TIMEWEB_API_TOKEN}
	}
}
```

## Building with xcaddy

```bash
xcaddy build --with github.com/mishankov/timeweb-caddy
```

## Timeweb API Token

To obtain a Timeweb API token:

1. Log in to your Timeweb account at https://timeweb.cloud/my/login
2. Navigate to API settings
3. Generate a new API token with DNS management permissions

## Compatibility

This module uses [libdns/libdns v1.1.0](https://github.com/libdns/libdns) and is compatible with Caddy v2.10.x and later.

## License

MIT License - see LICENSE file for details.
