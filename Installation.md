## Deploy it on Docker

This function is maintained by [FAN VINGA](https://github.com/fanvinga).

### Guide

```
docker run -d \
           -e HOST_KEY=Replace_This_with_Your_Partner_API_KEY   \
           -e HOST_MAIL= Replace_This_with_Your_Partner_Email   \
           -e TITLE=Replace_This_With_Title_You_Want            \
           -p Replace_This_with_Your_Port:80                    \
           fanvinga/docker-cfpanel
```

Just replace the environment variable with yours then run!

### Docker Tags

+ stable: The latest releases
+ latest: Default. The master branch of this repo.
+ dev: The develop branch of this repo.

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