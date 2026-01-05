### 已经存在的镜像

* shine09/php-swoole:8.4.12-swoole6.1.6-alphine3.22
* shine09/php-swoole:8.4-swoole6.1-alphine3.22
* registry.us-east-1.aliyuncs.com/shine09/php-swoole:8.4.12-swoole6.1.6-alphine3.22
* registry.us-east-1.aliyuncs.com/shine09/php-swoole:8.4-swoole6.1-alphine3.22

### 构建命令

```shell
DOCKER_BUILDKIT=1 docker buildx build -f Dockerfile \
    --platform linux/amd64,linux/arm64 \
    -t shine09/php-swoole:8.4.12-swoole6.1.6-alphine3.22 \
    -t shine09/php-swoole:8.4-swoole6.1-alphine3.22 \
    -t registry.us-east-1.aliyuncs.com/shine09/php-swoole:8.4.12-swoole6.1.6-alphine3.22 \
    -t registry.us-east-1.aliyuncs.com/shine09/php-swoole:8.4-swoole6.1-alphine3.22 \
    --push \
    .
```
### Dockerfile

```Dockerfile
FROM php:8.4.16-alpine3.22

LABEL php.version="8.4.16" \
      alphine.version="3.22" \
      build.date="2026-01-05"

ARG TIMEZONE
ARG SWOOLE_VERSION=6.1.6
ENV TZ=${TIMEZONE:-"Asia/Shanghai"} \
  LANG="C.UTF-8" \
  IMAGE_BUILD_DATE="2026-01-05"

RUN set -ex \
  && addgroup -S -g 1000 www \
  && adduser -S -D -u 1000 -s /sbin/nologin -G www www

# 必须 apk add icu-data-full 否则 new \NumberFormatter('UK', \NumberFormatter::CURRENCY)->formatCurrency('1234.91', 'CAD') 数据会异常
RUN set -ex \
  && curl -sfL https://getcomposer.org/installer | php -- --install-dir=/usr/bin --filename=composer \
  && chmod +x /usr/bin/composer \
  && apk update \
  && apk add --no-cache libstdc++ \
  && apk add --no-cache --virtual .build-deps $PHPIZE_DEPS curl-dev linux-headers openssl-dev pcre-dev pcre2-dev zlib-dev \
  && apk add --no-cache librdkafka-dev icu-dev libzip-dev \
  && apk add --no-cache tzdata cronie icu-data-full \
  && cp /usr/share/zoneinfo/Asia/Shanghai /etc/localtime \
  && echo Asia/Shanghai > /etc/timezone \
  && apk del tzdata \
  && pecl install --configureoptions 'enable-redis-igbinary="no" enable-redis-lzf="no" enable-redis-zstd="no"' redis \
  && pecl install inotify \
  && pecl install rdkafka \
  && docker-php-ext-enable redis rdkafka inotify \
  && docker-php-ext-install bcmath intl pdo_mysql opcache zip pcntl \
  && docker-php-ext-install sockets \
  && docker-php-source extract \
  && mkdir /usr/src/php/ext/swoole \
  && curl -sfL https://github.com/swoole/swoole-src/archive/v${SWOOLE_VERSION}.tar.gz -o swoole.tar.gz \
  && tar xfz swoole.tar.gz --strip-components=1 -C /usr/src/php/ext/swoole \
  && docker-php-ext-configure swoole \
    --enable-mysqlnd \
    --enable-openssl \
    --enable-sockets --enable-swoole-curl \
    --enable-swoole-stdext \
  && docker-php-ext-install -j$(nproc) swoole \
  && rm -f swoole.tar.gz $HOME/.composer/*-old.phar \
  && apk add --no-cache supervisor \
  && mkdir -p /var/log/supervisor \
  && docker-php-source delete \
  && apk del .build-deps

```
