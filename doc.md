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
Теперь необходимо установить sql модуль, отвечающий за подключение к PostgreSQL:
`yum install freeradius-postgresql`

Экспортируем в базу данных `__DBNAME__` схему, содержащуюся в установленном sql модуле:
```
cd /etc/raddb/mods-config/sql/main/postgresql
psql -U __PGUSRNAME__ __DBNAME__ < schema.sql
```

Настроим конфигурационный файл sql модуля:
```
sql {
	# The sub-module to use to execute queries. This should match
	# the database you're attempting to connect to.
	#
	#    * rlm_sql_mysql
	#    * rlm_sql_mssql
	#    * rlm_sql_oracle
	#    * rlm_sql_postgresql
	#    * rlm_sql_sqlite
	#    * rlm_sql_null (log queries to disk)
	#
	driver = "rlm_sql_postgresql"

	# The dialect of SQL you want to use, this should usually match
	# the driver you selected above.
	#
	# If you're using rlm_sql_null, then it should be the type of
	# database the logged queries are going to be executed against.
	dialect = "postgresql"

	# Connection info:
	#
	server = "localhost"
	port = 5432
	login = "radius"
	password = "radiuspostgresql"

	# Database table configuration for everything except Oracle
	radius_db = "radius"

	# If you want both stop and start records logged to the
	# same SQL table, leave this as is.  If you want them in
	# different tables, put the start table in acct_table1
	# and stop table in acct_table2
	acct_table1 = "radacct"
	acct_table2 = "radacct"

	# Allow for storing data after authentication
	postauth_table = "radpostauth"

	# Tables containing 'check' items
	authcheck_table = "radcheck"
	groupcheck_table = "radgroupcheck"

	# Tables containing 'reply' items
	authreply_table = "radreply"
	groupreply_table = "radgroupreply"

	# Table to keep group info
	usergroup_table = "radusergroup"

	# If set to 'yes' (default) we read the group tables unless Fall-Through = no in the reply table.
	# If set to 'no' we do not read the group tables unless Fall-Through = yes in the reply table.
#	read_groups = yes

	# If set to 'yes' (default) we read profiles unless Fall-Through = no in the groupreply table.
	# If set to 'no' we do not read profiles unless Fall-Through = yes in the groupreply table.
#	read_profiles = yes

	# Remove stale session if checkrad does not see a double login
	delete_stale_sessions = yes

	# Write SQL queries to a logfile. This is potentially useful for tracing
	# issues with authorization queries.
#	logfile = ${logdir}/sqllog.sql

	#  As of version 3.0, the "pool" section has replaced the
	#  following configuration items:
	#
	#  num_sql_socks
	#  connect_failure_retry_delay
	#  lifetime
	#  max_queries

	#
	#  The connection pool is new for 3.0, and will be used in many
	#  modules, for all kinds of connection-related activity.
	#
	# When the server is not threaded, the connection pool
	# limits are ignored, and only one connection is used.
	#
	# If you want to have multiple SQL modules re-use the same
	# connection pool, use "pool = name" instead of a "pool"
	# section.  e.g.
	#
	#	sql1 {
	#	    ...
	#	    pool {
	#	    	 ...
	#	    }
	#	}
	#
	#	# sql2 will use the connection pool from sql1
	#	sql2 {
	#	     ...
	#	     pool = sql1
	#	}
	#
	pool {
		# Number of connections to start
		start = 5

		# Minimum number of connections to keep open
		min = 4

		# Maximum number of connections
		#
		# If these connections are all in use and a new one
		# is requested, the request will NOT get a connection.
		#
		# Setting 'max' to LESS than the number of threads means
		# that some threads may starve, and you will see errors
		# like "No connections available and at max connection limit"
		#
		# Setting 'max' to MORE than the number of threads means
		# that there are more connections than necessary.
		#
		max = ${thread[pool].max_servers}

		# Spare connections to be left idle
		#
		# NOTE: Idle connections WILL be closed if "idle_timeout"
		# is set.
		spare = 3

		# Number of uses before the connection is closed
		#
		# 0 means "infinite"
		uses = 0

		# The lifetime (in seconds) of the connection
		lifetime = 0

		# idle timeout (in seconds).  A connection which is
		# unused for this length of time will be closed.
		idle_timeout = 60

		# NOTE: All configuration settings are enforced.  If a
		# connection is closed because of "idle_timeout",
		# "uses", or "lifetime", then the total number of
		# connections MAY fall below "min".  When that
		# happens, it will open a new connection.  It will
		# also log a WARNING message.
		#
		# The solution is to either lower the "min" connections,
		# or increase lifetime/idle_timeout.
	}

	# Set to 'yes' to read radius clients from the database ('nas' table)
	# Clients will ONLY be read on server startup.
#	read_clients = yes

	# Table to keep radius client info
	client_table = "nas"

	# Read database-specific queries
	$INCLUDE ${modconfdir}/${.:name}/main/${dialect}/queries.conf
}
```