##Использование PostgreSQL как хранилище пользователей HotSpot
FreeRADIUS может подключаться к SQL базе данных для того, чтобы получать информацию о пользователях. Хранить большое число пользователей HotSpot удобнее в SQL базе данных, ведь файл users не предназначен для такой цели, поэтому необходимо настроить FreeRADIUS для работы с SQL базой данных.

Предположим, что PostgreSQL еще не установлен на удаленной машине, где развернут FreeRADIUS сервер. Сначала необходимо будет установить, а затем настроить PostgreSQ с целью сделать его доступным для использования FreeRADIUS.

Установите пакет PostgreSQL выполнением следующей команды:<br />
`yum install postgresql95 postgresql95-server`

Откройте файл pg_hba.conf, расположенный в каталоге /var/lib/pgsql/9.5/data, найдите и отредактируйте следующую строку:<br />
`hostall	all	127.0.0.1/32	 ̶p̶e̶e̶r md5`

Необходимо создать пользователя `__PGUSRNAME__` и базу данных `__DBNAME__` в PostgreSQL:
```
# переключитесь на пользователя PostgreSQL по умолчанию

su - postgres
# создайте пользователя __PGUSRNAME__ без прав суперпользователя

createuser radius --no-superuser --no-createdb --no-createrole -P
# создайте базу данных __DBNAME__, в ней будут хранится данные пользователей HotSpot, данные учета и т.д.

createdb __DBNAME__ --owner=__PGUSRNAME__
exit
```
Теперь необходимо установить sql модуль, отвечающий за подключение к PostgreSQL:<br />
`yum install freeradius-postgresql`

Экспортируйте в базу данных `__DBNAME__` схему, содержащуюся в установленном sql модуле:
```
cd /etc/raddb/mods-config/sql/main/postgresql
psql -U __PGUSRNAME__ __DBNAME__ < schema.sql
```

Настроим конфигурационный файл sql модуля, находящийся в директории /etc/raddb/mods-available:
```
sql {
	# подмодуль для выполнения sql запросов
	driver = "rlm_sql_postgresql"

	# диалект SQL, который планируется использовать
	dialect = "postgresql"

	# информация для подключения к PostgreSQL
	server = "localhost"
	port = 5432
	login = "__PGUSRNAME__"
	password = "__PGUSRPASS__"

	# база данных предназначенная для FreeRADIUS
	radius_db = "__DBNAME__"

	# таблицы, содержащие журнальные записи, сгенерированные после того,
	# как пользователь вошел и вышел на HotSpot
	acct_table1 = "radacct"
	acct_table2 = "radacct"

	# таблица, содержащая данные, полученные после аутентификации
	postauth_table = "radpostauth"

	# таблицы, содержащие данные для проверки AV-пар при аутентификации
	authcheck_table = "radcheck"
	groupcheck_table = "radgroupcheck"

	# таблицы, содержащие данные для ответа после прохождения пользователем
 	# аутентификации
	authreply_table = "radreply"
	groupreply_table = "radgroupreply"

	# таблица, содержащая информацию о принадлежности пользователя к группе
	usergroup_table = "radusergroup"

	# стоит ли удалять просроченные сессии, если checkrad заметил
	# повторную авторизацию
	delete_stale_sessions = yes


	#  настройка пула соединений
	pool {
		# количество соединение при старте
		start = 5

		# минимальное количество соединений, которое следует держать открытыми
		min = 4

		# максимальное количество соединений
		max = ${thread[pool].max_servers}

		# количество запасных соединений, которые могут случайно закрыться
		spare = 3

		# количество использований соединения, перед тем, как оно закроется
		#(0 - бесконечность)
		uses = 0

		# время существования соединения в секундах (0 - бесконечность)
		lifetime = 0

		# время в секундах простаивания соединения свободным, после 
		# которого оно закроется
		idle_timeout = 60
	}

	# стоит ли хранить данные о клиентах FreeRADIUS в базе данных.
	# Рекомендуется использовать только если таких клиентов большое количество.
 	# После того, как атрибуту read_clients присвоено значение yes, следует
 	# удалить всех клиентов из файла clients.conf и добавить их по одному в базу
 	# данных следующим sql запросом:
 	# INSERT INTO  nas VALUES (NULL ,  '__CLIENTIP__',  '__SHORTNAME__',  '__NASTYPE__', NULL,
	# '__RADSCRT__', NULL , NULL ,  '__DESCRIPTION__');
	read_clients = __YES/NO__

	# таблица, содержащая информацию о клиентах FreeRADIUS
	client_table = "nas"

	# чтение специфичных sql запросов для указанного диалекта
	$INCLUDE ${modconfdir}/${.:name}/main/${dialect}/queries.conf
}
```
Убедитесь, что sql модуль подключен:
```
# выведите список всех подключенных модулей
ls /etc/raddb/mods-enabled

# если в выведенном списке не встречается упоминание sql модуля, добавьте
# его вручную, создав символьную ссылку в директории /etc/raddb/mods-enabled
ln -s /etc/raddb/mods-available/sql /etc/raddb/mods-enabled
```

Для завершения настройки и приведения изменений в силу необходимо перезапустить FreeRADIUS сервер<br />
`service radiusd restart`

Модуль sql подключен, теперь следует провести попытку авторизации на HotSpot с использованием данных пользователя, хранимых в базе данных PostgreSQL, с целью убедиться, что все настроено правильно.

Добавьте пользователя HotSpot в базу данных PostgreSQL
```
# запустите терминальную программу psql, исполняющую sql запросы

psql -U __PGUSRNAME__
# добавьте запись о пользователе

=>INSERT INTO radcheck VALUES (NULL, 'dbtest', 'Cleartext-Password', ':=', 'dbtest');
=>\q
```
Авторизуйтесь на HotSpot с использованием данных пользователя, хранимых в базе данных PostgreSQL.