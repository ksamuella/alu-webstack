# https_ssl

Project on DNS subdomains, SSL termination and HTTPS redirection with HAProxy.

## Files

| File | Description |
| --- | --- |
| `0-world_wide_web` | Bash script that uses `dig` and `awk` to display the record type and destination of the subdomains `www`, `lb-01`, `web-01` and `web-02` of a domain (or of one given subdomain). |
| `1-haproxy_ssl_termination` | HAProxy configuration that terminates SSL on port 443 using a certbot certificate and balances traffic (roundrobin) between `web-01` and `web-02`. |
| `2-redirect_http_to_https` | HAProxy configuration that also redirects HTTP traffic on port 80 to HTTPS with a 301. |

## Usage

    ./0-world_wide_web example.tech          # www, lb-01, web-01, web-02
    ./0-world_wide_web example.tech web-02   # a single subdomain

Output format: `The subdomain [SUB_DOMAIN] is a [RECORD_TYPE] record and points to [DESTINATION]`

## HAProxy

Copy either configuration file to `/etc/haproxy/haproxy.cfg` on `lb-01`, then run `sudo service haproxy restart`.
The certificate and key must be combined into `/etc/haproxy/certs/www.<domain>.pem` first.
