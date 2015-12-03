**1. Установить расширение php-pinba**

```console
apt-get install php5-pinba
```

**2. Конфиги для работы pinba**

В файл `/etc/php5/conf.d/pinba.ini` помещаем содержимое:

```ini
; configuration for php pinba module
extension=pinba.so

pinba.enabled = 1
pinba.server = <адрес_pinba_сервера>:3300
pinba.auto_flush = 1
```

Для фреймворков с единой точкой входа (к ним относятся Yii и Bitrix) читаем статью: 

[https://github.com/intaro/pinboard/wiki/Configure-sending-of-readable-script-names-in-Pinba](https://github.com/intaro/pinboard/wiki/Configure-sending-of-readable-script-names-in-Pinba)

Необходимы минимальные доработки в проекте (пару строк кода в инициализации скрипта) для того, чтобы pinboard правильно агрегировал данные по URL.

Возможно потребутся на Pinba-сервере сделать индивидуальный тюнинг под каждый проект в отдельности, для этого читаем: [https://github.com/intaro/pinboard/wiki/Configuration](https://github.com/intaro/pinboard/wiki/Configuration)