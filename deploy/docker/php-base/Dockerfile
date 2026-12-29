# syntax=docker/dockerfile:1.7

ARG PHP_UPSTREAM_IMAGE=php:8.3.38-fpm-alpine3.24@sha256:65835313b99a034597806dd4c608e95febde69e1e0b354d8669c0ad149c1a4ee

FROM ${PHP_UPSTREAM_IMAGE}

COPY deploy/docker/php-base/security.ini /usr/local/etc/php/conf.d/zz-quickquiz-security.ini

LABEL org.opencontainers.image.title="QuickQuiz PHP base" \
      org.opencontainers.image.description="PHP-FPM runtime with the extensions shared by QuickQuiz Manager images" \
      org.opencontainers.image.source="https://github.com/robmoraes/quick-quiz"

RUN apk upgrade --no-cache \
    && apk add --no-cache \
        'busybox>=1.37.0-r35' \
        'libpq>=18.7-r0' \
        'libssl3>=3.5.10-r0' \
        'libxml2>=2.13.9-r5' \
        'sqlite-libs>=3.54.1-r1' \
    && apk add --no-cache --virtual .build-deps $PHPIZE_DEPS libpq-dev \
    && docker-php-ext-install pdo_pgsql \
    && apk del .build-deps
