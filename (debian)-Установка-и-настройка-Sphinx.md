**1. Установить пакет**

```console
apt-get install sphinxsearch
```

**2. Закрыть доступ извне**

В файле `/etc/sphinxsearch/sphinx.conf` закомментировать все `listen`. Прописать только: `listen = 127.0.0.1:9312` (или любой другой нужный адрес).

**3. Конфигурация индекса**

Индекс конфигурируется индивидуально для каждого проекта в отдельности в файле `/etc/sphinxsearch/sphinx.conf`

Есть два понятия: 

* source - откуда брать данные. 
* index - параметры индекирования. 

Index всегда крепится к какому-либо source. Source могут наследоваться.

Идеально сделать так:

* `source`, от которого будут наследованы остальные источники. В нем будут описаны параметры подключения к серверу БД

```nginx
source main_src
{
    type = mysql

    sql_host        = localhost
    sql_user        = root
    sql_pass        = toor
}
```

* source, который будет определять подключение к конкретной базе данных

```nginx
source <database_name> : main_src 
{
	sql_db		= <database_name>
	sql_query_pre 	= SET NAMES utf8
	sql_query_pre	= SET collation_connection = 'utf8_unicode_ci'
        # и остальные SQL-конструкции которые будут выполняться при каждом подключении к серверу БД
}
```

* source, определяющий источник данных (здесь уже применительно к структуре самой БД)

```nginx
source <source_name> : <database_name>
{
        # SQL-запрос, вычленяющий данные из таблички
        # первая колонка всегда должна быть уникальный id (integer), по которому Sphinx будет различать данные индекса
        # Как правило, в табличках есть primary key (integer) - можно использовать его, если такой колонки нет, можно использовать как здесь
	sql_query_pre 	= SET @id := 0
	sql_query 	= \
		SELECT @id := @id + 1 as id, name, properties, price, description \
                        FROM products \
                        WHERE active = 1

        # здесь перечисляются колонки, которые нужно выбирать из индекса
	sql_field_string	= name
        sql_field_string        = properties

        # здесь перечисляются колонки, по которым можно делать фильтр
	sql_attr_string	= name
	sql_attr_string = description
	sql_attr_float	= price
}
```

* index на основе источника

```nginx
index <source_name>
{
        # указать источник
	source = <source_name>
        # указать папку, в которой будет храниться индекс
	path = /var/www/sphinxsearch/data/<source_name>
        # параметры морфологии
	morphology = none #stem_enru, soundex, metaphone
        # параметры для поиска по неточному совпадению
	min_infix_len = 2
}
```

Для более детальной настройки необходимо изучить документацию Sphinx: [http://sphinxsearch.com/docs/current.html](http://sphinxsearch.com/docs/current.html)

**4. Переиндексировать данные**

```console
indexer -c /etc/sphinxsearch/sphinx.conf --rotate <source_name>
```

**5. Настроить регулярную переиндексацию**

В процессе изменения данных в табличках MySQL, нужно их заново переиндексировать. Для этого, команду indexer из п.3 необходимо добавить в крон с той частотой, с которой нужно.

Идеально, использовать real-time индексы, тогда необходимость в регулярной переиндексации отпадет.
