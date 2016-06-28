##Использование Actieve Directory как хранилище пользователей HotSpot
Конфигурирование FreeRADIUS сервера для использования Active Directory как хранилище пользователей HotSpot состоит из двух шагов:
* конфигурирование Samba сервера и подключение к домену Active Directory
* конфигурирование FreeRADIUS сервера для использования модуля `ntlm_auth` для аутентификации пользователей

**Конфигурирование Samba:**

Первым делом необходимо установить пакеты Samba и Winbind:<br />
`yum install samba samba-winbind samba-winbind-modules`

Конфигурация Samba и Winbind производится в файле smb.conf, который расположен в директории /etc/samba:
```
smb.conf
	[global]
		# поддомен, выделенный для AD

		workgroup = __DUBDOM__
		# данные для журналирования

		log file = /var/log/samba/log.%m
		max log size = 50
		# параметр, указывающий на метод аутентификации  

		security = ADS
		# механизм для хранения информации о пользователях

		passdb backend = smbpasswd
		# url по которому доступен AD

		realm = __ADURL__
		# использовать ли шифрование при передачи паролей между сервером и клиентом

		encrypt passwords = yes
		# запретите samba становится контроллером AD

		domain master = no
	   	local master = no
	   	preferred master = no
	   	domain logons = no
		# отключите поддержку принтеров

		load printers = no
		show add printer wizard = no
	   	printcap name = /dev/null 
		# разрешите winbind использовать enum для пользователей и групп

		winbind enum users = yes
		winbind enum groups = yes
		# можно ли winbind управлять пользователями без доменной части в имени пользователя 

		winbind use default domain = yes
		# диапазон выдачи внутренних id
	 
		idmap uid = 600 - 20000
		idmap gid = 600 - 20000
```
Запустите службу winbind:<br />
`winbindd start`

Добавьте службу winbind в автозапуск, добавив строку выше в конец файла /etc/rc.local .

Отредактируйте /etc/resolv.conf, определив Active Directory как DNS сервер:
```
resolv.conf
	...
	search edu.innopolis.ru
	domain edu.innopolis.ru
	nameserver __ADIPADDR__
```

Подключите Samba сервер к домену Active Directory:<br />
`net ads join -U Administrator`

Настройте доступ пользователю, который запускает FreeRADIUS сервер:<br />
`chgrp radiusd /var/cache/samba/winbindd_privileged`

**Конфигурирование FreeRADIUS:**

FreeRADIUS включает в себя файл, называемый ntlm_auth в директории /etc/raddb/mods-available. Это файл содержит в себе exec секцию, называемую ntlm_auth. Отредактируйте ее, указав путь к утилите ntlm_auth, входящей в состав Samba сервера:
```
ntlm_auth 
	exec ntlm_auth {
	wait = yes
	program = "/usr/bin/ntlm_auth --request-nt-key --domain=__ADURL__ --username=%{mschap:User-Name} --password=%{User-Password}"
	}
```
Отредактируйте файл default, расположенный в каталоге /etc/raddb/sites-available, чтобы добавить новый способ аутентификации через AD:
```
default
	...
	# секция, отвечающая за выбор метода аутентификации
	authorize {
		# экранируем значение параметра username

		filter_username
		# приводим поступивший запрос на аутентификацию к стандарту
	
		preprocess
		# проверяем достаточность данных для аутентификации используя sql модуль

		sql
		# если аутентификация через sql модуль не возможна, назначьте аутентификацию используя AD
		if(!control:Auth-Type) {
			update control {
				Auth-Type = "ntlm_auth"
			}
		}
	}


	# секция, отвечающая за аутентификацию
	authenticate {
		# вызовите модуль ntlm_auth, если был назначен тип аутентификации ntlm_auth

		Auth-Type NTLM_AUTH {
	 		ntlm_auth
		}
	}
	...
```
Для завершения настройки и приведения изменений в силу необходимо перезапустить FreeRADIUS сервер.

Модуль, отвечающий за аутентификацию используя Active Directory, подключен, теперь следует провести попытку авторизации на HotSpot с использованием данных пользователя, хранимых в Active Directory, с целью убедиться, что все настроено правильно.
