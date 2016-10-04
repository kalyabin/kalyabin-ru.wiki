**1. Установить nginx**
```console
apt-get install nginx nginx-full
```

**2. Удаление дефолтного сайта**

Удалить дефолтный сайт:
```console
rm /etc/nginx/sites-available/default /etc/nginx/sites-enabled/default
```

**3. Общие настройки сервера**

В файл `/etc/nginx/nginx.conf` добавить строки:
```nginx
proxy_read_timeout 300s;
proxy_send_timeout 300s;
client_max_body_size 100m;
fastcgi_buffers 8 16k;
fastcgi_buffer_size 32k;
```

**4. Создать необходимые папки**

```console
mkdir -p /var/www/logs/nginx
chown -R www-data:www-data /var/www/
```

**5. Создать виртуальный хост**

В файл `/etc/nginx/sites-available/<hostname>` поместить содержимое:

```nginx
server {
    listen 80;

    server_name <hostname> www.<hostname>;

    access_log /var/www/logs/nginx/<hostname>.access.log;
    error_log /var/www/logs/nginx/<hostname>.error.log;

    root /var/www/<hostname>/htdocs;

    include /var/www/<hostname>/nginx.conf;
    
    location ~ \.php$ {
        try_files $uri =404;
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass unix:/var/run/php5-fpm-www-data.sock;
        fastcgi_index index.php;
        include fastcgi_params;
    }

    location ~* \.(gif|jpg|jpeg|png|tif|css|swf|js|flv|xml|mp3|ico|mp4|html|htm|pdf|wav|ogg|mpe?g|avi|wma|zip|gz|bz2?|rar|doc|docx|rtf|xls|xlsx|ppt|pptx|ods|odt|txt|eot|svg|ttf|woff)$ {
        try_files $uri @backend;
        access_log off;
        log_not_found off;
        expires  max;
    }

    location @backend {
        fastcgi_pass unix:/var/run/php5-fpm.sock;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root/index.php;
    }

    location ~ (/\.ht|/\.hg|/\.git|/\.svn) {
        deny all;
    }
}
```

**6. Активировать сайт**

```console
ln -s /etc/nginx/sites-available/<hostname> /etc/nginx/sites-enabled/<hostname>
service nginx restart
```

**7. Ротация логов**

Файл `/etc/logrotate.d/nginx` добавить к существующему пути через пробел путь `/var/www/logs/nginx/*.log`

**Если после всего вышеперечисленного браузер показывает пустую страницу без записей в лог, при этом в качестве бекенда используется php5-fpm** - добавить в `/etc/nginx/fastcgi_params` строки:

```nginx
fastcgi_param PATH_TRANSLATED $document_root$fastcgi_script_name;
```