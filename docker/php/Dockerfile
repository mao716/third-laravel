FROM php:8.1-fpm

ARG PUID=1000
ARG PGID=1000

# 必要パッケージ
RUN apt-get update \
	&& apt-get install -y default-mysql-client zlib1g-dev libzip-dev unzip \
	&& docker-php-ext-install pdo_mysql zip

# Composer（公式イメージからバイナリコピーの方が速くて安定）
COPY --from=composer:2 /usr/bin/composer /usr/local/bin/composer

# www-data の UID/GID をホストに合わせる（Win/Mac混在でも権限OK）
RUN groupmod -o -g ${PGID} www-data \
	&& usermod  -o -u ${PUID} -g www-data www-data

# www-data のホームを /home/www-data に移し、Composerの作業場所も移動
RUN mkdir -p /home/www-data && chown -R www-data:www-data /home/www-data
ENV HOME=/home/www-data \
	COMPOSER_HOME=/home/www-data/.composer \
	COMPOSER_CACHE_DIR=/home/www-data/.cache/composer

# タイムゾーンは php.ini で設定
WORKDIR /var/www
USER www-data
