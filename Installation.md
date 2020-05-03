## Deploy it on Docker

### Installiation Guide

Just run:

```bash
docker run -d -p 8080:80 ze3kr/cloudflare
```

Moreover, if you want to use a partner account or customize your title, just run (replace the environment variable):

```bash
docker run -d \
           -e HOST_KEY=Replace_This_with_Your_Partner_API_KEY   \
           -e HOST_MAIL=Replace_This_with_Your_Partner_Email    \
           -e TITLE=Replace_This_With_Title_You_Want            \
           -p 8080:80                    \
           ze3kr/cloudflare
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

## Install via Composer

### Requirements

+ PHP 7.0+ installed (with cURL, APCu Cache, JSON, and Gettext.)
+ Web server that can run PHP (Nginx with `php-fpm`, Apache, etc.)

### Installiation Guide

Just run:

```
composer create-project ze3kr/cloudflare-cname-setup --no-dev
```

It will download the project and all dependencies in `./cloudflare-cname-setup` folder.

### Cloned from Github

If you cloned this project from GitHub, then run this to install the dependency:

```bash
cd ./Cloudflare-CNAME-Setup
composer install --no-dev
```

If you do not have the <code>composer</code>, install it first (you may need to run it with <code>sudo</code>):

```bash
curl -sS https://getcomposer.org/installer | php
mv composer.phar /usr/local/bin/composer
```

### Configuration

If you want to use a partner account or customize the title, just copy `config.example.php` to `config.php` and edit it with your information. `config.php` in parent directory is also supported and is preferred.

The Apache configuration is at `./.htaccess` and the Nginx is at `.docker/nginx.conf`. If you choose to use Nginx, you need to change the `root` and `fastcgi_pass` dictionaries.