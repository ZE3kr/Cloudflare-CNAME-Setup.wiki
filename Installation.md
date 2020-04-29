## Deploy it on Docker

### Guide

Just run:

```bash
docker run -d \
           -e HOST_KEY=Replace_This_with_Your_Partner_API_KEY   \
           -e HOST_MAIL=Replace_This_with_Your_Partner_Email    \
           -e TITLE=Replace_This_With_Title_You_Want            \
           -p 8080:80                    \
           ze3kr/cloudflare
```

Just replace the environment variable with yours then run! Moreover, if you don't want to use a partner account, just run:

```bash
docker run -d -p 8080:80 ze3kr/cloudflare
```

By default, it listens to the port `8080`. If you want to change the listening port, just change the `-p` parameter. Note that you should keep the suffix `:80`. For example, if you want to deploy it on 80 port of your server, you should set it to `-p 80:80`.

### Docker Tags

+ stable: The latest releases
+ latest: Default. The master branch of this repo.

### Docker Installation

If you don't have Docker, please install the Docker first.

```bash
curl -sSL https://get.docker.com/ | sh
```

## Manual Installation

### Requirements

+ PHP 7.0+ installed (with cURL, APCu Cache, JSON, and Gettext.)
+ Web server (Nginx, Apache, etc.)
+ Cloudflare Partner account

### Dependencies

You will need to run the following codes to install the dependencies:

```bash
composer install --no-dev -o
```

If you do not have the <code>composer</code>, install it first (you may need to run it with <code>sudo</code>):

```bash
curl -sS https://getcomposer.org/installer | php
mv composer.phar /usr/local/bin/composer
```

### Configuration

Just copy `config.example.php` to `config.php` and edit it with your information. `config.php` in parent directory is also supported and is preferred.