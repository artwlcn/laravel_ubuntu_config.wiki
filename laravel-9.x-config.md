# install php 8.1.9 & apache2 & mysql

ubuntu 20.04 64

```

sudo apt update && sudo apt -y upgrade

sudo apt install -y lsb-release ca-certificates apt-transport-https software-properties-common

sudo add-apt-repository ppa:ondrej/php

sudo apt install -y php8.1 php8.1-fpm php8.1-mysql php8.1-curl php8.1-mbstring php8.1-xml  php8.1-intl openssl php8.1-gd

sudo apt install apache2

sudo apt install libapache2-mod-php

//imagemagick
sudo apt install imagemagick

sudo apt install php8.1-imagick


//composer

php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"

php -r "if (hash_file('sha384', 'composer-setup.php') === 'dac665fdc30fdd8ec78b38b9800061b4150413ff2e3b6f88543c636f7cd84f6db9189d43a81e5503cda447da73c7e5b6') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"

php composer-setup.php

php -r "unlink('composer-setup.php');"

sudo mv composer.phar /usr/local/bin/composer

可选
sudo apt install php8.1-gd
sudo apt install php8.1-soap
sudo apt install php8.1-gmp    
sudo apt install php8.1-odbc       
sudo apt install php8.1-pspell     
sudo apt install php8.1-bcmath   
sudo apt install php8.1-enchant    
sudo apt install php8.1-imap       
sudo apt install php8.1-ldap       
sudo apt install php8.1-opcache
sudo apt install php8.1-readline   
sudo apt install php8.1-sqlite3    
sudo apt install php8.1-xmlrpc
sudo apt install php8.1-bz2
sudo apt install php8.1-interbase
sudo apt install php8.1-pgsql      
sudo apt install php8.1-recode     
sudo apt install php8.1-sybase     
sudo apt install php8.1-xsl
sudo apt install php8.1-cgi        
sudo apt install php8.1-dba 
sudo apt install php8.1-phpdbg     
sudo apt install php8.1-snmp       
sudo apt install php8.1-tidy       
sudo apt install php8.1-zip


sudo apt install curl git zip unzip php8.1-zip vim

sudo a2enmod rewrite

vim /etc/apache2/apache2.conf
AllowOverride None -> AllowOverride All

```

# clone code

```

//composer create-project laravel/laravel example-app

git clone code xxx

cd xxx

composer install

vim /etc/apache2/sites-enabled/000-default.conf

chmod 777 -R storage

ln -s /var/www/html/xxx/storage/app/public/ /var/www/html/xxx/public/storage

cp .env.example .env

php artisan key:generate
```

# mysql & phpmyadmin

```
# phpmyadmin
sudo apt install mysql-server
sudo apt install phpmyadmin
sudo ln -s /usr/share/phpmyadmin /var/www/html/phpmyadmin


vim /etc/apache2/ports.conf

add port 81

#update mysql root password

#get [client] user and pass
vim /etc/mysql/debian.cnf

mysql -u debian-sys-maint -p

input password

use mysql

ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'PASSWORD';

flush privileges;

quit

//phpmyadmin
<VirtualHost *:81>
        ServerAdmin webmaster@localhost
        DocumentRoot /var/www/html/phpmyadmin
        ErrorLog ${APACHE_LOG_DIR}/error.phpmyadmin.log
        CustomLog ${APACHE_LOG_DIR}/access.phpmyadmin.log combined
</VirtualHost>


service mysql restart

service apache2 restart
```

# update phpMyAdmin

```
cd /usr/share
sudo wget https://files.phpmyadmin.net/phpMyAdmin/5.2.1/phpMyAdmin-5.2.1-all-languages.tar.gz
sudo tar -xvzf phpMyAdmin-5.2.1-all-languages.tar.gz

sudo mv phpmyadmin phpmyadmin_bak

sudo mv phpMyAdmin-5.2.1-all-languages phpmyadmin

cd phpmyadmin

sudo cp config.sample.inc.php config.inc.php

sudo vim config.inc.php


$cfg['blowfish_secret'] = '[32chars]';

sudo mkdir tmp
sudo chmod 777 -R tmp
```

# expires enable

```

vim /etc/apache2/conf-enable/expires.conf

<IfModule expires_module>
    
    #打开缓存
    ExpiresActive on 
    #css文件缓存604800/3600/24=7天
    ExpiresByType text/css A604800

    #js文件缓存7天
    ExpiresByType application/x-javascript A604800
    ExpiresByType application/javascript A604800

    #html文件缓存7天
    ExpiresByType text/html A604800

    #图片文件缓存7天
    ExpiresByType image/jpeg A604800
    ExpiresByType image/gif A604800
    ExpiresByType image/png A604800
    ExpiresByType image/svg+xml A604800
    ExpiresByType image/x-icon A604800
    
</IfModule>

```

# cache enable


