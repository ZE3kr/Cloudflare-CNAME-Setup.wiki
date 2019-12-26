## Deploy it on Docker

### Guide

```
docker run -d \
           -e HOST_KEY=Replace_This_with_Your_Partner_API_KEY   \
           -e HOST_MAIL=Replace_This_with_Your_Partner_Email    \
           -e TITLE=Replace_This_With_Title_You_Want            \
           -p Replace_This_with_Your_Port:80                    \
           ze3kr/cloudflare
```

Note that for the parameter `-p`, you should keep the suffix `:80`. For example, if you want to deploy it on 8080 port of your server, you should set it to `-p 8080:80`.

Just replace the environment variable with yours then run!

### Docker Tags

+ stable: The latest releases
+ latest: Default. The master branch of this repo.
+ dev: The develop branch of this repo. (Not recommend!)

### Docker Installation

If you don't have Docker, please install the Docker first.

```
curl -sSL https://get.docker.com/ | sh
```

## Manual Installation

### Requirements

+ PHP 7.0+ installed (with cURL, APCu Cache, JSON and Gettext.)
+ Web server (Nginx, Apache, etc.)
+ Cloudflare Partner account

### Configuration

Just copy `config.example.php` to `config.php` and edit it with your information. `config.php` in parent directory is also supported and is preferred.