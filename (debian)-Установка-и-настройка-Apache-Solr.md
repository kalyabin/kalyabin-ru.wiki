**1. Установить Java**

```console
apt-get install openjdk-7-jre
```

**2. Скачать и установить Solr**

Solr лучше сего скачивать и устанавливать в папку /opt.

На странице [http://www.apache.org/dyn/closer.lua/lucene/solr](http://www.apache.org/dyn/closer.lua/lucene/solr) ищем последнюю версию Solr в архиве tgz:

```console
cd /opt
wget http://apache-mirror.rbc.ru/pub/apache/lucene/solr/5.3.0/solr-5.3.0.tgz
tar xzf solr-5.3.0.tgz solr-5.3.0/bin/install_solr_service.sh --strip-components=2
bash ./install_solr_service.sh solr-5.3.0.tgz -d /var/www/solr -u www-data 
rm solr-5.3.0.tgz
```

**3. Создание ядра**

Все поисковые ядра хранятся в папке, указанной в п. 2 (/var/www/solr/data или /var/solr/data - по умолчанию). Ядра состоят из двух папок:

* conf - конфигурация ядра
* data - поисковый индекс

И файла core.properties (по умолчанию до создания ядра файл отсутствует).

Если в проекте уже есть конфигурация ядра, нужно:

1. создать папку `/var/www/solr/data/<название_ядра>`
1. создать папку `/var/www/solr/data/<название_ядра>/data` 
1. создать конфиг на основе какого-нибудь sample /var/www/solr/data/<название_ядра>/conf
1. зайти в браузере по адресу `http://<server_name>:8983/` нажать на кнопку "Core Admin", далее "Add core", указать название ядра (name) и папку instanceDir (/var/www/solr/data/<название_ядра>). После чего создать ядро.

Если в проекте еще нет конфигурации ядра, то пример конфигурации всегда расположен по адресу `/opt/solr/example/example-DIH/solr/db/conf` - отсюда можно брать как simple-конфиг. Далее производить все остальные действия из списка выше.

**4. Заблокировать доступ по 8983 извне**

```console
iptables -A INPUT -p tcp -s localhost --dport 8983 -j ACCEPT
iptables -A INPUT -p tcp --dport 8983 -j DROP
```

Если доступ к веб-интерфейсу Solr все таки нужен, создать в nginx виртуальный хост со следующим конфигом:

```nginx
server {
    listen 8984;

    server_name <server_name>;

    auth_basic "restricted";
    auth_basic_user_file /etc/nginx/.solr.passwd;

    location / {
        proxy_pass http://127.0.0.1:8983;
        proxy_set_header Host $host:8984;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

Доступ к конфигу запаролить с помощью файла `/etc/nginx/.solr.passwd` .

Веб-интерфейс станет доступен по адресу: `http://<server_name>:8984/` с логином и паролем, указанными в `/etc/nginx/.solr.passwd`