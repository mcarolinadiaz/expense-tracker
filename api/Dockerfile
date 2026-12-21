FROM docker.io/library/composer:2 AS vendor

WORKDIR /app

COPY composer.json composer.lock ./
RUN composer install --no-dev --no-scripts --no-autoloader --prefer-dist --no-interaction --ignore-platform-reqs

COPY . .
RUN composer dump-autoload --optimize --no-dev --no-scripts

FROM docker.io/dunglas/frankenphp:1-php8.4
RUN install-php-extensions bcmath opcache \
    && cp "$PHP_INI_DIR/php.ini-production" "$PHP_INI_DIR/php.ini"

WORKDIR /app

COPY --from=vendor /app /app

RUN php artisan package:discover --ansi \
    && setcap -r /usr/local/bin/frankenphp \
    && chown -R www-data:www-data storage bootstrap/cache /data/caddy /config/caddy

USER www-data

ENV PORT=8080
ENV CADDY_GLOBAL_OPTIONS="admin off"
EXPOSE 8080

CMD ["sh", "-c", "php artisan optimize && export SERVER_NAME=\":${PORT}\" && exec frankenphp run --config /etc/frankenphp/Caddyfile"]

