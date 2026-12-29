ARG MANAGER_DOCKER_PHP_BASE_IMAGE=robmoraes/quick-quiz-php-base:8.3.38-alpine3.24-r1@sha256:24fdc03f380a775c3904b3f58006384fa05230fb432212a9217100d4f6cd16c3
FROM ${MANAGER_DOCKER_PHP_BASE_IMAGE}

RUN apk add --no-cache bash git unzip

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

WORKDIR /app

EXPOSE 8081

CMD ["php", "-S", "0.0.0.0:8081", "-t", "public", "public/dev-router.php"]