```

vim /etc/apache2/conf-enable/cache.conf

<FilesMatch "\.(flv|gif|jpg|jpeg|png|ico|swf|svg)$">
 　　Header set Cache-Control "max-age=604800, public"
</FilesMatch>

<FilesMatch "\.(css|js)$">
　　 Header set Cache-Control "max-age=604800, public"
</FilesMatch>

```

# denyhosts

```

denyhosts config

sudo apt-get install denyhosts

vim /etc/denyhosts.conf

#RESET_ON_SUCCESS=yes
enable RESET_ON_SUCCESS=yes

sudo service denyhosts restart

tail -f /etc/hosts.deny

```

# laravel add class

```

add class in app\Facades
regist class in App\Providers
add alias in config\app.php aliases array

```

# add crontab

```
03 8 * * * root find /var/www/html/xxx/* -type d -mtime +5 -exec rm -rf {} \;

cron任务，每天8:03，删除 /var/www/html/xxx/ 目录下的5天前创建的文件夹
```

# https

```

https://letsencrypt.org/

https://certbot.eff.org/

sudo snap install --classic certbot

#单独生成证书，不安装
certbot certonly -d xxx.xxx.com

sudo certbot --apache

sudo certbot renew --dry-run
```

## 通过txt记录生成证书

这种方式可以在任何机器上操作，通过DNS的TXT记录验证权限

```
#请求生成证书，会停在等待添加txt解析的地方
certbot -d example.com --manual --preferred-challenges dns certonly

#添加txt记录，然后用 dig 命令进行验证
dig -t txt _acme-challenge.DOMAIN

#验证解析生效后，Enter确认即可生成新证书
```

## https示例配置

`vim /etc/apache2/sites-enabled/000-default.conf`

```
<VirtualHost *:80>
        ServerName xxx.xxx.com
        ServerAdmin webmaster@localhost
        DocumentRoot /var/www/html/xxx.xxx.com/public
        ErrorLog ${APACHE_LOG_DIR}/xxx.error.phpmyadmin.log
        CustomLog ${APACHE_LOG_DIR}/xxx.access.phpmyadmin.log combined
RewriteEngine on
RewriteCond %{SERVER_NAME} =xxx.xxx.com
RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent]
</VirtualHost>
```

`vim /etc/apache2/sites-enabled/000-default-le-ssl.conf`

```
<IfModule mod_ssl.c>
<VirtualHost *:443>
        ServerName xxx.xxx.com
        ServerAdmin webmaster@localhost
        DocumentRoot /var/www/html/xxx.xxx.com/public
        ErrorLog ${APACHE_LOG_DIR}/xxx.error.phpmyadmin.log
        CustomLog ${APACHE_LOG_DIR}/xxx.access.phpmyadmin.log combined

Include /etc/letsencrypt/options-ssl-apache.conf
SSLCertificateFile /etc/letsencrypt/live/xxx.xxx.com/fullchain.pem
SSLCertificateKeyFile /etc/letsencrypt/live/xxx.xxx.com/privkey.pem
</VirtualHost>
</IfModule>
```

# http https proxy
`sudo a2enmod proxy_http`

```
<VirtualHost *:80>
        ServerName xxx
        ServerAdmin webmaster@localhost

        ProxyPass        / http://xxx:xxx/
        ProxyPassReverse / http://xxx:xxx/

        ErrorLog ${APACHE_LOG_DIR}/site.error.log
        CustomLog ${APACHE_LOG_DIR}/site.access.log combined
</VirtualHost>
```

```
<IfModule mod_ssl.c>
<VirtualHost *:443>
        ServerName xxx.xxx.team
        ServerAdmin webmaster@localhost
        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
        Include /etc/letsencrypt/options-ssl-apache.conf
        SSLCertificateFile /etc/letsencrypt/live/xxx/fullchain.pem
        SSLCertificateKeyFile /etc/letsencrypt/live/xxx/privkey.pem
        ProxyPass       /       http://xxx:xxx/
        ProxyPassReverse /      http://xxx:xxx/
</VirtualHost>
</IfModule>
```

# www.domain.com 自动转到 domain.com
```
<VirtualHost abc.com:80>
        ServerName abc.com
        ServerAdmin webmaster@localhost
        DocumentRoot /var/www/abc/public
        ErrorLog ${APACHE_LOG_DIR}/site.error.log
        CustomLog ${APACHE_LOG_DIR}/site.access.log combined
RewriteEngine on
RewriteCond %{SERVER_NAME} =abc.com
RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent]
</VirtualHost>

<VirtualHost www.abc.com:80>
        ServerName www.abc.com
        ServerAdmin webmaster@localhost
        DocumentRoot /var/www/abc/public
        ErrorLog ${APACHE_LOG_DIR}/site.error.log
        CustomLog ${APACHE_LOG_DIR}/site.access.log combined
RewriteEngine on
RewriteCond %{SERVER_NAME} =www.abc.com
RewriteRule ^ https://abc.com%{REQUEST_URI} [END,NE,R=permanent]
</VirtualHost>
```