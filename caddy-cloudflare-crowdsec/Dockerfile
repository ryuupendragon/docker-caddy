FROM docker.io/library/caddy:2.11.9-builder@sha256:debf8261e1329521375b2b780e854f0fd0f34d47d866df1cd31647f21b139257 AS builder

RUN xcaddy build \
    --with github.com/caddy-dns/cloudflare \
    --with github.com/hslatman/caddy-crowdsec-bouncer/http \
    --with github.com/hslatman/caddy-crowdsec-bouncer/layer4 \
    --with github.com/hslatman/caddy-crowdsec-bouncer/appsec

FROM dhi.io/caddy:2.11.9@sha256:c8de33b600c58af4695b8192b72a0edaa2a3728fa949c578471e0b28dd3ce6fe

COPY --from=builder /usr/bin/caddy /usr/bin/caddy
