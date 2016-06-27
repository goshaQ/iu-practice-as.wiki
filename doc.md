##Учет сетевого трафика посредством NetFlow
Если говорить о сетевом трафике, данные учета, агрегируемые FeeRADIUS, не достаточно информативны, поэтому в системе они отдельно агрегируются с оборудования MikrtoTik по протоколу NetFlow. Ниже приведен список атрибутов, представляющих собой интерес, значение которых можно получить таким образом: 
* UNIX_SECS - временная отметка, указывающая на момент передачи данных
* DPKTS - количество пакетов, переданных/полученных за промежуток
* DOCTETS - количество байтов, переданных/полученных за промежуток
* SRCADDR - IP-адрес источника 
* DSTADDR - IP-адрес назначения
* SRCPORT - исходящий порт
* DSTPORT - порт назначения
* PROT - протокол передачи данных

NetFlow имеет два основных компонента: 
* Cенсор: MikroTik оборудование. Собирает статистику по проходящему через него трафику. 
* Коллектор: утилита flow-capture. Собирает получаемые от сенсора данные и сохраняет их в файл.

***
**Настройка сенсора:**<br />
Включите опцию Traffic-Flow на оборудовании MikroTik:
```
[admin@MikroTik] /ip traffic-flow
# атрибут cache-entries отвечает за количество потоков, которые могут находиться
# в памяти устройства одновременно

[admin@MikroTik] /ip traffic-flow> set enabled=yes cache-entries=4M
```
Укажите IP-адрес и порт хоста, который будет принимать данные отправляемые Traffic-Flow:
```
[admin@MikroTik] /ip traffic-flow> target
[admin@MikroTik] /ip traffic-flow target> add address=__IPADDR__:9996 version=5
```
На этом все, теперь оборудование MikroTik будет собирать данные о трафике  и отправлять их коллектору.

**Настройка коллектора:**<br />
Скачайте и распакуйте в домашнюю директорию CentOS набор утилит flow-tools:
```
wget storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/flow-tools/flow-tools-0.68.5.1.tar.bz2
tar xfj flow-tools*
```
Перейдите в директорию с распакованными исходниками и выполните установку:
```
 ./configure --with-postgresql=/usr/pgsql-9.5/bin/pg_config
make
make install
```
Создайте директорию, где будут хранится временные файлы с агрегированными данными:<br />
`mkdir /var/flows`<br />
Запустите коллектор flow-capture из набора утилит flow-tools
```
# флаг -w указывает на директорию, куда коллектор будет сохранять полученные данные в виде файла.
# __DSTIP__ и __SRCIP__ указывают на ip-адрес получателя и ip-адрес отправителя соответственно
# (можно указать значение 0, что эквивалентно диапазону 0.0.0.0/32)

/usr/local/flow-tools/bin/flow-capture -w /var/flow/ -N 0 __DSTIP__/__SRCIP__/9996
``` 
Для того, чтобы добавить коллектор flow-capture в автозапуск, необходимо отредактировать файл /etc/rc.local, добавив в конец файла строку, которая запускает коллектор, и сделать его исполняемым следующей командой:<br />
`chmod +x /etc/rc.d/rc.local`

На этом все, теперь коллектор flow-capture будет получать данные о трафике от оборудования MikroTik и сохранять их с периодичностью в 15 минут в новый файл в директории /var/flow.
***
Хранить данные, получаемые по протоколу NetFlow удобнее в базе данных, поскольку так упрощается работа с ними: построение выборок, создание отчетов и так далее. Следуйте инструкциям ниже, чтобы настроить экспорт данных о сетевом трафике, которые коллектор сохранил в файл, в базу данных.

Создайте таблицу `netdata` в `__DBNAME__`, в которой будут хранится данные учета о сетевом трафике:
```
psql -U __PGUSRNAME__
=>CREATE TABLE netdata (	
->	unix_secs BIGINT NOT NULL, 
->	dpkts BIGINT,
->	doctets BIGINT,
->	srcaddr INET NOT NULL,
->	dstaddr INET NOT NULL,
->	srcport INTEGER,
->	dstport INTEGER,
->	prot SMALLINT
->);
=>\q
```

Для экспорта данных, хранимых в файле, в базу данных создайте bash-скрипт exportToPostgreSQL.sh:
```
exportToPostgreSQL.sh
	#!/bin/bash

	#укажите директории, где находятся временные flow-файлы и flow-tools
	flowdir='/var/flow'
	tooldir='/usr/local/flow-tools/bin'

	#укажите данные для подключения к PostgreSQL
	usrname='__PGUSRNAME__'
	pass='__PGUSRPASS__'
	host='127.0.0.1'
	port='5432'
	dbname='__DBNAME__'
	table='netdata'

	#сформируйте параметры для sql запрос
	file=$(ls $flowdir/ | grep 'ft-*' | head -1)
	maskFields='UNIX_SECS,DPKTS,DOCTETS,SRCADDR,DSTADDR,SRCPORT,DSTPORT,PROT'

	#если переменная $file не пуста - экспортируем данные в базу данных и удаляем ненужный файл
	if [ ! -z $file ]
	then
		$tooldir/flow-export -f5 -m$maskFields -u"$usrname:$pass:$host:$port:$dbname:$table" < $flowdir/$file
		rm $flowdir/$file

		echo DONE
	fi
```
Сделайте созданный bash-скрипт исполняемым:
```
chmod +x exportToPostgreSQL.sh
```
Добавьте bash-cкрипт в список задач cron, чтобы он выполнялся с периодичностью в 10 минут, вставив следующую строку в конец файла /etc/crontab:
```
*/10 * * * * root __PATHTOSCRIPT__/exportToPostgreSQL.sh
```
Запустите службу cron и добавьте ее в автозапуск:
```
/sbin/service crond start
chkconfig crond on
```