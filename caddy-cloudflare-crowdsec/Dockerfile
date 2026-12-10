FROM docker.io/library/caddy:2.11.9-builder@sha256:debf8261e1329521375b2b780e854f0fd0f34d47d866df1cd31647f21b139257 AS builder

RUN xcaddy build \
    --with github.com/caddy-dns/cloudflare \
    --with github.com/hslatman/caddy-crowdsec-bouncer/http \
    --with github.com/hslatman/caddy-crowdsec-bouncer/layer4 \
    --with github.com/hslatman/caddy-crowdsec-bouncer/appsec

FROM dhi.io/caddy:2.11.9@sha256:8ac4d0caaf1f95a9d9a2e9ed115aef84cd0bfd4a289b0ebb80bc5f954b7867e5

COPY --from=builder /usr/bin/caddy /usr/bin/caddy
