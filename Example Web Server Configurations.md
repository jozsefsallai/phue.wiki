Phue can be used on any web server that supports PHP. It does not require running a separate process and proxying it. All you need to do is make sure your virtual host entry is pointing to the public directory of your project.

## Table of Contents
 1. [Example nginx Configuration](#wiki-example-nginx-configuration)
 2. [Example Apache Configuration](#wiki-example-apache-configuration)

## Example nginx Configuration

```
server {
  listen 80; # 443 for https
  root /path/to/phue/public/;
  index index.php index.html;

  server_name your_domain_name;

  location ~ \.php$ {
    include snippets/fastcgi-php.conf;
    fastcgi_pass unix:/var/run/php/php7.2-fpm.sock;
  }
  
  location / {
    try_files $uri $uri/ /index.php?$args;
  }
}
```

## Example Apache Configuration

```
<VirtualHost *:80>
  ServerAdmin admin@example.com
  DocumentRoot /var/www/html/bludit/
  ServerName example.com
  ServerAlias www.example.com

  <Directory /path/to/phue/public/>
    Options FollowSymlinks
    AllowOverride All
    Require all granted
  </Directory>

  ErrorLog ${APACHE_LOG_DIR}/error.log
  CustomLog ${APACHE_LOG_DIR}/access.log combined
    
  <Directory /path/to/phue/public/>
    RewriteEngine on
    RewriteBase /
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteRule ^(.*) index.php [PT,L]
  </Directory>
</VirtualHost>
```
