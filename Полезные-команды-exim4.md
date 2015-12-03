Просмотреть статистику отправки

```console
eximstats /var/log/exim4/mainlog*
```

Количество сообщений в очереди:

```console
exim -bpc
```

Тестирование доставки до конкретного адреса:

```console
exim -bt alias@localdomain.com
```

Вывести текущую конфигурацию:

```console
exim -bP
```

Запуск очереди сообщений:

```console
exim -q -v
```

Удалить сообщения из очереди:

```console
exim -Mrm
```

Удалить все сообщения из очереди:

```console
exipick -i | xargs exim -Mrm 
```