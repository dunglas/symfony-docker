# Using Alpine Linux Instead of Debian

By default, Symfony Docker uses Debian-based FrankenPHP Docker images.
This is the recommended solution.

Alternatively, it's possible to use Alpine-based images, which are smaller but
are known to be slower, and have several known issues.

To switch to Alpine-based images, apply the following changes to the `Dockerfile`
(the `SHELL` instruction is repeated in several stages, change all of them):

<!-- markdownlint-disable MD010 -->

```diff
-FROM dunglas/frankenphp:1-php8.6 AS frankenphp_upstream
+FROM dunglas/frankenphp:1-php8.6-alpine AS frankenphp_upstream

-SHELL ["/bin/bash", "-euxo", "pipefail", "-c"]
+SHELL ["/bin/ash", "-eux", "-o", "pipefail", "-c"]

-# hadolint ignore=DL3008
+# hadolint ignore=DL3018
 RUN <<-EOF
-	apt-get update
-	apt-get install -y --no-install-recommends git
+	apk add --no-cache git

 		zip
-	rm -rf /var/lib/apt/lists/*
 EOF

-	useradd -m -s /bin/bash nonroot
+	adduser -D -s /bin/ash nonroot

-FROM debian:13-slim AS frankenphp_prod
+FROM alpine:3 AS frankenphp_prod

-	/usr/lib/ssl \
 	/usr/local/bin/docker-php-entrypoint \

 	/usr/local/lib/php/extensions \
+	/usr/share/icu \
 	/

 RUN <<-EOF
+	adduser -u 82 -D -S -G www-data www-data
 	mkdir -p /data/caddy /config/caddy

-USER 33
+USER 82
```

<!-- markdownlint-enable MD010 -->
