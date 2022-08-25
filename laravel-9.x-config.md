# install php 8.1.9 & apache2 & mysql

ubuntu 20.04 64

```

sudo apt update && sudo apt -y upgrade

sudo apt update

sudo apt install lsb-release ca-certificates apt-transport-https software-properties-common -y

sudo add-apt-repository ppa:ondrej/php

sudo apt update

sudo apt install php8.1

sudo apt-get install -y php8.1-fpm php8.1-mysql php8.1-curl php8.1-json php8.1-mbstring php8.1-xml  php8.1-intl

sudo apt-get install openssl

sudo apt-get install php8.1-gd


sudo apt-get install apache2

//imagemagick
sudo apt-get install imagemagick

sudo apt-get install php7.4-imagick


//composer
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"

php -r "if (hash_file('sha384', 'composer-setup.php') === '906a84df04cea2aa72f40b5f787e49f22d4c2f19492ac310e8cba5b96ac8b64115ac402c8cd292b8a03482574915d1a8') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"

php composer-setup.php

php -r "unlink('composer-setup.php');"

sudo mv composer.phar /usr/local/bin/composer

可选
sudo apt-get install php7.4-gd
sudo apt-get install php7.4-soap
sudo apt-get install php7.4-gmp    
sudo apt-get install php7.4-odbc       
sudo apt-get install php7.4-pspell     
sudo apt-get install php7.4-bcmath   
sudo apt-get install php7.4-enchant    
sudo apt-get install php7.4-imap       
sudo apt-get install php7.4-ldap       
sudo apt-get install php7.4-opcache
sudo apt-get install php7.4-readline   
sudo apt-get install php7.4-sqlite3    
sudo apt-get install php7.4-xmlrpc
sudo apt-get install php7.4-bz2
sudo apt-get install php7.4-interbase
sudo apt-get install php7.4-pgsql      
sudo apt-get install php7.4-recode     
sudo apt-get install php7.4-sybase     
sudo apt-get install php7.4-xsl
sudo apt-get install php7.4-cgi        
sudo apt-get install php7.4-dba 
sudo apt-get install php7.4-phpdbg     
sudo apt-get install php7.4-snmp       
sudo apt-get install php7.4-tidy       
sudo apt-get install php7.4-zip


sudo apt install curl

sudo apt-get install git

sudo apt-get install zip

sudo apt install zip unzip php7.4-zip

sudo a2enmod rewrite

sudo apt install vim

vim /etc/apache2/apache2.conf
AllowOverride None -> AllowOverride All

```

# clone code

```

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
phpmyadmin
sudo apt-get install mysql-server
sudo apt-get install phpmyadmin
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

示例配置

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