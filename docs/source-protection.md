# Shipping Without the Source Code

The production image contains the source code of your application.
When you give the image to customers who run it on their own infrastructure,
they can read the code, change it, and remove any license check.

[CaraPHPace](https://caraphpace.dev), a commercial PHP encoder made by Kévin Dunglas
(the creator of FrankenPHP and Symfony Docker, and a Symfony Core Team member),
encrypts the application while the image is built.
The production image then contains only encrypted files,
which run with the CaraPHPace loader and the license key you issue to each customer.

## Setting Up the Project

1. Start a trial and create an access token, as explained in [the installation guide](https://caraphpace.dev/docs/install).
2. Run `caraphpace init` in the project directory.
   It creates `caraphpace.json`, which identifies your application,
   and `caraphpace.secret.json`, which signs license keys.
   On the Solo and Team plans, register the `app_id` of `caraphpace.json` in your account.

   The trial is for testing: encoded files and license keys stop working after 7 days at most.
   Before shipping, start your paid plan from your account, build the image again, and issue new license keys.

3. Keep `caraphpace.secret.json` out of the image and out of Git:

   ```console
   echo caraphpace.secret.json >> .dockerignore
   echo caraphpace.secret.json >> .gitignore
   ```

## Encoding the Application in the Production Image

Apply the following changes to the `Dockerfile`, after the step running `composer dump-env prod`:

<!-- markdownlint-disable MD010 -->

```diff
 	chmod -R g=u var
 	sync
 EOF

+# Encrypt the application with CaraPHPace
+ARG TARGETARCH
+RUN --mount=type=secret,id=caraphpace_token,env=CARAPHPACE_TOKEN <<-EOF
+	# Keeps the token and the license key out of the build logs
+	set +x
+	mkdir /tmp/caraphpace
+	curl -fsSL -H "Authorization: Bearer $CARAPHPACE_TOKEN" \
+		"https://caraphpace.dev/api/loader?php=$PHP_VERSION&arch=$TARGETARCH&zts=1&libc=glibc" \
+		| tar -xz -C /tmp/caraphpace
+	mv /tmp/caraphpace/*/caraphpace.so "$(php-config --extension-dir)/"
+	docker-php-ext-enable caraphpace
+	curl -fsSL -H "Authorization: Bearer $CARAPHPACE_TOKEN" -o /tmp/caraphpace/encoder \
+		"https://caraphpace.dev/api/releases/latest/caraphpace-encoder-linux-$TARGETARCH"
+	chmod +x /tmp/caraphpace/encoder
+	cd /
+	mv /app /src
+	CARAPHPACE_LICENSE="$(curl -fsSL -H "Authorization: Bearer $CARAPHPACE_TOKEN" https://caraphpace.dev/api/license)" \
+		/tmp/caraphpace/encoder encode /src /app --exclude=var/log \
+		--compiled=config --compiled=templates --compiled=translations --compiled='.env*' \
+		--exclude=config/routes.yaml --exclude='config/routes/*.yaml'
+	rm -rf /src /tmp/caraphpace
+	chmod -R g=u /app/var
+EOF
+
 # Collect shared libraries needed by FrankenPHP and PHP extensions
```

<!-- markdownlint-enable MD010 -->

The encoder compiles the application with the PHP of the image,
and the loader only runs on the PHP version it was built for:
build the image again when you upgrade FrankenPHP or PHP.
See [the Symfony guide of CaraPHPace](https://caraphpace.dev/docs/symfony)
for what the `--compiled` and `--exclude` options do.

OPcache can't preload encrypted files, and every request fails when preloading fails:
remove the preloading settings from `frankenphp/conf.d/20-app.prod.ini`:

```diff
-; https://symfony.com/doc/current/performance.html#use-the-opcache-class-preloading
-opcache.preload_user = www-data
-opcache.preload = /app/config/preload.php
```

## Building and Running the Image

Pass the access token as a build secret, and the license key of the customer at runtime,
in `compose.prod.yaml`:

```diff
 services:
   php:
     image: ${IMAGES_PREFIX:-}app-php-prod
     build:
       context: .
       target: frankenphp_prod
+      secrets:
+        - caraphpace_token
     environment:
       APP_SECRET: ${APP_SECRET}
       MERCURE_PUBLISHER_JWT_KEY: ${CADDY_MERCURE_JWT_SECRET}
       MERCURE_SUBSCRIBER_JWT_KEY: ${CADDY_MERCURE_JWT_SECRET}
+      CARAPHPACE_LICENSE: ${CARAPHPACE_LICENSE}
+
+secrets:
+  caraphpace_token:
+    environment: CARAPHPACE_TOKEN
```

Build the image with the token in the environment:

```console
CARAPHPACE_TOKEN=cpt_... docker compose -f compose.yaml -f compose.prod.yaml build --pull --no-cache
```

Issue a license key for each customer:

```console
caraphpace license:issue --sub=acme --expires="+1 year"
```

The customer sets it in the `CARAPHPACE_LICENSE` environment variable when starting the containers.
Read [the licensing guide](https://caraphpace.dev/docs/licensing)
to add claims to the key, such as the number of seats,
and read them from the application.
